---
name: feedback-cidr
description: El usuario prefiere notación CIDR (IP/prefijo) sobre IP + máscara donde se pueda, también en lo guardado; se migra paquete a paquete (netmng + consola + web + XML a la vez); hecho VLAN y network (LAN)
metadata:
  type: feedback
---

El usuario prefiere la notación **CIDR** (`192.168.50.1/24`) a IP + máscara por separado,
**donde sea posible**, en la consola, en la web **y en lo guardado** (`option ip` con el
prefijo, sin `netmask`). Se va haciendo **poco a poco** (decisión 2026-10-19).

**Why:** más corta y menos propensa a errores. El W5 es un desarrollo nuevo: no hay
equipos con configuraciones guardadas que mantener ni XML de configuración hechos fuera
del repo (usuario, 2026-10-19), así que no hace falta leer los dos formatos. "Tenemos
bastante libertad para cambiar estas cosas".

**How to apply:**
- **Paquete a paquete, cada uno completo en el mismo cambio**: quien lo lee (netmng,
  wanvisor...), la consola, la web y los XML 0.1.0. Mientras dure la migración conviven
  paquetes en un formato y en otro, pero cada uno coherente.
- Guardar en `option ip` la IP/prefijo (se mantiene el nombre `ip`) y quitar `netmask`.
  Para una dirección de interfaz, prefijo 1..32. En netmng, `nnet_ifa_add_cidr` (zlib).
- Consola y web siempre iguales: un solo campo IP/prefijo, y así en `info` y tablas.
- Hecho: **VLAN** (PR #22, `eda7ab6`: `548eb76` consola y web, `fbbd589` guardado en
  CIDR; revalidate `vlan-addr`, `chk_is_vlan_addr`), probado en placa 2026-10-19.
- Hecho: paquete **network** entero (LAN, switch, dummy y secundarias), rama `lan-cidr`
  (`96f1a98`), probado en placa 2026-10-20; PR pendiente de abrir/fusionar: netmng con
  `ifa_add_cidr` (también la VLAN), dnsmasq parte el CIDR en IP y máscara para
  `dhcp-relay`/`dhcp-range`; consola `<iface> <ip/len>`, `dummy add <ip/len>`,
  `secondary add <iface> <ip/len>`; web con un campo Address/Prefix; revalidate
  `lan-addr`, `chk_is_lan_addr` (1..32); XML 0.1.0.
- Pendientes con IP + máscara: WAN Ethernet (`wanvisor/wan_eth.c`, `ifas.c`, `mod_wan.c`,
  `network-wan.sh`, `status-wan.sh`), DMVPN (`vpnvisor`).
