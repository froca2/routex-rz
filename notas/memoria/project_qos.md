---
name: project-qos
description: QoS (R.63-R.65) — BORRADOR de diseño 2026-10-07, pendiente de revisión del usuario; 4 clases por DSCP, HTB + ETS (1 estricta + 3 DRR) en la salida WAN, 802.1p por VLAN
metadata:
  type: project
---

**Estado: borrador para revisar, sin rama.** Requisitos: R.63 (4 clases, DSCP o 802.1p),
R.64 (1 cola de prioridad + 3 WFQ), R.65 (multi-bearer 3GPP, fuera de este diseño).

## Lo que hay hoy (apps, `56f5f73`)

- Paquete UCI `qos`: `qos.setting.qos_vlan` (on/off) y secciones `qos_vlan` (`vid`,
  `priority`). `netmng qos start` (`netmng/source/qos.c`) pone con `vconfig set_egress_map`
  **la misma PCP a todo** lo que sale por esa VLAN. Consola `mod_qos.c`, webif
  `qos-vlan.sh` y `status-qos.sh`, MIB `qosVLAN`. `apply.sh` hace `netmng qos stop/start`.
- `qos.@pport[0]` (prioridad por puerto TCP/UDP en `ppp`) está en `#if 0` en `bridge.c`.
- Mangle lo regenera entero `firewall.c` (`mangle_table_init`, `iptables-restore`): las
  reglas de QoS **tienen que salir de ahí**, si no un reinicio del cortafuegos las borra.
- La marca `1` (CONNMARK sin máscara, `ip rule fwmark 1 table 201`) es del doble WAN:
  QoS **no usa fwmark**.
- GRE se crea sin `tos inherit` (`gre.c:234`): la cabecera exterior sale con DSCP 0 y el
  túnel pierde la QoS. XFRM (IPsec) copia el DSCP interior por defecto.

Kernel (`routex_defconfig`): HTB, ETS, PRIO, DRR, QFQ, fq_codel, cake, flower, u32,
skbedit y `xt_CLASSIFY` están. **Faltan `CONFIG_NETFILTER_XT_TARGET_DSCP`** (remarcar DSCP;
`xt_dscp` es solo el *match*) e **`CONFIG_IFB`** (bajada, fase 2). `iproute2-tc` y
`iptables-module-xt-dscp` ya en la imagen; `kernel-modules` entra entero.

## Modelo

Dos etapas separadas, con el **DSCP como única fuente de verdad** entre ambas (sobrevive
al rutado, a IPsec y a GRE con `tos inherit`, y lo ve el siguiente salto):

1. **Marcado** (iptables mangle, PREROUTING y OUTPUT): reglas por orden → DSCP de una
   clase. Sin regla que case: se respeta el DSCP que traiga (`trust 1`) o se pone a 0.
2. **Planificación** (tc en la salida de cada WAN): DSCP → clase → cola.

```
                 LAN / local                                  WAN (wwan0, sfp0...)
 paquete ──► mangle PREROUTING/OUTPUT ──► rutado ──► POSTROUTING ──► tc root
             reglas qos: -j DSCP            (IPsec/GRE copian DSCP)   HTB 1: rate=upload
             (1ª que casa)                                             └ 1:1 ETS 10:
                                                       CLASSIFY por    ├ banda 1 estricta (EF)  + police
                                                       DSCP → prio ─►  ├ banda 2 DRR peso w2
                                                       egress-qos-map  ├ banda 3 DRR peso w3
                                                       (802.1p VLAN)   └ banda 4 DRR peso w4 (BE, defecto)
                                                                         cada banda: fq_codel
```

- **ETS** (802.1Qaz) es literalmente R.64: `strict 1` + 3 bandas DRR con `quanta`
  (pesos). Encima un **HTB de una sola clase** con el ancho de subida configurado: sin él la
  cola se forma en el módem/driver y la planificación no hace nada (clave en 4G/5G).
- La banda estricta lleva `police` (tope configurable) para que no deje sin servicio a las
  demás.
- Clasificación en tc con **flower `ip_tos`/máscara 0xfc**, IPv4 e IPv6, a la banda de la
  clase. Lo que no casa va a la clase por defecto.
