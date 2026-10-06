---
name: project-pathvisor
description: pathvisor — demonio nuevo de vigilancia de caminos (R.74), hasta 8 monitores; sustituye a vpnvisor; fases 0-3; fase 0 fusionada, fase 1 en rama pathvisor (6cbe77d); nada probado en placa
metadata:
  type: project
---

Requisito R.74: monitor de túnel/interfaz (disponibilidad y latencia extremo a extremo) con
acciones por umbral, p.ej. cambiar el tráfico de camino. Diseño acordado en la sesión
«Acceso a Luna» (2026-10-05) y confirmado por el usuario el 2026-10-06.

**Decisiones del usuario**
- `vpnvisor` se **descarta** (no está en `APPS_ALL`: en el RZ ni se compila; su IKEv2 iba
  por `stroke` y su DMVPN no funciona aquí). Se hace un demonio nuevo: **`pathvisor`**.
- Hasta **8 monitores** (tamaño de la memoria compartida).
- **Sin conmutación de SIM.**
- El keepalive de wanvisor (`mdm_keep.c`, recupera el enlace móvil) **se queda en
  wanvisor**; pathvisor puede consultar `wani_wan_is_up()` para no sondear por una WAN caída.
- Las rutas de GRE (y luego de IPsec) pasan a **staticd**.
- IPsec pasa a **rutado por interfaz con interfaces XFRM** (`ipsecN`, `if_id`), no VTI.

**Diseño**
- Sondas en UCI, una sección `monitor` por camino: `method` (`icmp` | `tcp` | `bfd`),
  `target`, `iface` opcional, `interval`, `timeout`, `down_count`, `up_count`, y en fase 2
  `rtt_max` / `loss_max`. `icmp` y `tcp` con la librería `keep` de zlib (IPv4/IPv6, salida
  por interfaz, histéresis; hoy no mide RTT, `KEEP_RTT_MAX` ya existe en `keep.h`). `bfd`
  lo hace FRR (`bfdd` + `bfd` en la ruta); pathvisor solo lee el estado.
- Las acciones van en el objeto vigilado, que nombra al monitor: estática
  (`option monitor 'x'`) → retirar/reponer la ruta en staticd con `vtysh` (no se guarda en
  disco: `frr.conf` es generado), entra la de respaldo con más distancia; túnel IPsec →
  reinicio (`swanctl --terminate` + `--initiate`) y, con interfaces XFRM, también cambio de
  camino por rutas.
- Estado en memoria compartida (arriba/abajo, RTT, pérdida, último cambio) para consola,
  webif y SNMP (R.59); cambios a syslog.

