---
name: project-qos
description: QoS (R.63-R.65) — fase 1 en rama qos (0fc3f32, 4d3d1c2, 47fc3a4, d21ca8d; sin PR), probada en placa por wwan0 y consola 2026-10-08 salvo GRE/IPsec, SFP y rendimiento con iperf3; 4 clases fijas por DSCP, HTB (realtime prioritaria con tope) + ETS de 3 DRR en la salida WAN; VLAN/802.1p fuera
metadata:
  type: project
---

**Estado (2026-10-08): fase 1 en la rama `qos` de `froca2/routex-rz-apps`, commit
`0fc3f32`, subida y sin PR. Compila (zlib, netmng, consola, config, webif, zmibs). No
probada en placa.** Requisitos: R.63 (4 clases, DSCP o 802.1p), R.64 (1 cola de
prioridad + 3 WFQ), R.65 (multi-bearer, aparte).

**Decisiones del usuario (2026-10-08)**: 4 clases fijas; valores por defecto los de
Claude (se repasan si hace falta); QoS **solo en la salida WAN**; lo de VLAN (`qos_vlan`,
`pport`) es herencia y **se quita entero**.

## Modelo

El **DSCP es el único dato entre marcado y colas** (sobrevive al rutado, a IPsec y a GRE
con `tos inherit`, y lo ve el siguiente salto). **Sin fwmark**: la marca `1` del doble WAN
(`CONNMARK --set-mark 1` de lo que entra por la WAN2, `ip rule fwmark 1 table 201`, sin
máscara, solo IPv4) no estorba. Si un día hace falta fwmark (R.65 por APN, R.60 VRF),
pasarla a bit con máscara (`--set-xmark 0x1/0x1`, `--nfmask/--ctmask 0x1`, `fwmark 0x1/0x1`).

1. **Marcado**, iptables mangle: cadenas `qos_mark` (desde PREROUTING) y `qos_local`
   (desde OUTPUT). **Las crea vacías y las enlaza `firewall.c`** (al final de
   `mangle_table_init`) y `netmng qos` las llena con `iptables-restore --noflush`: un
   fallo de QoS no tumba el cortafuegos; tras cada restore del cortafuegos se llama a
   `qos_mangle_apply()`. Lo que entra por las WAN hace RETURN (no se marca). Cada regla
   salta a `qos_<clase>` (DSCP + ACCEPT, por eso el enlace va el último). Con `trust off`,
   lo que no casa se pone a DSCP 0 solo en `qos_mark` (lo propio, p.ej. CS6 de FRR, se
   respeta). Reglas con `in_iface` solo van a `qos_mark`.
2. **Colas**, tc en cada WAN con sección `wanN`, con `tc -batch`; se reaplican en cada
   `bridge start` (al subir una WAN, ppp se recrea):

```
con upload (kbit/s)                       sin upload (0)
htb 1: default 2                          ets 20: bands 4 strict 1
 1:10 rate=upload                          20:1 realtime  (estricta, sin tope)
  1:1 realtime prio 0, rate=ceil=limit     20:2..20:4 critical/business/default (DRR)
  1:2 resto    prio 1, ceil=upload
   ets 20: bands 3 (DRR): 20:1 critical, 20:2 business, 20:3 default (priomap)
hojas fq_codel limit 1000 (11:, 21:..24:); flower skip_hw ip_tos X/0xfc, IPv4 prio 1 e IPv6 prio 2
```

**Cambio respecto al primer diseño**: con `upload`, realtime no es banda estricta de ETS
con `police` sino clase HTB `prio 0` con `ceil = limit`: el tope encola en vez de tirar
y no hace falta una acción police compartida. ETS con `quanta` = peso × 300 bytes.
HTB: `quantum 1514`, ráfaga = 2 ms a su velocidad (mínimo 3028).

## Clases y valores por defecto (`include/qos_n.h`)

| Clase | Cola | Marca | DSCP que caen | Peso / tope |
|---|---|---|---|---|
| `realtime` | prioridad | EF | VA, CS5, CS6, CS7 | tope 30 % de upload |
| `critical` | WFQ | AF41 | AF3x, AF4x, CS3, CS4 | 50 |
| `business` | WFQ | AF21 | AF1x, AF2x, CS2 | 30 |
| `default` | WFQ | CS0 | CS1, LE y todo lo no listado | 20 |

Un DSCP en dos clases: la consola no deja guardar; netmng se queda con la primera y avisa.

## UCI (paquete `qos`)

- `config qos 'setting'`: `enable` on|off (off), `trust` on|off (on).
- `config class '<clase>'` (las 4, con nombre): `dscp`, `match` (lista **con comas** en
  una opción; `none` = ninguno, porque UCI no guarda opciones vacías), `weight` (1-100,
  WFQ) o `limit` (1-90 %, realtime). Sin sección u opción → valor por defecto.
- `config wan 'wanN'` (con nombre, N desde 1): `upload` (0 o 64..10000000 kbit/s). Sin
  sección, sin QoS en esa WAN. Nombre real de la interfaz de shmem.
