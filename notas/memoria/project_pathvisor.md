---
name: project-pathvisor
description: pathvisor — vigilancia de caminos (R.74), hasta 8 monitores; sustituye a vpnvisor; fase 1 + webif (PR #10), rutas de túneles con monitor/distance (PR #11), RTT/pérdida y DEGRADED (PR #12), BFD vía bfdd (PR #13); todo probado en placa 2026-10-07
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
- **1 + webif — fusionada (PR #10, `17eac69`, 2026-10-07), probada en placa.** Commits:
  `6cbe77d` (fase 1), `4d2dc67` (`source`), `10c455a` (restart sin instancias dobles),
  `ea7c401` (webif), `5cd28eb` (túnel que solo responde no se reinicia). La webif estaba en la fase 3 y se adelantó a
  petición del usuario (no depende de BFD). Detalle abajo.
- **2 — fusionada (PR #12, `552b551`) y probada en placa**: RTT y pérdida, estado
  DEGRADED. Detalle abajo.
- **3 — BFD, fusionada (PR #13, `0043baa`) y probada en placa** (2026-10-07). Detalle
  abajo. Con esto R.74 tiene sus tres fases.

**Configuración: sonda centralizada, acción en el objeto** (decisión del usuario,
2026-10-06). El *cómo* (sonda) va en el paquete `pathvisor`; el *qué* (acción) en la ruta o
el túnel con `option monitor`. Motivos: una sonda manda sobre varios objetos; las estáticas
no son interfaces y GRE no tiene keepalive; estado en un solo sitio (consola, webif, SNMP);
pathvisor no lee la configuración de otros. Al revés no: las `route` son anónimas y se
renumeran. En IPsec el DPD (`monitorization none|dpd` en UCI) se llama **"DPD"** en consola
(`dpd on|off`) y webif (checkbox), para que "Monitor" sea solo pathvisor (PR #9).

**Fase 1 (PR #10)**
- Demonio `pathvisor/` (en `APPS_ALL`, lo arranca zinit siempre; sin monitores no hace
  nada). UCI: `config monitor '<nombre>'` (solo con nombre, alfanumérico ≤15) con `enable`,
  `method` icmp|tcp|bfd, `target` (IPv4/IPv6), `port` (tcp), `iface` y/o `source` (IP de
  origen, misma familia que `target`; juntos desde la PR #11), `interval` (5),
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
- IPsec: `option monitor` en `tunnel`. `ipsec_monitor_down()`, **solo con `autostart
  on`**: `--terminate --ike conn-tunN --force` y `swanctl -i --child child-tunN` en segundo
  plano. Con `autostart off` (la placa solo responde) **no se toca** (`5cd28eb`, decisión
  del usuario 2026-10-07): solo syslog "tunnel N is not the initiator, not restarted".
  Motivo: levantarlo es cosa del otro extremo, y tirarlo cada `retry` por una sonda que
  falla por otra causa tumbaría un túnel sano en bucle. Probado en placa.
- **Rutas de los túneles** (PR #11, `68d9578`, 2026-10-07): `option distance` y `option
  monitor` en cada túnel **IPsec y GRE**. La distancia va en su línea de `frr.conf` (`ip
  route RED ipsecN|tun_greN [DIST]`); el monitor caído **retira la ruta** (en IPsec además
  reinicia el túnel si `autostart on`; GRE solo la ruta). `routing_monitor_route()` común;
  `routing_monitor_apply()` trata estáticas, `ipsec_monitor_routes()` y
  `gre_monitor_routes()`. Consola: `distance` en ipsec, `tunnel <id> distance|monitor` en
  gre. Webif: Route Distance en IPsec, Distance/Monitor en GRE.
- **`source`** (`4d2dc67`) **e `iface` juntos** (PR #11): `keep` tiene `src`; el ping es el
  de **iputils** (`/bin/ping` → `ping.iputils`, no busybox), que admite **dos `-I`**
  (origen e interfaz); con tcp, `SO_BINDTODEVICE` + `bind()`. Por un túnel XFRM hacen falta
  **las dos**: con `-I ipsec1` solo, el kernel elige origen 192.168.10.1 (de `lan0`), fuera
  de los selectores; con `-I 192.168.13.1` solo, la sonda sigue a la tabla y, con la ruta
  del túnel retirada, va por el respaldo, contesta y el monitor oscila DOWN/UP (**visto en
  placa**). Atada a `ipsecN` sale por él aunque no haya ruta (el kernel da el destino por
  conectado a la interfaz) y sin SA falla. Para un túnel: `iface ipsecN` + `source <IP de
  la red local>`.
- **Restart** (`10c455a`): el `start-stop-daemon` de busybox **no tiene `--retry`**: manda
  TERM y vuelve. La instancia vieja, al salir, borraba el pidfile de la nueva y le vaciaba
  la shmem → zinit la relanzaba. Ahora el `stop` del init.d espera (hasta 10 s, luego
  KILL) y el demonio no toca el pidfile. (zcrond tiene el mismo patrón de `unlink`, sin
  efecto porque sale enseguida.)
- Consola: menú `pathvisor` (`monitor <n> <método> <target> [<puerto>]`, `monitor <n>
  enable|iface|source|interval|timeout|down|up|retry <v>`, `monitor delete <n>`, `flush`,
  `status`; `info` con el estado de la shmem); `route <id> distance|monitor <v|none>` en
  routing; `monitor <n|none>` en ipsec (y fuera de su lista `remoteping`, no implementado).
  `netmng pathvisor restart` aplica la configuración.
- **Webif** (`ea7c401`): Protocols > Path Monitors (`protocols-pathvisor.sh`, tabla de hasta
  8 con todos los campos + estado de `pathvisor -s`; el nombre de uno guardado no se edita
  porque lo citan rutas y túneles; vacío = valor por defecto, `uci set` con valor vacío
  borra la opción); columnas Distance y Monitor en Protocols > Routing; Monitor por túnel
  en VPN > IPsec; `monitor_list()` en `webif.sh`; tipos `monitor-name`/`monitor-iface` en
  `revalidate`; caso `pathvisor` en `apply.sh`. Probada como CGI en placa (GET y POST) y
  por el usuario en el navegador.
- **Sin decidir**: no se mira `wani_wan_is_up()` (una sonda por una WAN caída falla y ya).
- **Sin probar**: `bind()` de `tcp` a `source` (el método `tcp` se probó, prueba 6); el
  paso a UP de una ruta GRE con un túnel GRE real; las páginas de GRE y el campo Route
  Distance de IPsec en el navegador. El POST de la página IPsec (Monitor, Route Distance,
  DPD) se probó como CGI el 2026-10-07, ver [[project-ipsec]].
- **Prueba 3 (rutas de túnel) — OK 2026-10-07**: `monitor tun` con `iface ipsec1` +
  `source 192.168.13.1`; estática 10.30.0.0/24 via VM-B (172.16.0.3) `distance 50`, VM-B
  con 10.30.0.1 en `dum0`. `systemctl stop strongswan` en VM-A → ruta del túnel retirada,
  `S>* [50/0] via .3`, ping desde la LAN contesta VM-B, monitor DOWN 0/138 en 7 min sin
  oscilar, reintento cada 60 s. `systemctl start strongswan` → túnel arriba en el siguiente
  reintento, `path UP`, ruta de vuelta a `ipsec1`. GRE (montaje provisional ya deshecho):
  `ip route 10.40.0.0/24 tun_gre0 30` y retirada con el monitor caído.

**Fase 2: RTT y pérdida** (PR #12, `552b551`, 2026-10-07, decisiones del usuario: estado
DEGRADED aparte, pérdida por sondas sobre una ventana, valores por defecto)
- `keep`: RTT de cada sonda (icmp: de la salida del ping de iputils, "rtt
  min/avg/max/mdev"; tcp: lo que tarda la conexión) y ventana de las últimas `window`
  sondas con RTT medio y pérdida (`run.hist[]`, `rtt_avg_us`, `loss_pct`, `count_win`).
  El ping se lanza **sin shell** con `proc_noshell_out()` (zlib, nueva: argv separado,
  salida del hijo, `pipe2(O_CLOEXEC)`). wanvisor no cambia (`window` 0).
- Opciones: `rtt_max` (ms, 1-60000), `loss_max` (%, 0-100), vacías = sin límite;
  `window` (2-30, 10).
- **DEGRADED** (`SHM_PATH_DEGRADED`): ventana llena y RTT medio o pérdida por encima del
  límite; vuelve a UP tras `up_count` sondas seguidas dentro; **DOWN manda**. Acción
  `netmng monitor degraded`: retira las rutas (`routing_monitor_route()` retira con DOWN o
  DEGRADED), **no reinicia túneles** ni repite con `retry`.
- Shmem `rtt_us`/`loss`; `pathvisor -s`, consola (`monitor <n> rttmax|lossmax|window`),
  web (tres columnas) y syslog ("path DEGRADED (rtt X ms, loss Y% in the last N probes)").
- **Recomendación** (en ayuda y web): en un enlace con pérdida, el monitor de un túnel
  IPsec sin límites cae a DOWN con 3 fallos seguidos y lo reinicia (visto con 40 %):
  ponerle `loss_max` y un `down_count` más alto.
- **Prueba 4 — OK 2026-10-07** (`vma` con `rtt_max 100`, `loss_max 20`, `window 5`;
  `netem` en VM-A): 200 ms → DEGRADED en segundos, ruta a VM-B, tráfico ~1 ms; `tun` sin
  límites sigue UP con 202 ms y no se reinicia. Sin retardo → UP (media 41 ms, ya bajo
  el límite) y ruta de vuelta. 40 % de pérdida → DEGRADED, DOWN con 3 seguidas,
  DEGRADED otra vez, sin volver a la principal entre medias; sin pérdida → UP.
- Con `tcp` el RTT es el de la conexión (visto en la prueba 6). La web la vio el usuario
  en el navegador al probar la fase 3.

**Fase 3: BFD** (PR #13, `0043baa`, 2026-10-07; decisiones del usuario: actúa pathvisor,
no el `bfd` de staticd; netmng genera las sesiones leyendo el paquete `pathvisor`;
300 ms × 3, `multihop` off)
- netmng `bfd.c` (nuevo): por cada monitor `method bfd` escribe en `frr.conf` `bfd` /
  `peer TARGET [multihop] [local-address SOURCE] [interface IFACE]` con
  `bfd_interval`/`bfd_multiplier`, y `bfdd=yes` en `daemons`. Cortafuegos: UDP 3784 (4784
  multisalto) **solo desde el otro extremo** y por su interfaz (`bfd_peers_walk()`); sin
  él la sesión no subía (INPUT DROP). `netmng pathvisor restart` regenera antes
  `frr.conf` (routing start) y el cortafuegos.
- pathvisor: un `vtysh -c "show bfd peers json"` por vuelta (1 s) para todas las
  sesiones; busca por `peer` (y `local`/`interface` si el monitor tiene source/iface);
  `up` → UP, lo demás → DOWN; 15 s de margen al arrancar. Mismas acciones que icmp/tcp.
  Sin RTT ni pérdida ("-"); no usa interval/timeout/down/up/rtt_max/loss_max.
- Detección ≈ tiempo de BFD (0,9 s) + hasta 1 s de lectura. Para bajar del segundo
  quedaría el `bfd` nativo de staticd (`ip route … bfd`), descartado por ahora (lo
  retiraría FRR, no pathvisor, y habría que evitar que actúen los dos).
- FRR 9.1.3 acepta `bfd`/`peer … local-address … interface …`, `multihop` e `ip route …
  bfd [multi-hop] [source]` (comprobado con `vtysh -C`). `bfdd` está en la imagen
  (`/usr/libexec/frr/bfdd`).
- **Arreglos salidos al probar**: `chk_is_unsigned()` escribía en `*pn` con `NULL`
  (netmng se caía; la consola de pathvisor desde la PR #10 también, en `monitor <n>
  interval|timeout|down|up|retry|rttmax|lossmax|window` y alta tcp con puerto); ahora
  admite `NULL`. `routing_start()` decidía si FRR corría con `frr status` tras instalar el
  `daemons` nuevo: con un daemon recién añadido (bfdd, ospfd, bgpd) fallaba y no
  reiniciaba; ahora mira `watchfrr` (`/var/run/frr/watchfrr.pid`) y reinicia también si
  le falta un daemon. `include/proc_n.h` vuelto a CRLF.
- **Prueba 5 — OK** (FRR con `bfdd` en VM-A: `apt install frr`, `bfdd=yes`, `peer
  172.16.0.1 local-address 172.16.0.2 interface enp0s8`): monitor `vmabfd` (bfd a
  172.16.0.2, `source 172.16.0.1`, `iface sfp0`) y la ruta principal a 10.20.0.0/24 con
  `monitor vmabfd`. Sesión arriba → UP; `systemctl stop frr` en VM-A → DOWN y ruta a
  VM-B mientras `vma` (icmp) sigue UP; `start` → UP y ruta de vuelta.
- Sin probar: multisalto, BFD por un túnel.

**Prueba 6 — consola y `tcp` (2026-10-07)**, por `ssh -tt` (por tubería la consola no va,
ver `pendiente.md`): alta `icmp` y `tcp` con puerto, las 13 opciones (`interval` …
`multihop`, que antes de la PR #13 tiraban la consola), 8 valores no válidos rechazados con
su mensaje, `rttmax none`, `info`, `exec` (regenera FRR, cortafuegos y pathvisor) y
`monitor delete`. **`tcp`**: al 22 de VM-B UP con RTT ~1,7 ms (lo que tarda la conexión);
a un puerto cerrado DOWN en ~5 s (3 fallos con interval 2), 100 % de pérdida. Monitores de
prueba borrados. Detalle estético: `info` muestra en blanco las opciones no escritas en
UCI (monitores creados a mano con `uci`); la consola las escribe con su valor por defecto
al hacer `exec`.

**Montaje de prueba (2026-10-07, VMs de Nacho).** WAN = SFP (no convive con `wwan0`):
`sfp0` 172.16.0.1/24, gw 172.16.0.2 (`uci set wan.wan.type=ethernet` y
`wan.@ethernet[0].ip/netmask/gateway` + `netmng wan restart`; ya estaba guardada en
startup: sobrevivió al reinicio). Gestión por `lan3` 192.168.13.1 (`ssh -i root-key
root@192.168.13.1`; `console` lanzado como root no pide contraseña; la de SSH/web la teclea el usuario). Instalar apps:
copiar `apps-rzg2ul.tar.gz` a `/tmp`, `tar --exclude=usr/local/parameters -xzf … -C /`,
`sync`, `reboot` (ojo: en el procedimiento escrito ponía `pararemeters`; con la errata se
sobrescribe la configuración guardada). La configuración de las pruebas (estáticas,
monitores, túnel) está **solo en running**.
SFP → switch (FO) → PC de VMs (Ubuntu 24 con swanctl, en bridge):
- VM-A 172.16.0.2, `dum0` con 10.20.0.1/24 y 10.30.0.1/24; VM-B 172.16.0.3, `dum0` con
  10.20.0.1/24 (`ip link add dum0 type dummy`…). Sin ruta de vuelta: la placa hace
  MASQUERADE por la WAN. Cortes con `ip link set IF down` dentro de la VM.
- **Prueba 2 (IPsec) — OK 2026-10-07**: túnel 1 PSK placa↔VM-A, `local_access on`,
  `local_subnet 192.168.13.0/24`, `remote_subnet 10.30.0.0/24`, `autostart on`, DPD off,
  `monitor tun` (icmp 10.30.0.1 `source 192.168.13.1`, interval 2, timeout 1, retry 60);
  VM-A con `start_action = none`. `swanctl --terminate` en VM-A → 3 fallos → `path DOWN` →
  netmng `restarting tunnel 1` → túnel arriba en <1 s → `path UP` ~4 s después. Con VM-A
  caída, el `retry` relanza cada 60 s hasta que vuelve.
- **Prueba 1 (cambio de camino) — OK 2026-10-07**: monitor `vma` icmp 172.16.0.2 `iface
  sfp0` (interval 2, timeout 1); ruta 10.20.0.0/24 via .2 `monitor vma`; respaldo via .3
  `distance 50`. Apagar VM-A → ~6 s → `withdrawn`, `S>* [50/0] via .3`, ping a 10.20.0.1
  sigue (contesta VM-B). `netmng routing stop`/`start` con VM-A caída: la principal no
  vuelve (hueco de <1 s entre que staticd carga `frr.conf` y se reaplica). Encender VM-A →
  `restored`, vuelve `[1/0] via .2`. Parar pathvisor con VM-A caída repone la principal;
  zinit lo relanza en ~1 s y la retira de nuevo a los ~8 s. Confirmado que `vtysh -c` con
  varios comandos por salto de línea y `no ip route RED GW DIST` funcionan.
- VM-A (Ubuntu 24): `swanctl.conf` en `/etc/swanctl/conf.d/routex.conf` (`local_addrs
  172.16.0.2`, `remote_addrs 172.16.0.1`, ids por IP, `aes128-sha256-curve25519` en IKE y
  ESP, hijo `lan` con `local_ts 10.30.0.0/24`, `remote_ts 192.168.13.0/24`); servicio
  `strongswan` (charon-systemd), no `strongswan-starter`. Erratas vistas: `local_addres`
  (el servicio falla: swanctl descarta la conexión) y `remote_ts` ausente (`remote:
  dynamic` → `TS_UNACCEPTABLE` en la placa).

**GRE en staticd** (PR #7, `a65fde4`): `gre_frr_routes()` en `gre.c` escribe `ip route RED tun_greN` en
`frr.conf` (ruta por interfaz: staticd la instala cuando aparece el túnel); 
`gre_service_start()` regenera `frr.conf` (la webif aplica GRE con `bridge restart`, la
consola con `gre restart`), también con GRE deshabilitado. Las rutas GRE no dependen de la
LAN. Coste: cada `bridge start` (evento de WAN) valida `frr.conf` con `vtysh -C`. Prueba en
placa: ruta `proto static` en `ip route`, cae y vuelve con `ip link set tun_gre0 down/up`,
desaparece al deshabilitar GRE. Ver [[project-frr-routing]].