**Fases**
- **0 — hecha en código, sin probar en placa** (2026-10-06):
  `CONFIG_XFRM_INTERFACE=m` en `meta-noxium/.../routex_defconfig`, imagen reconstruida;
  rutas de GRE a staticd (PR #7); arreglos de `netmng/ipsec.c` e IPsec por interfaces
  XFRM `ipsecN` con sus rutas en staticd (PR #8, ver [[project-ipsec]]).
- **1 — hecha en código, rama `pathvisor` (`6cbe77d`, 2026-10-06), sin PR fusionada ni
  probar en placa.** Detalle abajo.
- **2**: umbrales de RTT y pérdida (ampliar `keep`).
- **3**: `bfd` vía FRR y webif (página de monitores; desplegable "Monitor" en rutas y
  túneles). BFD **no se adelanta** (decisión del usuario, 2026-10-06).

**Configuración: sonda centralizada, acción en el objeto** (decisión del usuario,
2026-10-06). El *cómo* (sonda) va en el paquete `pathvisor`; el *qué* (acción) en la ruta o
el túnel con `option monitor`. Motivos: una sonda manda sobre varios objetos; las estáticas
no son interfaces y GRE no tiene keepalive; estado en un solo sitio (consola, webif, SNMP);
pathvisor no lee la configuración de otros. Al revés no: las `route` son anónimas y se
renumeran. En IPsec el DPD (`monitorization none|dpd` en UCI) se llama **"DPD"** en consola
(`dpd on|off`) y webif (checkbox), para que "Monitor" sea solo pathvisor (PR #9).

**Fase 1 (rama `pathvisor`)**
- Demonio `pathvisor/` (en `APPS_ALL`, lo arranca zinit siempre; sin monitores no hace
  nada). UCI: `config monitor '<nombre>'` (solo con nombre, alfanumérico ≤15) con `enable`,
  `method` icmp|tcp|bfd, `target` (IPv4/IPv6), `port` (tcp), `iface`, `interval` (5),
  `timeout` (2), `down_count` (3), `up_count` (2), `retry` (300; 0 = una vez). Un hilo
  `keep` por monitor; el principal copia el estado a la shmem cada segundo. `bfd` se
  acepta pero queda "unknown" (fase 3). Configuración mal → sigue sin monitores (zinit no
  lo relanza en bucle).
- Shmem: `pshmem->path[NXSET_PATH_MAX]` (`struct shm_path_str`: nombre, estado
  `SHM_PATH_UNKNOWN|UP|DOWN`, método, contadores, último cambio, target) **al final** de
  `shm_str` (no mueve lo anterior); 2304 de 4096 bytes, `_Static_assert` contra `SHM_SIZE`.
  `shm_path_state(name)` en zlib.
- En cada cambio, `netmng monitor up|down <nombre>`; mientras siga caído se repite cada
  `retry`. Al arrancar y al parar, pathvisor limpia la shmem y llama a `netmng monitor
  apply` (repone todo lo retirado). Estado sin decidir = como arriba.
- Estáticas: `option monitor` y `option distance` (nueva, 1-255) en `route`.
  `routing_monitor_apply()` retira (`no ip route …`) o repone en caliente con `vtysh -c
  "configure terminal\n…"`, una llamada por ruta, sin mirar el código de retorno.
  `frr.conf` lleva **siempre** todas (cambiarlo reiniciaría FRR) y `routing_start()`
  reaplica el estado tras arrancar o reiniciar FRR. `route_line()` da la línea de staticd
  para `frr.conf` y para `vtysh`.
- IPsec: `option monitor` en `tunnel`. `ipsec_monitor_down()`: `--terminate --ike
  conn-tunN --force` y, si es `autostart`, `swanctl -i --child child-tunN` en segundo plano.
- Consola: menú `pathvisor` (`monitor <n> <método> <target> [<puerto>]`, `monitor <n>
  enable|iface|interval|timeout|down|up|retry <v>`, `monitor delete <n>`, `flush`, `status`;
  `info` con el estado de la shmem); `route <id> distance|monitor <v|none>` en routing;
  `monitor <n|none>` en ipsec (y fuera de su lista `remoteping`, no implementado). `netmng
  pathvisor restart` aplica la configuración. La página de rutas de la webif conserva las
  opciones nuevas al guardar (modifica sección a sección).
- **Sin decidir**: no se mira `wani_wan_is_up()` (una sonda por una WAN caída falla y ya).

**Probar en placa (fase 1)**: `vtysh -c` con varios comandos separados por salto de línea y
que `no ip route RED GW [IF] DIST` retire exactamente esa ruta; monitor `icmp` por
`ipsec1` + dos estáticas al mismo destino (una con `monitor`, otra con más distancia por la
WAN) → al cortar, `ip route` cambia, `status` dice DOWN y syslog lo cuenta; al volver,
repone; reinicio de FRR con el monitor caído (no vuelve la ruta); túnel IPsec con
`monitor` reiniciado al caer; parar pathvisor repone las rutas.

**GRE en staticd** (PR #7, `a65fde4`): `gre_frr_routes()` en `gre.c` escribe `ip route RED tun_greN` en
`frr.conf` (ruta por interfaz: staticd la instala cuando aparece el túnel); 
`gre_service_start()` regenera `frr.conf` (la webif aplica GRE con `bridge restart`, la
consola con `gre restart`), también con GRE deshabilitado. Las rutas GRE no dependen de la
LAN. Coste: cada `bridge start` (evento de WAN) valida `frr.conf` con `vtysh -C`. Prueba en
placa: ruta `proto static` en `ip route`, cae y vuelve con `ip link set tun_gre0 down/up`,
desaparece al deshabilitar GRE. Ver [[project-frr-routing]].
