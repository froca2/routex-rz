---
name: project-qos
description: QoS (R.63-R.65) — diseño 2026-10-08 con decisiones del usuario: 4 clases fijas por DSCP, HTB + ETS (1 estricta + 3 WFQ) solo en salida WAN, 802.1p y qos_vlan fuera; sin fwmark; pendiente de visto bueno final
metadata:
  type: project
---

**Estado: diseño aprobado, rama `qos` abierta (2026-10-08), sin código aún.** Requisitos: R.63 (4 clases, DSCP o 802.1p),
R.64 (1 cola de prioridad + 3 WFQ), R.65 (multi-bearer 3GPP, fuera de este diseño).

**Decisiones del usuario (2026-10-08)**
- **4 clases fijas** (nombres, orden y tipo de cola no editables; sí DSCP y pesos).
- Valores por defecto los que proponga Claude; se repasan después si hace falta.
- **QoS solo en la salida WAN.**
- Lo de VLAN (`qos_vlan`, PCP fija por VLAN) es herencia: **se puede quitar entero**.

## Lo que hay hoy (apps, `56f5f73`)

- Paquete UCI `qos`: `qos.setting.qos_vlan` (on/off) y secciones `qos_vlan` (`vid`,
  `priority`). `netmng qos start` (`netmng/source/qos.c`) pone con `vconfig set_egress_map`
  la misma PCP a todo lo que sale por esa VLAN. Consola `mod_qos.c`, webif `qos-vlan.sh`
  y `status-qos.sh`, MIB `qosVLAN`. `apply.sh` hace `netmng qos stop/start`.
- `qos.@pport[0]` (prioridad por puerto TCP/UDP en `ppp`) está en `#if 0` en `bridge.c`.
- Mangle lo regenera entero `firewall.c` (`mangle_table_init`, `iptables-restore`): las
  reglas de QoS **tienen que salir de ahí**, si no un reinicio del cortafuegos las borra.
- **Marca de la WAN2** (doble WAN): `CONNMARK --set-mark 1` a las conexiones nuevas que
  entran por la WAN2, `--restore-mark` en PREROUTING y OUTPUT, e `ip rule fwmark 1 table
  201` (`bridge.c`, `mark_ppp1_traffic`); sin máscara, ocupa la marca entera. **No limita
  a QoS**, que no usa fwmark (DSCP en la cabecera y tc por DSCP). Si algún día hace falta
  fwmark (R.65 por APN, R.60 VRF), pasar esa marca a bit con máscara (`--set-xmark
  0x1/0x1`, `--restore-mark --nfmask 0x1 --ctmask 0x1`, `fwmark 0x1/0x1`). Visto de
  paso: la `ip rule` solo se pone en IPv4.
- No hay WAN sobre VLAN: el 802.1p no tendría dónde aplicarse en la salida WAN. R.63 se
  cumple con DSCP.
- GRE se crea sin `tos inherit` (`gre.c:234`): la cabecera exterior sale con DSCP 0 y el
  túnel pierde la QoS. XFRM (IPsec) copia el DSCP interior por defecto.

Kernel (`routex_defconfig`): HTB, ETS, fq_codel, flower, u32 y skbedit están. **Falta
`CONFIG_NETFILTER_XT_TARGET_DSCP`** (remarcar DSCP; `xt_dscp` es solo el *match*) y
**`CONFIG_IFB`** (bajada, fase 2). `iproute2-tc` y `iptables-module-xt-dscp` ya en la
imagen; `kernel-modules` entra entero.

## Modelo

Dos etapas separadas, con el **DSCP como única fuente de verdad** entre ambas (sobrevive
al rutado, a IPsec y a GRE con `tos inherit`, y lo ve el siguiente salto):

1. **Marcado** (iptables mangle, PREROUTING y OUTPUT): reglas por orden → DSCP de una
   clase. Sin regla que case: se respeta el DSCP que traiga (`trust 1`) o se pone a 0.
2. **Planificación** (tc en la salida de cada WAN con QoS): DSCP → clase → cola.

```
 paquete ──► mangle PREROUTING/OUTPUT ──► rutado ──► (IPsec/GRE copian DSCP) ──► WAN
             reglas qos: -j DSCP                                                 tc root
             (1ª que casa)                                          HTB 1: rate = upload
                                                                     └ 1:1 ETS 10:
                                                  flower ip_tos ─►     ├ realtime  estricta + police
                                                                       ├ critical  WFQ peso 50
                                                                       ├ business  WFQ peso 30
                                                                       └ default   WFQ peso 20
                                                                       cada banda: fq_codel
```

- **ETS** (802.1Qaz) es literalmente R.64: `strict 1` + 3 bandas DRR con `quanta`
  (pesos). Encima un **HTB de una sola clase** con el ancho de subida: sin él la cola se
  forma en el módem/driver y la planificación no hace nada (clave en 4G/5G).
- La banda estricta lleva `police` (tope) para no dejar sin servicio a las demás.
- Clasificación con **flower `ip_tos`/máscara 0xfc**, IPv4 e IPv6. Lo que no casa va a
  `default`.

## Clases y valores por defecto

| Clase | Cola | Marca | DSCP que caen en ella | Peso / tope |
|---|---|---|---|---|
| `realtime` | estricta | EF (46) | EF, VOICE-ADMIT (44), CS5, CS6, CS7 | tope 30 % |
| `critical` | WFQ | AF41 (34) | AF3x, AF4x, CS3, CS4 | 50 |
| `business` | WFQ | AF21 (18) | AF1x, AF2x, CS2 | 30 |
| `default` | WFQ | CS0 (0) | el resto (CS0, CS1, sin listar) | 20 |

