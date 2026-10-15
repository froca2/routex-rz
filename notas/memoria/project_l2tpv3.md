---
name: project-l2tpv3
description: L2TPv3 (R.50) — diseño ACORDADO 2026-10-15, sin rama: seudocables Ethernet estáticos con ip l2tp (sin protocolo de control) puenteados a lanN, br0 o VLAN; UDP o IP; IP local por ruta; IPsec en fase 2; el kernel ya lo soporta
metadata:
  type: project
---

**Estado: diseño acordado con el usuario (2026-10-15), sin rama.** Requisito R.50: L2TPv3,
encapsulado de tráfico de nivel 2 sobre IP.

## Qué se pretende

Unir un segmento LAN local (`lanN`, `br0` o `lan0.N`) con la LAN de un equipo remoto, de
forma que los equipos de los dos lados quedan **en el mismo dominio de difusión**, como en un
mismo switch. El seudocable (`l2tpeth`) hace de cable entre dos puertos de switch: en cada
extremo va a un puente con el segmento local. El router conmuta y encapsula, no enruta.

```
 PC-A ── lan1 ─┐                                          ┌─ lan1 ── PC-B
               puente ── l2_sede1 ══ L2TPv3 sobre WAN ══ l2_sede1 ── puente
          Routex A                                          equipo remoto
```

Consecuencias que hay que documentar al usuario final:
- Misma subred en los dos lados; pasan ARP, difusiones, multicast y protocolos no IP
  (PROFINET, GOOSE...).
- **Un solo DHCP** en el segmento: desactivarlo en un lado o repartir rangos.
- Bucles L2 si las dos LAN tienen otro camino: opción `stp`.
- El otro extremo puede ser otro Routex o un equipo con L2TPv3 estático (Cisco `xconnect`
  con `manual`, MikroTik, Juniper, Linux); identificadores y cookies cruzados.

## Lo que hay hoy (apps `9d72e29`, imagen en placa)

- Kernel: `L2TP=m`, `L2TP_V3=y`, `L2TP_IP=m` (sobre IP, protocolo 115, también IPv6),
  `L2TP_ETH=m` (seudointerfaz Ethernet), `BRIDGE=y` con filtrado de VLAN. `ip l2tp` en la
  imagen (iproute2 6.7). **No hace falta tocar Yocto.**
- Apps: nada de L2TP. Lo más parecido es GRE (`netmng/source/gre.c`, paquete `gre`), de nivel
  3: `ip tunnel add tun_greN mode gre remote X ...` **sin `local` ni `dev`** (el origen lo
  pone la tabla de rutas); su `localip` es la IP *interior* de `tun_greN`. Rutas en staticd,
  creado en `bridge start` (WAN arriba), consola `mod_gre.c` y web VPN > GRE. IPsec tampoco
  fija el origen (`local_addrs` sin escribir = `%any`). La pareja `iface` + `source` solo
  existe en `bfd.c` (pathvisor).
- Red: LAN `lanN` (sin switch) o `br0` (modo switch), VLAN sobre LAN/br (`lan0.N`).

## Decisiones (2026-10-15)

- **L2TPv3 estático**: túnel y sesión con `ip l2tp`, sin protocolo de control (RFC 3931 con
  control necesitaría un demonio que Linux no tiene). Un túnel = una sesión = un seudocable
  Ethernet `l2_<nombre>`. **Hasta 4.**
- **Qué se une** (`attach`), las tres opciones:
  - `lanN` (modo sin switch): puente propio con el puerto y el seudocable; viaja todo,
    también tramas con etiqueta VLAN.
  - `br0` (modo switch): el seudocable entra como un miembro más de `br0`.
  - `lan0.N`: solo esa VLAN, sin etiqueta dentro del túnel (puente propio con `lan0.N`, o
    miembro de `br0` con `pvid N untagged` si el filtrado de VLAN está activo: elegir al
    implementar según cómo monte hoy netmng las VLAN).
- **IP del router en el segmento: opcional.** Si el segmento tenía IP (de `br0`, de la VLAN
  o del puerto) se conserva, pasándola al puente cuando haga falta; sin IP es un cable
  transparente.
- **Encapsulado `udp` (por defecto, puertos 1701) o `ip`** (protocolo 115). IPv4 o IPv6.
- **Identificadores**: `tunnel_id`/`peer_tunnel_id` y `session_id`/`peer_session_id`
  (1..2^32-1), cookie opcional de 4 u 8 bytes en cada sentido (hex).
- **Dirección local por ruta, como GRE**: `ip l2tp add tunnel` exige `local` (y con UDP ata
  el socket a ella), así que en `l2tp start` se toma el `src` de `ip route get <remote>`;
  opción `local` para fijarla. El túnel se rehace en `bridge start` (sube o cambia la WAN),
  que es donde se recalcula. Para forzar una WAN concreta, una ruta hacia `remote`.
  **Comprobar en placa** si `local 0.0.0.0` vale (evitaría rehacerlo) y si `ip l2tp` exige
  `local` en iproute2 6.7.
- **MTU**: seudocable a 1500 y se fragmenta el paquete exterior (transparente para los
  equipos; el otro extremo reensambla). Opción `mtu` para bajarlo si el otro no reensambla.
- **STP**: opción `stp`, apagada por defecto.
- **Cortafuegos**: abrir en INPUT lo que llega del otro extremo (UDP al puerto local o
  protocolo 115) solo desde `remote`.
- **Cifrado: fase 2.** IPsec en modo transporte entre los extremos (como GRE sobre IPsec con
  `transport_mode`), selectores UDP 1701 o protocolo 115.
- **Estado**: `ip l2tp show tunnel/session` y contadores de la `l2tpeth`; monitor de
  pathvisor opcional sobre una IP del otro lado, solo informativo (no hay rutas que quitar).

## UCI (paquete `l2tp`)

```
config l2tp 'setting'
	option enable 'off'

config tunnel 'sede1'            # nombre <= 12 (dispositivo l2_<nombre>)
	option enable 'on'
	option attach 'lan1'           # lanN | br0 | lan0.N
	option remote '203.0.113.10'
	option local ''                # vacio = src de "ip route get <remote>"
	option encap 'udp'             # udp | ip
	option sport '1701'
	option dport '1701'
	option tunnel_id '100'
	option peer_tunnel_id '200'
	option session_id '1'
	option peer_session_id '1'
	option cookie ''               # 8 o 16 digitos hex
	option peer_cookie ''
	option mtu ''                  # vacio = 1500
	option stp 'off'
```

## Dónde va el código

- `netmng/source/l2tp.c` (nuevo): `netmng l2tp start|stop|restart|status`; crea túnel,
  sesión, puente y miembros; se llama desde `bridge start` (WAN arriba) como GRE e IPsec.
- `firewall.c`: reglas INPUT por túnel.
- Consola `mod_l2tp.c` (`l2tp` en el menú raíz y en `status`), webif VPN > L2TPv3,
  `apply.sh`, XML 0.1.0 con el paquete vacío.
- Antes de empezar: mirar en netmng cómo se montan `br0`, `lanN` y las VLAN (y si `br0`
  usa filtrado de VLAN) para decidir el puenteado de `lan0.N` y el paso de la IP al puente.
