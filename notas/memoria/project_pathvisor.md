---
name: project-pathvisor
description: pathvisor — demonio nuevo de vigilancia de caminos (R.74), hasta 8 monitores; sustituye a vpnvisor; fase 1 + webif fusionada (PR #10) y probada en placa 2026-10-07 (cambio de camino e IPsec); quedan fases 2-3 y rutas de túnel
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
- **2**: umbrales de RTT y pérdida (ampliar `keep`).
- **3**: `bfd` vía FRR. BFD **no se adelanta** (decisión del usuario, 2026-10-06).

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
  `method` icmp|tcp|bfd, `target` (IPv4/IPv6), `port` (tcp), `iface` **o** `source` (IP de
  origen; excluyentes, misma familia que `target`), `interval` (5),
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
- **Hueco**: las rutas de los túneles (`ip route RED ipsecN`/`tun_greN`) no llevan
  `distance` ni `monitor`: si cae la SA no hay cambio de camino. En `pendiente.md`.
- **`source`** (`4d2dc67`): `keep` tiene `src`: con ping `-I <IP>` (manda sobre `ifa`,
  busybox solo admite un `-I`), con tcp `bind()`. **Imprescindible por un túnel XFRM**:
  `ping -I ipsec1` sale con el origen que elige el kernel (192.168.10.1, de `lan0`), que no
  entra en los selectores de la SA y no pasa; con `-I 192.168.13.1` (red local del túnel) sí.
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
- **Sin probar**: el método `tcp` (y `bind()` a `source`); el POST de la página IPsec.

**Montaje de prueba (2026-10-07, VMs de Nacho).** WAN = SFP (no convive con `wwan0`):
`sfp0` 172.16.0.1/24, gw 172.16.0.2 (`uci set wan.wan.type=ethernet` y
`wan.@ethernet[0].ip/netmask/gateway` + `netmng wan restart`; ya estaba guardada en
startup: sobrevivió al reinicio). Gestión por `lan3` 192.168.13.1 (`ssh -i root-key
root@192.168.13.1`; las contraseñas de consola y web no las teclea Claude). Instalar apps:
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