- `realtime`: voz e interactivo; CS6/CS7 (control de red: OSPF, BGP, BFD, que FRR ya
  marca CS6) van aquí para que la carga no tumbe las sesiones ni dispare pathvisor.
- `critical`: telecontrol/SCADA, señalización, vídeo. `business`: datos de aplicación.
- Tope de la estricta 30 % (la guía habitual de LLQ es ≤ 33 %).
- Sin reglas por defecto; `enable 'off'`, `trust '1'`.

## UCI (paquete `qos`)

```
config qos 'setting'
	option enable 'off'
	option trust '1'            # sin regla que case: 1 respeta el DSCP, 0 lo pone a 0

config class 'realtime'       # las 4 secciones fijas, con nombre
	option dscp 'EF'            # marca que ponen las reglas; nombre o numero 0-63
	list match_dscp 'VA'        # DSCP que caen en la clase (ademas de la marca)
	list match_dscp 'CS5'
	list match_dscp 'CS6'
	list match_dscp 'CS7'
	option limit '30'           # % de upload; solo realtime

config class 'critical'
	option dscp 'AF41'
	list match_dscp 'AF31' ...  # AF3x, AF4x, CS3, CS4
	option weight '50'          # solo las WFQ

config class 'business'       # AF21; AF1x, AF2x, CS2; weight 30
config class 'default'        # CS0; weight 20; aqui cae lo no clasificado

config interface              # una por WAN con QoS (anonima); sin seccion = sin QoS
	option iface 'wan1'         # nombre logico; el real sale de shmem
	option upload '0'           # kbit/s; 0 = sin shaper (solo ETS, aviso en consola)

config rule                   # anonimas, por orden; 1a que casa
	option name 'SIP'
	option class 'realtime'
	option family 'any'         # ipv4|ipv6|any
	option proto 'udp'
	option src '' / dst ''      # red/prefijo
	option sport '' / dport '5060,10000:20000'
	option in_iface 'lan0'
	option dscp ''              # casar por DSCP de entrada (remarcar)
```

Un DSCP no puede estar en dos clases (se valida al guardar).

## Dónde va el código

- `netmng/source/qos.c` (reescrito): lee UCI, genera tc por WAN. `netmng qos
  start|stop|restart|status` y `qos_iface_up(wan)` al subir una WAN (wwan/ppp se
  recrean), desde el mismo sitio que pone la ruta por defecto.
- `firewall.c`: `mangle_table_init` llama a `qos_mangle_rules()` (cadena `qos_mark` desde
  PREROUTING y OUTPUT), dentro del `iptables-restore`.
- `gre.c`: `tos inherit` siempre.
- Estado: `netmng qos status` = `tc -s` por WAN (bytes, paquetes, descartes por clase)
  para consola y `status-qos.sh`. Sin shmem en la fase 1.
- **Fuera lo de VLAN**: `qos_vlan`/`setting.qos_vlan` y `pport` en `qos.c`, el nivel VLAN
  y `pport` de `mod_qos.c`, `qos-vlan.sh`, `qosVLAN` de la MIB, el `#if 0` de `bridge.c`
  y el paquete `qos` de los XML de fábrica (nuevo por defecto con las 4 clases).
- Consola `mod_qos.c` nueva; webif `qos-classes.sh` y `qos-rules.sh` en la fase 2.
- Yocto (proponer, no aplicar): `CONFIG_NETFILTER_XT_TARGET_DSCP=m`; fase 2
  `CONFIG_IFB=m`.

## Inconvenientes de hacerlo solo en WAN (revisado 2026-10-08)

Ninguno de fondo: la cola se forma en la salida WAN y el marcado DSCP de entrada lo sigue
viendo el siguiente salto. A tener en cuenta:
- **IPsec, ventana anti-replay** (va en la fase 1): todas las clases comparten SA y la
  estricta adelanta paquetes ESP; si uno de `default` espera más de lo que cubre la
  ventana del otro extremo, lo descarta como repetido (pérdidas con carga que parecen
  fallo del túnel). `netmng/source/ipsec.c` no pone `replay_window` (strongSwan usa 32).
  Arreglo sencillo: `replay_window` mayor (p.ej. 1024) en swanctl, **en los dos extremos**;
  el de fondo sería una SA por clase (RFC 4301), más complejo.
- **CPU con la SFP a 1 Gbit/s**: el HTB cerca de 1 Gbit/s puede pesar en el A55; ahí
  `upload 0` (solo ETS) o medirlo en placa.
- Bajada: solo con IFB a la entrada de la WAN (fase 2), y siempre imperfecta.
- `upload` fijo en móvil: por encima la cola vuelve al módem, por debajo se desperdicia;
  más adelante podría ajustarse con el RTT de pathvisor.

## Fases

1. Clases + reglas + HTB/ETS en subida WAN + GRE `tos inherit` + `replay_window` de
   IPsec + quitar VLAN; consola y estado. Rama `qos` abierta 2026-10-08 en el clon de la
   VM, desde `56f5f73`.
2. Webif; bajada con IFB.
3. R.65 multi-bearer: los bearers dedicados los asigna la red con TFT y el módem los aplica
   en subida; del lado del router basta con conservar el DSCP. Varias PDN (APN por clase)
   sería QMAP/rmnet con varias `wwan` y rutado por clase: investigar aparte.
