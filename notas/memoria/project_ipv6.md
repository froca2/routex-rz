---
name: project-ipv6
description: "IPv6 en LAN y WAN y DHCP con dnsmasq (R.49, R.56, R.76): qué hay hecho, dónde está en el código, cómo se configura y qué queda"
metadata:
  type: project
---

Escenario decidido (2026-10-04): **red privada** (APN privada o túneles hacia la red del
cliente). El prefijo de la LAN lo configura el usuario (ULA o del cliente). El usuario no
descarta el **prefijo delegado (DHCPv6-PD)** del operador: ya lo usaron en otros equipos.

**Hecho y fusionado en `main` (PR #2 a #5, 2026-10-04/05):**
- **LAN** (`ipv6-lan`): opción `ip6` (dirección/prefijo, o `pd`) en `network.@switch`/`@lan`;
  `network.@ipv6[0].enable` (activo salvo `off`; **las configuraciones de fábrica 6.2.1 lo
  traen a `off`**, la consola `network` avisa). `nnet_ifa_add_address6()` en zlib.
- **dnsmasq sustituye a kea** (`ipv6-dnsmasq`): un solo `netmng/source/dnsmasq.c` (antes
  `dhcp4.c`) genera `/tmp/dnsmasq.conf` (enlace desde `/etc/dnsmasq.conf`), lo valida con
  `dnsmasq --test` y arranca `/etc/init.d/dnsmasq`; `netmng dhcp4|dhcp6|dnsmasq` lo regeneran
  entero. DNS: el router reenvía a `resolv.conf` y se reparte a sí mismo (DHCPv4 y DHCPv6/
  RDNSS); solo escucha en br0/lanN del hardware. RA con `enable-ra` y
  `dhcp-range=...,constructor:<if>` (sigue el prefijo de la interfaz, fijo o delegado):
  DHCPv6 apagado → `ra-only`, stateless → `ra-stateless`, stateful → pool + `slaac`.
  `netmng/source/lan6.c` reúne las LAN con IPv6 y el paquete UCI `dhcp6` (enable, mode,
  leasetime, pool_start/end, dns_primary/secondary, relay_server). `parsedhcp4` lee
  `/tmp/dnsmasq.leases` (IPv4 e IPv6). Cortafuegos: 53 udp/tcp en la LAN.
- **Relay** (`dhcp6-relay`): DHCPv6 `mode relay` + `relay_server` (unicast); en cada LAN
  `dhcp-relay=<IPv6 del router>,<servidor>` más el rango de stateful solo para los flags del
  RA (en dnsmasq 2.90 el relay tiene preferencia en las peticiones, `dhcp6.c`; los flags salen
  del rango, `radv.c`). DHCPv4 `mode server|relay` + `relay_server` en `dhcp4.@dhcp[0]`,
  67/udp en todas las LAN activas. Sin multicast (`ff05::1:3`) ni varios servidores.
- **WAN Ethernet / SFP** (`wan-dhcp-client`): wanvisor (`wan_eth.c`) lanza **dhcpcd 10.0.6**
  según `wan.@ethernet[0]`: `proto static|dhcp`, `dhcp6 on` (IA_NA), `pd on` + `pd_len`
  (IA_PD, un /64 por LAN con `ip6 pd`, sla_id consecutivo). Configuración en
  `/tmp/dhcpcd-sfp0.conf`; `script /usr/bin/wan_dhcpc_hook.sh` en lugar de dhcpcd-run-hooks
  (solo DNS → `/etc/ppp/resolv.conf`, no toca `/etc/resolv.conf`). IPv6 estática: `ip6` +
  `gateway6` (admite link-local). Cortafuegos: 68 y 546 en la WAN antes de las ACL.
  Arreglado de paso: `wan_eth.c` nunca marcaba `configured` (la IP estática de la SFP no se
  aplicaba nunca) y la consola `wan > ethernet` usaba `interface`/`nexthop` del Routex
  antiguo.
- **Yocto** (meta-noxium): `5fefea4` kea fuera, dnsmasq dentro
  (`PACKAGECONFIG = "dhcp dhcp6 inotify loop no-id"`, `INITSCRIPT_PARAMS = "disable"`) y
  `PACKAGE_ARCH` antes del `inherit packagegroup`; `55b6c64` dhcpcd.

**Probado en placa** (2026-10-05, noswitch, `lan3` con `fd00:13::1/64`, PC Windows): DHCPv4,
DNS de la LAN, RA (SLAAC, ruta por defecto, RDNSS), ping y nslookup por IPv6, DHCPv6
stateless y stateful; web y consola del relay. **Sin probar**: reenvío real del relay,
cliente DHCP y PD de la SFP, IPv6 estática en la SFP, tráfico LAN↔WAN por IPv6 y reglas
IPv6 desde la WAN (se probará al validar la WAN por SFP con los routers de la oficina).

**Cortafuegos IPv6 desde la WAN con prefijo variable**: Firewall > IPv6 ya acepta destino
`IPv6/máscara` (`local-ipv6-dst`), p. ej. `::10/::ffff:ffff:ffff:ffff` para filtrar solo la
parte baja (lo que usaron en otros equipos). Los equipos necesitan la parte baja estable
(EUI-64, token o reserva DHCPv6; con privacy o stable-privacy RFC 7217 cambia con el
prefijo); con PD mayor que /64 y varias LAN, la máscara debe incluir los bits de subred.

**WAN móvil**: el usuario no quiere cliente DHCP ahí (2026-10-05). Sin él no hay PD: el
contexto PDP solo da un /64; alternativas, una ruta fija del operador (*framed route*, se
configura el prefijo a mano en la LAN) o RFC 7278. Si la APN privada da IPv6, falta la parte
QMI: `worker_qmi.sh` solo pone IPv4 e `ipv4v6` necesita dos sesiones WDS.

**Decidido sin cambiar**: con ACL de WAN activa, los RA de la WAN (ICMPv6) van detrás del
salto a `ACL_WAN` y se descartarían.

**Why:** R.49 (IPv4 e IPv6), R.56 (DHCP servidor, relay y cliente, IPv4 e IPv6), R.76
(filtros IPv6). **How to apply:** partir de aquí antes de tocar IPv6 o DHCP; el estado
pendiente está en `pendiente.md`. Ver [[project-frr-routing]] y [[project-functional-requirements]].
