---
name: project-l2tpv3
description: L2TPv3 (R.50) — FUSIONADO (PR #21, ebdeea2), probado en placa entre dos W5 (lanN entera y VLAN, consola, web, vuelta atrás): seudocables Ethernet estáticos con ip l2tp puenteados a lanN, br0 o VLAN; UDP o IP; IP local por ruta; IPsec en fase 2
metadata:
  type: project
---

**Estado (2026-10-19): fusionado (PR #21, merge `ebdeea2`) y probado en placa.**
Requisito R.50: L2TPv3, encapsulado de tráfico de nivel 2 sobre IP.

Hecho en la rama (compila con `-Werror`, toda la `make build`):
- `158d014` network: puentes de los segmentos con renombrado (`lanNp`, `<ifa>.<i>p`), MAC
  fija en el puente, STP; `stop` lo deshace mirando qué existe.
- `08a01bd` `l2tp.c`: `netmng l2tp start|stop|restart|status`; `start` para antes (se llama
  en cada `bridge start`); IP local por `ip route get`; `l2spec_type none`; MTU 1500
  explícita; `stop` borra todos los túneles; puente de una VLAN buscado en
  `/proc/net/vlan/config`. Validación `chk_is_l2tp_*` (chk_n.h) y `chk_is_l2tp_id` (zlib).
- `a63c2b7` firewall: INPUT desde `remote` (UDP al `sport` o protocolo 115).
- `02a2c16` consola: `vpn > l2tp` (secciones con nombre, como pathvisor) y `status l2tp`;
  crosscheck: `tunnel_id` único y `sport` distinto entre túneles UDP (cada túnel ata su
  socket al puerto).
- `380b8fa` webif VPN > L2TPv3 (`vpn-l2tp.sh`), revalidate (`l2tp-name`, `l2tp-id`,
  `l2tp-cookie`, `lan-iface`); `apply.sh`: `firewall restart` + `l2tp restart` y aviso de
  REBOOT si cambia el segmento (como `network`/`vlan`, que tampoco se aplican en caliente).
- `d70702f` XML 0.1.0 (factory y oem_DEF): paquete `l2tp` con `enable off`.
- **Probado en placa 2026-10-15** (`attach lan0` sin cable, remote ficticio 192.0.2.1):
  `lan0p` en el puente `lan0` con la IP y la MAC del puerto; la MAC fija hace falta (la de
  `l2_prueba1`, `9e:78:…`, era menor y el puente la habría tomado); `ip l2tp` acepta la
  `local` sacada de `ip route get` (10.44.59.103 por `wwan0`) y `l2spec_type none`; los
  módulos cargan solos; `l2_prueba1` a 1500 en el puente; regla INPUT solo desde `remote`.
  El puente queda `UP/LOWER_UP` sin cable en el puerto (el seudocable siempre está arriba):
  dnsmasq y las rutas de esa LAN siguen activas, correcto.
- **Caso de uso típico (usuario, 2026-10-15):** los dos extremos en una VPN del cliente con
  visibilidad directa entre sus IPs; ahí no hay NAT y lo de abajo no aplica. Esa VPN es
  un **APN privado del operador**: la IP de `wwan0` ya es la de la VPN, `local` vacía (la
  de `ip route get`) vale tal cual y la red del operador separa el tráfico (sin cifrar).
- **Limitación: CGNAT** (solo fuera del caso típico). La SIM de pruebas tiene IP privada (10.x). Sin protocolo de control
  el otro extremo no aprende el puerto que pone el NAT y espera los paquetes desde 1701:
  para la prueba con otro equipo, APN con IP pública o WAN Ethernet, o que el otro tenga IP
  pública y el NAT conserve el puerto (si no, su `dport` = el puerto traducido).
- **Probado entre dos W5 2026-10-16**: `lan0`↔`lan0` por `sfp0` (192.0.2.1 ↔ 192.0.2.5,
  ids cruzados, `local` vacía). Las dos `lan0` con IP distinta de la misma red (misma IP =
  conflicto ARP), un solo DHCP en el segmento, MAC distintas. iperf3 entre un PC en cada
  lado: **87,3 Mbit/s** con dos tramos de 100 Mbit/s. Es el límite del cable: la trama de
  1514 + 36 de L2TPv3/UDP/IP no cabe en 1500 y va en dos fragmentos, 1448 / 1646 bytes en
  el cable = 88 % (sin túnel, 94 %). Bajar la MTU a 1464 daría ~92 % pero obliga a tocar
  todos los equipos de la LAN: no compensa.
- La configuración de esa prueba se hizo desde la web (VPN > L2TPv3): **web probada**.
- 2026-10-19: `main` fusionado en la rama (`30a5e52`, ayuda de la webif y encendido de
  módems; sin conflictos) y la página pasada a la norma de la ayuda (`5c31849`): sin `<p>`,
  texto y aviso de REBOOT en `www/help/vpn-l2tp.md`. El `wan_mob.c` suelto de la VM acabó
  en la PR #20 (`3440ae0`).
- **Probado en placa 2026-10-19** (usuario): `pw1` con `attach lan0` + `vid 50` entre las
  dos W5 (`remote` = la IP `sfp0` del otro, como siempre): **solo pasa la VLAN 50**; vuelta
  atrás con `enable off` + reinicio, bien; consola, bien, con error al repetir puerto UDP
  local o `tunnel_id`.
- Al crear la VLAN de la prueba salió un fallo de la consola ajeno a L2TPv3 (`vlan > add`
  daba siempre "Too much entries"): rama **`fix-vlan-console`**, **fusionada (PR #22,
  `eda7ab6`)** y probada en placa. Comprobación del máximo al revés, argumentos en otro orden que la
  ayuda, no guardaba `name`, el apply llamaba a un `netmng vlan` que no existe (ahora
  `network restart`, como el menú network) y límite de 3 por interfaz. Después, `main`
  fusionado en la rama (`eb63394`) y dirección como IP/prefijo en consola y web
  (`548eb76`) y guardada en CIDR, sin netmask (`fbbd589`, ver `feedback_cidr.md`); **probado en placa 2026-10-19** (usuario).
- `bc66601` (propuesta del usuario): `tunnel_id` y puerto UDP local repetidos se rechazan
  **solo entre seudocables activos** (consola y web; sin mirar el enable general), para
  tener varios preconfigurados y activar uno. Aviso de REBOOT afinado: solo si cambian los
  segmentos con seudocable (attach, vid o stp de uno activo, o un segmento que gana el
  primero o pierde el último); cambiar cuál de varios del mismo segmento está activo se
  aplica sin reiniciar (el puente ya existe). **Probado en placa 2026-10-19** (usuario): dos
  preconfigurados con el mismo `tunnel_id`, se guarda, y cambiar el activo funciona sin
  reiniciar.
- Sin ver en placa: el enlace *Help* de la página. NOXIUM-MIB sin tocar (QoS sí lo hizo).
- Sin resolver (no hace falta para lo que se usa): si `ip l2tp` admite `local 0.0.0.0`;
  interop de `l2spec_type none` con Cisco/MikroTik.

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
  - `lanN` (solo modo sin switch; en modo switch los `lanN` ya son de `br0`): puente propio
    con el puerto y el seudocable; viaja todo, también tramas con etiqueta VLAN.
  - `br0` (modo switch): el seudocable entra como un miembro más de `br0` (con `stp` on,
    el STP es de toda la LAN).
  - una VLAN, **por interfaz + VID** (`attach 'lan0'` + `vid '100'`), no por nombre: el
    nombre de la subinterfaz es `<ifa>.<indice>` y cambia si se reordenan las VLAN. Solo
    esa VLAN viaja, sin etiqueta dentro del túnel.
- **Renombrado (acordado 2026-10-15)**: dnsmasq (`lan%d`/`br%d` en el código), cortafuegos y
  `lan6.c` (`pshmem->lan.ifa[]`) buscan la LAN por nombre. Para no tocarlos, cuando un
  `lanN` lleva seudocable `network.c` renombra el puerto a `lanNp` y crea un puente llamado
  **`lanN`** con la IP; con una VLAN, la subinterfaz pasa a `<ifa>.<i>p` y el puente se llama
  `<ifa>.<i>` (secundarias y rutas por interfaz siguen valiendo). `br0` no cambia.
- **El puente lo monta `network.c` al arrancar** (lee el paquete `l2tp`), para que la LAN
  funcione sin WAN; `l2tp.c` en `bridge start` solo crea túnel y sesión y mete o saca
  `l2_<nombre>` del puente. Si cae la WAN, la LAN local sigue igual.
- **IP del router en el segmento: opcional.** Si el segmento tenía IP (de `br0`, de la VLAN
  o del puerto) queda en el puente; sin IP es un cable transparente.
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
config setting                   # tipo setting (como GRE), no "config l2tp 'setting'"
	option enable 'off'

config tunnel 'sede1'            # nombre <= 12 (dispositivo l2_<nombre>)
	option enable 'on'
	option attach 'lan1'           # lanN | br0 (con vid: la VLAN de esa interfaz)
	option vid ''                  # vacio = la interfaz entera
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
- `network.c`: renombrado y puentes de los segmentos con seudocable (ver arriba). Hoy:
  `br0` con los `lanN` en modo switch (`NXSET_BRG_MAX = 1`), `lanN` = `ethN` renombrados
  con IP propia en modo sin switch, VLAN 802.1Q con `nnet_vlan_add_to_ifa` (sin filtrado de
  VLAN en el puente).
- Visto de paso: las VLAN no tienen reglas propias en el cortafuegos ni DHCP en dnsmasq
  (ninguno las conoce). Fuera de este tema; confirmar si es a propósito.