- **802.1p (R.63)**: en mangle POSTROUTING `-m dscp --dscp X -j CLASSIFY --set-class 0:N`
  (prioridad del skb = clase) y en cada VLAN `egress-qos-map N:PCP` según la clase.
  Sustituye a la PCP fija por VLAN de hoy.
  Limitación: la PCP de **entrada** no sirve para clasificar tráfico rutado
  (`ip_forward` reescribe `skb->priority` desde el TOS); la confianza va por DSCP.

## UCI (paquete `qos`)

```
config qos 'setting'
	option enable 'off'
	option trust '1'            # sin regla que case: 1 respeta el DSCP, 0 lo pone a 0

config class 'voice'          # 4 fijas: nombre, orden y tipo no editables
	option sched 'strict'       # solo la primera
	option dscp 'EF'            # marcado; tambien acepta numero 0-63
	list match_dscp 'CS5'       # DSCP extra que caen en esta clase
	option limit '30'           # % del ancho de la interfaz (police de la estricta)
	option pcp '5'              # 802.1p en VLAN

config class 'critical'
	option sched 'wfq'
	option dscp 'AF41'
	list match_dscp 'CS4'
	option weight '40'          # pesos relativos de las 3 WFQ
	option pcp '4'

config class 'business'       # AF21 / CS2, weight 30, pcp 2
config class 'default'        # CS0, weight 30, pcp 0; aqui cae lo no clasificado

config interface              # una por WAN con QoS (anonima)
	option iface 'wan1'         # nombre logico; el real sale de shmem
	option upload '20000'       # kbit/s; 0 = sin shaper (solo ETS)
	option download '0'         # fase 2 (IFB)

config rule                   # anonimas, por orden; 1a que casa
	option name 'SIP'
	option class 'voice'
	option family 'any'         # ipv4|ipv6|any
	option proto 'udp'
	option src '' / dst ''      # red/prefijo
	option sport '' / dport '5060,10000:20000'
	option in_iface 'lan0'
	option dscp ''              # casar por DSCP de entrada (remarcar)
```

Migración: `qos_vlan`/`setting.qos_vlan` se leen solo para avisar en syslog y se borran al
guardar; `pport` desaparece (código muerto).

## Dónde va el código

- `netmng/source/qos.c` (reescrito): lee UCI, genera tc por WAN. `netmng qos
  start|stop|restart` y además `qos_iface_up(wan)` al subir una WAN (wwan/ppp se recrean),
  desde el mismo sitio que pone la ruta por defecto.
- `firewall.c`: `mangle_table_init` llama a `qos_mangle_rules()` (cadenas `qos_mark` y
  `qos_prio`), como el resto, por el `iptables-restore`.
- `gre.c`: `tos inherit` siempre.
- Estado: `netmng qos status` = `tc -s class/qdisc` por WAN (bytes, paquetes, descartes por
  clase) para consola y `status-qos.sh`. Sin shmem en la fase 1.
- Consola `mod_qos.c` y webif nuevas (`qos-classes.sh`, `qos-rules.sh`), sustituyen a
  `qos-vlan.sh`. MIB: después.
- Yocto (proponer, no aplicar): `CONFIG_NETFILTER_XT_TARGET_DSCP=m`; fase 2
  `CONFIG_IFB=m`.

## Fases

1. Clases + reglas + ETS/HTB en subida WAN + 802.1p + GRE `tos inherit`; consola y estado.
2. Webif; bajada con IFB (o shaping en la salida LAN si solo hay una LAN).
3. R.65 multi-bearer: los bearers dedicados los asigna la red con TFT y el módem los aplica
   en subida; del lado del router basta con conservar el DSCP. Varias PDN (APN por clase)
   sería QMAP/rmnet con varias `wwan` y reglas de rutado: investigar aparte.

## Preguntas abiertas para el usuario

- ¿4 clases fijas (nombres y orden fijos) o configurables 4..8?
- Valores por defecto de DSCP, pesos y tope de la estricta.
- ¿QoS también en salida LAN/SFP-LAN, o solo WAN?
- ¿Se puede romper la compatibilidad de `qos_vlan` (PCP fija por VLAN)?
