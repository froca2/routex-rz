---
name: project-qos
description: QoS (R.63-R.65) — fase 1 hecha en código (rama qos, 0fc3f32 + 4d3d1c2, sin PR ni prueba en placa); 4 clases fijas por DSCP, HTB (realtime prioritaria con tope) + ETS de 3 DRR en la salida WAN; VLAN/802.1p fuera; falta CONFIG_NETFILTER_XT_TARGET_DSCP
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

## Pendiente

- **Yocto** (propuesto, lo aplica el usuario): `CONFIG_NETFILTER_XT_TARGET_DSCP=m` en
  `routex_defconfig`. Sin él las reglas no cargan (syslog "DSCP target missing in the
  kernel?") y solo se clasifica por el DSCP que traen los paquetes.
- **Prueba en placa**: cadenas mangle en IPv4 e IPv6, colas en wwan/ppp y en la SFP,
  reaplicado al caer y volver la WAN, `status qos`, GRE con DSCP exterior, IPsec con
  `replay_window` (verlo en `swanctl --list-sas`/`ip xfrm state`), consola (guardar,
  borrado de `qos_vlan`, `rule move`).
- Revisar en placa la CPU del HTB con la SFP a 1 Gbit/s (si pesa, `upload 0`).
- `replay_window` también en el otro extremo de cada túnel.

## Fases

1. **Hecha en código** (arriba).
2. Webif de configuración; bajada con IFB (`CONFIG_IFB=m`, Yocto).
3. R.65 multi-bearer: los bearers dedicados los pone la red con TFT y el módem los aplica
   en subida; al router le basta con conservar el DSCP. Varias PDN (APN por clase) sería
   QMAP/rmnet con varias `wwan` y rutado por clase: investigar aparte.
