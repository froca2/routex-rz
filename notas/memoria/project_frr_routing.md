---
name: project-frr-routing
description: "Migración del rutado de Quagga a FRR 9.1 en sbox (R.54 OSPF, R.55 BGP) — decisiones tomadas, backend netmng hecho, pendiente webif y consola"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-22T15:33:02.551Z
---

El rutado dinámico pasa de Quagga (que ya ni estaba en la imagen) a **FRR 9.1**, para cubrir
R.54 (OSPF v4/v6) y R.55 (BGP v4/v6). Ver [[project-functional-requirements]].

**Decisiones del usuario (2026-09-22):**
1. **RIP se elimina** (no está en los requisitos y estaba muerto).
2. **Rutas estáticas en `staticd`** dentro de `frr.conf`, no con `ip route ... proto nox`
   (así `redistribute static` es preciso y hay IPv6 gratis).
3. **Configuración híbrida, empezando por el "modo experto"**: texto FRR nativo guardado en
   **base64** en `routing.@frr[0].config` (una opción UCI; límite WUCI_MAX_VALUE_SIZE=16384,
   ~12 KB de texto). La parte modelada (OSPF/BGP básicos) se añadirá después.

**Hecho y probado en placa (2026-09-23):** `netmng/source/routing.c` genera `/etc/frr/frr.conf` (estáticas +
texto nativo) y `/etc/frr/daemons` (ospfd/ospf6d/bgpd según bloques `router ...`, bfdd con
cualquiera de ellos), **valida con `vtysh -C -f`** antes de instalar y solo reinicia FRR si
algo cambia. Sin estáticas ni texto, para FRR. Supervisa `watchfrr`, no zinit.
`zinit/source/init_quagga.c` borrado, símbolos RIP fuera de `nxset.h` y `chk_n.h`.

**Validado en placa:** estáticas instaladas por staticd (`S>*`), OSPF activo, `daemons`
generado, reinicio solo cuando cambia algo, y `zserv.api` de `frr` (la carrera de FRR 9.1
se arregló subiendo a **9.1.3** con la fase A de capas, ver [[project-yocto-layer-cherry-pick]]).

**Webif hecha (2026-09-23, sin probar en placa):** `protocols-routing.sh` con un área de texto
para la configuración FRR nativa; guarda en base64 (`/bin/base64 -w 0`, quitando el CR que
mete el navegador), pinta con `/usr/bin/html_escape` y **valida con `vtysh -C -f` antes de
guardar**, así el error sale en la página y no solo en el syslog. Límite 12000 bytes de texto.

**Consola hecha (2026-09-23, sin probar en placa):** `mod_routing.c` sin RIP (structs, listas,
secciones y ayuda de comandos que ni existían) y con `frr show|clear|paste|load zmodem|save
zmodem`. `paste` usa `fgets` y no `zmod_read_line`, que devuelve 0 también ante una línea
vacía o que empiece por `#`. Todo cambio se valida con `vtysh -C` antes de aceptarse, y el
base64 de la consola (`cry_b64_encode`) es idéntico al de la webif (`base64 -w 0`).

**Estáticas IPv6 y reenvío IPv6 (2026-09-23, sin probar en placa):** las rutas estáticas
aceptan IPv4 e IPv6 (`chk_is_route_pair` exige que destino y gateway sean de la misma
familia; `netmng/routing.c` emite `ip route` o `ipv6 route` según el destino y descarta con
aviso las mezcladas). En la webif, tipo `cidr` nuevo en `revalidate.c` y comprobación de
familia. `netmng/network.c` activa `net.ipv6.conf.all.forwarding=1`, y el nuevo
`nnet_ifa_accept_ra()` pone `accept_ra=2` **solo en la WAN** (`wan_eth.c` y
`worker_qmi.sh`): con el reenvío activo el kernel ignora los RA salvo que valga 2, y en la
LAN se dejan ignorados a propósito para que un RA ajeno no instale una ruta por defecto.

**Pendiente:** probar en placa lo anterior, la parte modelada, y tener en cuenta R.60 (VRF) y R.74
(`bfdd` para detección de caída de camino). R.74 lo llevará `pathvisor`, ver
[[project-pathvisor]]. Las rutas de los túneles GRE (`tun_greN`, PR #7) e IPsec (`ipsecN`,
PR #8) también van en `frr.conf`, en bloques propios que no dependen de la LAN.

**Nombres de protocolo de ruta (PR #14, fusionada 2026-10-07):** iproute2 6.7 trae la
lista en `/usr/lib/iproute2/rt_protos`; un `/etc/iproute2/rt_protos` la sustituye entera y
después se suman los `rt_protos.d/*.conf`. Las apps ya no instalan `rt_protos`, sino
`/etc/iproute2/rt_protos.d/nox.conf` (fuente `files/source/etc-iproute2-rt_protos.d/`) con
`nox` (200) y `noxb` (201), que usa netmng (`routing.c`, `bridge.c`), más los de FRR
(186-197), que la receta de frr no instala. El 196 (staticd) se llama **`frr-static`**,
porque `static` ya es el 4 del kernel: `ip route show proto frr-static`. Probado en placa el 2026-10-07. Ojo al probar a mano:
`ip route flush proto noxb` se lleva también la ruta por defecto de la WAN, que es `noxb`.

**Why:** `frr.conf` pasa a ser generado: lo guardado con `vtysh write memory` se pierde al
regenerar. `zebra`, `staticd` y `mgmtd` arrancan siempre (`frrcommon.sh`).