- `config rule` (anónimas, por orden, máx. 32; la consola las reescribe todas al guardar
  para conservar el orden): `name`, `class`, `family` any|ipv4|ipv6, `proto`
  tcp|udp|icmp|0-255, `src`, `dst`, `sport`, `dport` (lista/rangos, solo tcp/udp; con
  comas usa multiport), `in_iface`, `dscp` (de entrada). Regla mala → se salta con aviso.
- Al guardar desde consola se borran las secciones `qos_vlan`/`pport` y `setting.qos_vlan`.

## Código (rama `qos`)

- `netmng/source/qos.c` reescrito: `netmng qos start|restart|stop|status`;
  `qos_mangle_apply()` para el cortafuegos. Estado: tabla por WAN y clase (bytes,
  paquetes, descartes, en cola) leída de `tc -s qdisc` (hojas fq_codel por handle).
- zlib: `chk_dscp_value` (nombres CS/AF/EF/VA/LE o 0-63), `chk_is_dscp_list`,
  `chk_is_port_list`; macros `chk_is_qos_*` en `chk_n.h`.
- Consola `mod_qos.c` nueva (`enable`, `trust`, `class`, `wan`, `rule add|<id> <campo>|
  move|delete|flush`, `status`); `status qos` llama a `netmng qos status`; qos ya no
  depende de tener LAN en los menús.
- Webif: fuera `qos-vlan.sh` y la categoría QoS; `status-qos.sh` muestra `netmng qos
  status`; `apply.sh` hace `netmng qos restart`. Página de configuración en la fase 2.
- `gre.c`: `tos inherit`. `ipsec.c`: `replay_window=1024` en cada child.
- MIB: fuera los objetos `qosVLAN*` (no los implementaba zmibs); `mibQOS` se conserva.
- XML 0.1.0 (factory y oem_DEF; 0.1.0 es la versión del RZ/G2UL en `xom.mk`, 6.2.1 la del
  i.MX287, que no se toca): paquete `qos` nuevo con las 4 clases (commit `4d3d1c2`).

**Probado fuera de placa (2026-10-08)**, en un namespace de red sin privilegios en luna
(`unshare -rn`, interfaces dummy) con un arnés que incluye `qos.c` con stubs: lectura de
UCI (reglas inválidas y DSCP repetidos se saltan), los dos árboles de tc cargan con
`tc -batch`, el formato de `tc -s` es el que espera el parser, y en IPv4 el enlace del
cortafuegos + `--noflush` (repetible, y vacío al desactivar). **IPv6 sin probar** (luna no
carga `ip6_tables` en el namespace).

**Probado en placa (2026-10-08)**, imagen nueva con `CONFIG_NETFILTER_XT_TARGET_DSCP=m`
(aplicado por el usuario) y las apps de la rama `qos`; WAN móvil `wwan0`, todo en running
(sin `save`) y deshecho al acabar (QoS off, sin reglas ni `wan1`):
- Con QoS off (fábrica, XML 0.1.0) el cortafuegos crea y enlaza las cadenas vacías.
- `enable on` + `wan1 upload` + reglas: mangle IPv4 **e IPv6** cargan con `-j DSCP`;
  HTB + ETS + fq_codel y los filtros flower en `wwan0`, sin errores.
- Clasificación con tráfico real del propio equipo (`qos_local`): ping → `critical`, UDP a
  10000-10002 (traceroute) → `realtime` (EF, hoja `11:`), DNS/TCP → `default`; regla por
  destino (`dst 8.8.8.8/32`) también. `netmng qos status` cuadra con `tc -s`.
- Limitador a 256 kbit/s saturando `critical`: su cola descarta (350-565) y `realtime` no
  pierde; ping de `realtime` 35/48 ms (media/máx) frente a 52/89 ms sin QoS.
- `netmng firewall restart` rellena las cadenas (15 reglas v4, 13 v6); borrar la qdisc a
  mano y `netmng bridge restart` (lo que hace wanvisor al volver la WAN) la repone.
- SIM: la primera era de **APN privado** (solo red del operador: DNS 10.253.18.28 responde,
  Internet no); se cambió por una **comercial** (`internet.digimobil.es`). Cambiar la SIM
  en caliente dejó `wwan0` sin recibir (RX 0, errores) hasta reiniciar la placa.
- Con la SIM comercial (límite 2000 kbit/s) no se vio diferencia de latencia entre
  clases ni con QoS off: el `ping` de busybox solo genera ~1,9 Mbit/s, no satura ni el
  limitador ni el enlace; y `default` no se resiente porque WFQ + fq_codel atienden antes
  a los flujos pequeños (es lo esperado).
- **Consola, probada en placa** (commit `47fc3a4` con los arreglos). `console` lanzado por
  root (ssh con `root-key`) no pide contraseña: no tiene login propio (`main.c`); la
  contraseña inicial `admin` es la de la cuenta de SSH/web (pública; a cada cliente se le
  cambia). Para scriptarla: `ssh -tt` con las órdenes por stdin y pausas, salir con `quit`
  (`exit` en la raíz no sale); `exec` aplica sin guardar en startup (`save`).
  Comprobado: validaciones (`rule add bogus`, `dscp XX`, `upload 32`), comprobación al
  `exec` (puertos sin tcp/udp, DSCP en dos clases), `rule move` y `delete` con varios
  `exec` seguidos, listas con coma o espacios, opción a `none`, `info`, `status`, borrado
  de `qos_vlan`/`setting.qos_vlan` al guardar, y desmontar con `rule flush`, `wan 1
  delete`, `enable off`. Fallos encontrados y arreglados:
  - La coma es separador de argumentos en toda la consola (`essep` en `z_mod.c`): las
    listas llegaban partidas. `mod_qos.c` las vuelve a juntar (`MOD_MAX_ARGS` 10; más de 7
    elementos, entre comillas).
  - Reglas repetidas en UCI tras varios `exec`: `exec` hace `uci_save` (historial) +
    `uci_commit` (lo reproduce), y borrar y recrear anónimas en la misma escritura lo
    lía. Ahora se reutilizan en orden las secciones `rule` existentes. **Ojo para otros
    módulos de consola con secciones anónimas que se reescriben.**
  - netmng: `sport` en lista + `dport` suelto daba error de iptables (`--dport` tomado por
    multiport). Primero los puertos sueltos y cada lista en su `-m multiport`.
- **`hw-tc-offload off` en la WAN** (commit `d21ca8d`). En `sfp0` (puerto del switch ksz) el
  kernel intentaba descargar la ETS al hardware; el driver la rechaza y lo deja en dmesg
  ("Parent should be \"root\"" con `upload`, "Quanta/weights configuration is not
  supported" sin él) y la cola queda en software. Ahora `qos_tc_wan` desactiva
  `hw-tc-offload` antes de montar las colas: dmesg limpio y siempre colas en software.

- **Intento con `iperf3` por la SFP (2026-10-08), no concluyente por el enlace.** WAN
  `sfp0` 172.16.0.1, servidor en VM-A 172.16.0.2; `iperf3` 3.18 ya está en la imagen. El
  camino va a 100 Mbit/s en dos tramos: el RGMII de la placa (`eth0`, conducto del switch)
  por un fallo de hardware que se está corrigiendo, y el cable de 100 Mbit/s del switch de
  la fibra a las VM. Bajada 94 Mbit/s limpia; **subida rota**: ping y UDP lento (≤5
  Mbit/s) sin pérdidas, UDP a 20 Mbit/s 100 % perdido aunque `sfp0` cuenta las tramas
  como enviadas, TCP 2 Mbit/s con cientos de retransmisiones. `tcpdump` en `sfp0`: **dos
  tramas seguidas (<0,1 ms) se pierden las dos**; el reenvío suelto llega. No es MTU (ping
  1472 bien) ni el checksum por hardware. Con QoS a 4000 kbit/s el UDP a 3 Mbit/s pasa
  entero por la hoja `default` y el TCP no avanza (el HTB suelta los paquetes de dos en
  dos), así que la parte de QoS funciona y el reparto/latencia **hay que medirlos con el
  RGMII arreglado**. Pruebas previstas: TCP saturando `upload`; latencia de `realtime`
  (sonda UDP a 33000-34000 con traceroute) frente a `default` (ping); reparto 50/30/20 con
  `iperf3 -P 3 --cport 40001` y reglas por `sport` 40001/40002/40003.

## Pendiente

- **Medir rendimiento con `iperf3`** cuando esté arreglado el RGMII (servidor en VM-A 172.16.0.2; ver el intento de arriba):
  saturar la subida por encima del enlace (TCP/UDP, desde la placa o un PC en la LAN) y
  medir a la vez la latencia de `realtime` con QoS on/off, y el reparto 50/30/20 entre
  las WFQ. Desde un PC en la LAN prueba además `qos_mark` (tráfico reenviado), que solo
  se ha probado con tráfico propio (`qos_local`).
- `status qos` desde el menú de estado y la página web de estado (no probados).
- GRE con DSCP exterior e IPsec con `replay_window` (verlo en `ip xfrm state`): necesitan
  túneles y extremo. `replay_window` también en el otro extremo de cada túnel.
- Colas en la SFP y CPU del HTB a 1 Gbit/s (si pesa, `upload 0`).
- PR de la rama `qos` (la abre el usuario).

## Fases

1. **Hecha en código** (arriba).
2. Webif de configuración; bajada con IFB (`CONFIG_IFB=m`, Yocto).
3. R.65 multi-bearer: los bearers dedicados los pone la red con TFT y el módem los aplica
   en subida; al router le basta con conservar el DSCP. Varias PDN (APN por clase) sería
   QMAP/rmnet con varias `wwan` y rutado por clase: investigar aparte.
