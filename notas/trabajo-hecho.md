# Trabajo hecho (sesiones del 2026-09-11 al 2026-10-06)

Rutas de apps relativas a `/home/noxium/sbox/apps` en la VM (hoy clon del repo `froca2/routex-rz-apps` de GitHub).
Rutas de Yocto relativas a `/nox/yocto-routex-rz6` en luna.

---

## 1. Sustitución de Quagga por FRR (requisitos R.54 OSPF y R.55 BGP)

Quagga estaba declarado en el código pero **ya no existía en la imagen** (scarthgap no trae
receta de quagga). Se pasó a **FRR 9.1.3**.

### Lado Yocto

- `frr` se declara en `meta-noxium/meta-routex/recipes-core/packagegroups/packagegroup-nox-core.bb`.
  La receta es la de la capa de terceros:
  `meta-openembedded/meta-networking/recipes-protocols/frr/frr_9.1.3.bb`.
  **No hay bbappend propio de frr**, se usa tal cual.
- `RM_WORK_EXCLUDE += "... frr ..."` en `build/conf/local.conf` (y en
  `meta-noxium/meta-routex/conf/templates/local.conf.sample`) para poder mirar su `work/`.
- La versión 9.1.3 llegó con la actualización de capas (punto 6); con FRR 9.1 había una
  carrera al crear `zserv.api`, ver `pendiente.md`.

### Decisiones de diseño (las tomó el usuario)

1. **RIP se elimina** por completo: no está en los requisitos y el código estaba muerto.
2. **Las rutas estáticas pasan a `staticd`** dentro de `frr.conf`, en lugar de instalarse con
   `ip route ... proto nox`. Así `redistribute static` es exacto y sale IPv6 gratis.
3. **Configuración híbrida, empezando por el "modo experto"**: un bloque de texto FRR nativo
   que el usuario escribe tal cual, guardado en **base64** en la opción UCI
   `routing.@frr[0].config`. La parte modelada (OSPF/BGP con campos) se hará después.
   Límite: `WUCI_MAX_VALUE_SIZE` = 16384 → unos 12 KB de texto.

### Backend: `netmng/source/routing.c` (reescrito)

Genera y valida la configuración; **`frr.conf` pasa a ser un fichero generado**, así que lo
que se guarde con `vtysh write memory` se pierde en la siguiente regeneración.

- Ficheros que produce: `/etc/frr/frr.conf` y `/etc/frr/daemons`
  (constantes `FRR_CNF_FILE`, `FRR_DAEMONS_FILE`, modo `0640` propietario `frr:frr`, como los
  instala el paquete).
- `frr_raw_decode()` — saca el texto nativo del base64 de UCI.
- `frr_conf_write()` — escribe las estáticas como `ip route <cidr> <gw> [ifname]` o
  `ipv6 route …` según la familia del destino (`chk_is_cidr6()`), normaliza `/32` y `/128`,
  y descarta con aviso en syslog las rutas cuyo destino y gateway no son de la misma familia.
- `frr_daemons_detect()` / `frr_daemons_write()` — decide qué daemons arrancar mirando los
  bloques `router …` del texto nativo: `ospfd`, `ospf6d`, `bgpd`, y `bfdd` si hay cualquiera
  de ellos. `zebra`, `staticd` y `mgmtd` arrancan siempre (`frrcommon.sh`).
- **Validación previa con `vtysh -C -f <fichero>`** (`FRR_VTYSH = /usr/bin/vtysh`) antes de
  instalar nada: no hace falta que los daemons estén corriendo.
- `routing_start()` — instala solo si algo cambió y **solo entonces** reinicia FRR con
  `/etc/init.d/frr`. Sin estáticas ni texto nativo, para FRR. La supervisión la hace
  `watchfrr`, no `zinit`.
- Mantiene el `ip route replace 127.0.0.0/24` que ya había.

### Consola: `console/source/mod_routing.c`

- Fuera todo RIP: structs, listas, secciones y entradas de ayuda de comandos que además
  nunca se habían implementado en `mod_cmds` (418 → 314 líneas), y luego +FRR (552).
- Comandos nuevos: `frr show`, `frr clear`, `frr paste`, `frr load zmodem`, `frr save zmodem`.
- `frr paste` usa `fgets`, **no** `zmod_read_line()`, que devuelve 0 también ante una línea
  vacía o que empiece por `#`. Terminador: una línea con un solo `.`.
- El ZMODEM está calcado de `save_cmds` de `mod_root`.
- Todo cambio se valida con `vtysh -C` antes de aceptarse, y el base64 de la consola
  (`cry_b64_encode`) es intercambiable con el de la webif (`base64 -w 0`).
- Las rutas estáticas admiten IPv4 e IPv6, con `chk_is_route_pair()` para la familia.

### Web: `webif/files/www/cgi-bin/protocols-routing.sh`

- Área de texto para la configuración FRR nativa: guarda en base64 con `/bin/base64 -w 0`
  quitando los CR que mete el navegador, y pinta con `/usr/bin/html_escape`
  (el contenido se imprime **fuera** del heredoc).
- `validate_frr()` **valida con `vtysh -C` antes de guardar**, de modo que el error sale en la
  página y no solo en el syslog. Límite 12000 bytes.
- Tipos de ruta `cidr` e `ipv4v6`, con comprobación de que destino y gateway son de la misma
  familia; el error se engancha en `rc` (`route_err`).
- Al guardar cualquier cosa de routing se ejecuta `webif/files/usr/lib/webif/apply.sh`, que
  lanza `netmng routing restart`.

### Validadores y limpieza

- `webif/source/revalidate.c` — tipo nuevo `cidr`.
- `include/chk_n.h`:
  ```c
  #define chk_is_route_target(s)   (chk_is_cidr4(s)||chk_is_cidr6(s))
  #define chk_is_route_gateway(s)  (chk_is_ipv4(s)||chk_is_ipv6(s))
  #define chk_is_route_pair(t,g)   ((chk_is_cidr4(t)&&chk_is_ipv4(g))||(chk_is_cidr6(t)&&chk_is_ipv6(g)))
  ```
- **`zinit/source/init_quagga.c` borrado** y símbolos RIP fuera de `include/nxset.h` y
  `include/chk_n.h`.

### Estado

Probado en placa: estáticas instaladas por `staticd` (`S>*` en `show ip route`), OSPF activo,
`/etc/frr/daemons` generado, reinicio solo cuando cambia algo, `zserv.api` con propietario
`frr`. Webif y consola probadas. Falta la parte modelada (OSPF/BGP con campos).

---

## 2. IPv6: estáticas y reenvío

- Las estáticas ya admiten las dos familias (arriba).
- `netmng/source/network.c` — activa `net.ipv6.conf.all.forwarding=1`.
- `zlib/source/nnet/nnet_ifa_accept_ra.c` (**nuevo**) + declaración en `include/nnet.h`:
  `nnet_ifa_accept_ra(ifa, valor)` escribe `/proc/sys/net/ipv6/conf/<if>/accept_ra`.
  Se pone a **2 solo en la WAN** (`wanvisor/source/wan_eth.c` y
  `wanvisor/source/scripts/worker_qmi.sh`): con el reenvío activo el kernel ignora los RA
  salvo que valga 2, y en la LAN se dejan ignorados a propósito para que un RA ajeno no
  instale una ruta por defecto.

Pendiente: el direccionamiento IPv6 en sí (LAN/WAN), ver `pendiente.md`.

---

## 3. NTPv4 con autenticación (requisito R.57)

- `meta-noxium/meta-routex/recipes-core/busybox/configs/ntpd.cfg`:
  `CONFIG_NTPD=y`, `CONFIG_FEATURE_NTPD_SERVER=y`, `CONFIG_FEATURE_NTPD_CONF=y`,
  **`CONFIG_FEATURE_NTP_AUTH=y`**. Lo monta `busybox_%.bbappend`.
- `zcrond/source/sched_task_sync.c` — `ntp_auth_keyfile()` escribe
  `/var/run/ntp-client.keys` con modo 0600, lanza
  `ntpd -n -q -k <fichero> -p keyno:<N>:<servidor>` y **borra el fichero después**.
  Traza `NTP sync (authenticated, key %d)` o `NTP sync skipped: invalid authentication settings`.
- `zcrond/Makefile` — `LIBS = $(ZLIB) -lcrypto`.
- `include/chk_n.h` — `chk_is_ntp_keyid/keytype/key_md5/key_sha1/key`.
- `console/source/mod_ntp.c` y `webif/files/www/cgi-bin/protocols-ntp.sh` — campos de clave
  (id, tipo MD5/SHA1, clave) con validación cruzada. `webif/source/revalidate.c`: tipos
  `ntpkey-md5` y `ntpkey-sha1`.
- Solo claves simétricas MD5/SHA1, que es lo que sabe el `ntpd` de busybox. El `keyid` queda
  configurable (decisión explícita del usuario, no se fija a 1).

Probado en placa, caso positivo y negativo (con clave mal, falla).

---

## 4. Nombres de interfaz WAN por memoria compartida

Se eliminó el renombrado de interfaces (`ppp0`, `wwan0`… ya no se renombran) y los nombres
reales se publican en shmem:

- `wanvisor/source/ifas.c` — reescrito, guiado por nombre (`ifa_id_by_name()`), un solo
  `ifas_addr()`, nombre tomado de `/proc/net/dev` hasta el `:`.
- `wanvisor/source/wan_mob.c` — `mob_shm_wan_ifname_update()` y `mob_firewall_restart()`.
- `wanvisor/source/wan_eth.c` — publica los nombres reales y limpia nombre y gateway de los
  huecos no usados.
- `netmng/source/firewall.c` — toma los nombres de shmem con `STRNCPY`, ya sin `iface_fmt`.
- `console/source/mod_status.c` — WAN por `ip.valid` + nombres de shmem, LAN por `lan.ifa[]`;
  arreglado `pid_ok`, que daba "not running" siendo falso.
- `inadyn` ya no usa `WAN0`: se eliminó `NXSET_WAN_INTERFACE_ROOT`.

Probado en placa (`lan0..lan3`, `ppp0`).

---

## 5. Módem: QMI, contextos y arreglos varios

- **`wanvisor/source/mdm_qmi.c`** — `conf_qmi()` escribe también `AUTH` e `IPTYPE` en
  `/etc/qmi/qmi_mdm<N>.conf`, con dos conversores nuevos (`auth2qmi`, `pdp2qmi`).
  Verificado contra las fuentes de libqmi 1.34.0: `auth` solo admite `PAP|CHAP|BOTH|NONE`
  (de ahí que `WAN_CNF_AUTH_AUTO` → `both`) e `ip-type` solo **4 o 6**, nunca dual, así que
  `V4V6` se pide como 4.
- **`wanvisor/source/scripts/worker_qmi.sh`** — `AUTH` pasa a ser el protocolo y las opciones
  se acumulan en `OPTS`; la llamada queda
  `--wds-start-network="apn=${APN},ip-type=${IPTYPE:-4}${OPTS}"`.
- **APN que no seguía a la SIM**: `mdm_qmi.c` y `mdm_ppp.c` usaban un campo muerto
  (`pmdm->shm->apnActive`); ahora `apn_cnf_ptr (pmdm, pmdm->apn.selected)`.
- **`wanvisor/source/wan_mob.c`** — `apn_context_check()` nuevo: reprograma el contexto si el
  módem se lo ha llevado por delante al cargar su configuración de operador. Se llama a los
  10 s de entrar en `STATE_NOREG` (usando `state_step`, que `goto_state()` pone a 0 en cada
  estado) y en `STATE_NOWAN` antes de `mdm_wan_start()` **solo en modo PPP** (en QMI la APN
  viaja en la llamada `qmicli`; en PPP se marca `ATD*99***<cid>#`, o sea con el contexto tal
  cual esté en el módem). Probado en placa.
- **GPIO** (`zlib/source/gpinn/attr_lines_config.c`, `attr_inv.c`) — fallo generalizado
  `GPIO_GET_LINE_IOCTL failed: 22`: en el uAPI v2 un atributo `GPIO_V2_LINE_ATTR_ID_FLAGS`
  **sustituye** por completo a `config->flags` en sus líneas (el kernel hace `return`, no
  `|=`), así que los atributos por línea tienen que heredar los flags base.
- **`zlib/source/keep/keep.c`** — `keep_init: stack size=65536 failed`: en aarch64
  `PTHREAD_STACK_MIN` es 131072 (en armv5e, 16384). Ahora
  `#define KEEP_THREAD_STACKSIZE ((size_t)PTHREAD_STACK_MIN + 0x8000)`.
- **SNMP** — el error de `/proc/net/snmp` de snmpd se arregló trayendo los commits de
  net-snmp de scarthgap, que luego quedaron absorbidos por la actualización de capas.

---

## 6. Actualización de las capas Yocto (fase A)

Se descartó seguir haciendo cherry-picks y se actualizó la rama estable entera, en dos fases:

- **Fase A, hecha y validada en placa (2026-09-23)**: `poky`, `meta-openembedded` y `meta-arm`
  en una rama nueva **`scarthgap-2026-09`** creada desde la punta de `origin/scarthgap`
  (poky `cbd62bb2a9`, 106 commits por encima de `yocto-5.0.20`). **La rama `tmp` se conserva
  intacta en las tres como vuelta atrás.** Trae FRR 9.1.3, OpenSSL 3.2.4 → 3.5.8, glibc,
  `ca-certificates` de 2021 a 2026 y los commits de net-snmp antes cherry-pickeados.
  Build limpio (1 aviso).
- En `local.conf` se quitó `tools-profile` (lttng no sirve sin `CONFIG_TRACEPOINTS`) y se
  añadió `rm_work` + `RM_WORK_EXCLUDE`. `debug-tweaks` se quitó y **se volvió a poner** a
  propósito.
- `meta-noxium` se puso bajo git el 2026-09-22 (remoto en luna).
- Se liberaron ~240 GB borrando `tmp` de builds viejos, después de que el usuario copiara las
  imágenes a `/home/froca`.

---

## 7. Otros arreglos transversales

- **`include/macros.h`** — `STRNCPY`/`STRNCAT` hacen el cast dentro de la macro:
  `#define STRNCPY(d,o) fun_strncpy((char *)(d),sizeof(d),o)`. Antes, un `(char *)` en el
  primer argumento convertía el `sizeof` en el de un puntero (8 en aarch64, 4 en armv5e) y
  truncaba de forma dependiente de la plataforma.
- **Secretos en la webif** — dos fallos copiados en casi todas las páginas
  (DDNS, APN, WAN, SNMP, IKEv2, DMVPN, RADIUS/TACACS+, servidor remoto):
  1. el argumento de `cry` sin comillas (`$(/usr/bin/cry pwd cipher "$var")`) partía un
     secreto con espacios y lo guardaba **vacío**, sin error visible;
  2. el campo oculto `_old` se pintaba desde `$FORM_x` en vez de desde lo guardado, así que
     un guardado fallido repintaba el secreto nuevo como referencia y el siguiente envío
     parecía "sin cambios". 15 llamadas a `cry` arregladas.
- **`include/syslogn.h`** — `syslogn` con `__attribute__((format(printf,3,4)))`.
- **`console/source/mod_routing.c`** (2026-10-01) — `route_str.ifname` pasa de `[8]` a
  `[SHM_IFA_NAME_SIZE]` (16, `IFNAMSIZ`), igual que en `netmng/source/routing.c`. Hoy solo se
  admiten `lanN`/`brN` (consola y webif), pero un nombre más largo en UCI se habría truncado
  al leerlo y reescrito truncado al guardar. Compilado; sin probar en equipo.
- **`apps/Makefile`** — objetivo `backup` (tar con fecha en `/home/noxium/sbox`, excluyendo
  `output` y `*.o`).

---

## 8. Fuera avahi y rpcbind de la imagen (R.82, 2026-09-30)

Venían de los `DISTRO_FEATURES` que `routex.conf` hereda de poky: con `zeroconf` y `nfs`,
`core-image` → `packagegroup-base-extended` metía `packagegroup-base-zeroconf`
(`avahi-daemon`, `libnss-mdns`) y `packagegroup-base-nfs` (`rpcbind`, `libtirpc`). Ninguna
capa ni app propia los usaba y `/etc/avahi/services/` estaba vacío. Además `libnss-mdns`
ponía `mdns4_minimal [NOTFOUND=return]` en `nsswitch.conf`, así que los nombres `.local`
nunca llegaban al DNS.

Arreglo: añadir `zeroconf nfs` a `DISTRO_FEATURES:remove` en
`meta-noxium/meta-routex/conf/distro/routex.conf` (commits `55850c9` y `52a9a38` de
`meta-noxium`). Solo se reconstruyen unas 40 tareas. Comprobado en la imagen
`rootfs-20260930171640`: ni el manifest ni el rootfs tienen avahi, mDNS, rpcbind o libtirpc,
y queda `hosts: files dns`. Falta comprobarlo en un equipo (ver `pendiente.md`).

## 9. IPv6 en LAN y WAN, y DHCP con dnsmasq (R.49, R.56, R.76, 2026-10-04/05)

Detalle en `memoria/project_ipv6.md`. Resumen: dirección IPv6 de la LAN (`ip6`, también
`pd`); **dnsmasq sustituye a kea** para DNS de la LAN, DHCPv4, RA y DHCPv6 (stateless y
stateful); relay DHCPv4 y DHCPv6; cliente DHCPv4/DHCPv6 con prefijo delegado (dhcpcd) e
IPv6 estática en la WAN SFP. PR #2 a #5 de `froca2/routex-rz-apps`; en meta-noxium `5fefea4`
(dnsmasq, `PACKAGE_ARCH` en packagegroups) y `55b6c64` (dhcpcd). Probado en placa en la LAN
(DHCPv4, DNS, RA, DHCPv6). Arreglos de paso: pools de `lan1..N` que la consola `dhcp` no
guardaba, índice `lanN` de más en consola `dhcp`/`network`, la webif no validaba los pools
de las lanN, `wan_eth.c` nunca aplicaba la IP estática de la SFP, y la consola
`wan > ethernet` seguía con el modelo del Routex antiguo.

## 10. IPsec por interfaz XFRM y fase 0 de pathvisor (R.67-69, R.74, R.82, 2026-10-04/06)

Detalle en `memoria/project_ipsec.md` y `memoria/project_pathvisor.md`.

- **Kernel**: `CONFIG_XFRM_INTERFACE=m` en `meta-noxium/.../routex_defconfig`, imagen
  reconstruida (2026-10-06).
- **GRE en staticd** (PR #7): las rutas de las redes remotas de `tun_greN` pasan de
  `ip route add … proto nox` a `frr.conf` (`gre_frr_routes()`).
- **`netmng/ipsec.c`** (PR #8): revisión hecha a Nacho (documento «Revisión de
  netmng/ipsec.c»), sus arreglos y la librería `pem` de zlib, y el cierre por Claude:
  interfaces `ipsecN` (xfrm, `if_id N`) con su ruta en `frr.conf`, temporal de la PSK con
  0600, parsers, `swanctl -i` en segundo plano, charon con `execl`, log a syslog nivel 1,
  y en la consola PSK sin `"`/`\`, `********` y crosscheck de PSK.
- **Decisión**: `vpnvisor` se descarta y lo sustituye `pathvisor` (hasta 8 monitores).
- **Estado**: compilado con `-Werror`, **sin probar en placa**.

## 11. Página web IPsec y fase 1 de pathvisor (R.67-69, R.74, 2026-10-06)

- **Webif IPsec** (PR #9): página VPN > IPsec nueva; "Monitoring" pasa a "DPD" en consola
  y webif (UCI igual) para dejar "Monitor" a pathvisor.
- **pathvisor fase 1** (rama `pathvisor`, `6cbe77d`, sin fusionar): demonio con sondas
  `icmp`/`tcp` (`keep`), estado en shmem, `netmng monitor up|down|apply`, estáticas con
  `distance` y `monitor` retiradas/repuestas en caliente con `vtysh`, reinicio de túneles
  IPsec con `monitor`, menú de consola. Detalle en `memoria/project_pathvisor.md`.

## 12. pathvisor probado en placa y webif (R.74, R.67-69, 2026-10-07)

- Montaje: placa con WAN SFP, switch de FO y dos VMs Ubuntu 24 de Nacho (strongSwan).
- **Prueba 2**: túnel IPsec PSK LAN↔LAN cortado desde la VM → pathvisor lo detecta y la
  placa lo relanza en <1 s. Primer túnel por XFRM verificado de punta a punta.
- **Prueba 1**: cambio de camino por estáticas con respaldo (`distance 50`), también con
  FRR reiniciado y con pathvisor parado.
- Arreglos salidos de las pruebas: opción `source` (por un túnel XFRM la sonda necesita IP
  de origen) y `restart` sin instancias dobles (busybox `start-stop-daemon` sin `--retry`).
- Webif: Protocols > Path Monitors, Distance/Monitor en Routing, Monitor en IPsec.
- Un túnel IPsec que solo responde (`autostart off`) no se reinicia: solo syslog.
- **Estado**: fusionado (PR #10, `17eac69`) y probado en placa.

## 13. Rutas de los túneles con monitor y distance (R.74, 2026-10-07)

- IPsec y GRE: `distance` en la ruta del túnel y `monitor` que la retira mientras el
  monitor está caído (PR #11, `68d9578`). Una estática de más distancia, u otro túnel,
  hace de respaldo.
- La sonda de un túnel lleva `iface ipsecN` y `source` a la vez (dos `-I` del ping de
  iputils): sale por el túnel aunque su ruta esté retirada. Con solo `source` se vio en
  placa cómo el monitor oscilaba al irse la sonda por el respaldo.
- **Estado**: fusionado y probado en placa (IPsec de punta a punta; GRE la generación y
  retirada de la ruta).

## 14. pathvisor fase 2: RTT y pérdida (R.74, 2026-10-07)

- `keep` mide el RTT (icmp de la salida del ping de iputils, lanzado sin shell con
  `proc_noshell_out()`, nueva en zlib; tcp por el tiempo de conexión) y calcula RTT medio y
  pérdida sobre una ventana de sondas.
- Monitores con `rtt_max`, `loss_max` y `window`; estado nuevo **DEGRADED** que retira las
  rutas sin reiniciar túneles; DOWN manda.
- Consola, web, `pathvisor -s` y syslog con RTT y pérdida.
- **Estado**: fusionado (PR #12) y probado en placa con `netem` (retardo y pérdida).

## 15. pathvisor fase 3: BFD (R.74, 2026-10-07)

- Monitores `method bfd`: netmng crea la sesión en `frr.conf` (bfdd) y abre UDP 3784/4784
  solo desde el otro extremo; pathvisor lee el estado (`show bfd peers json`) y aplica
  las acciones de siempre. Opciones `bfd_interval`, `bfd_multiplier`, `multihop`.
- Arreglos: `chk_is_unsigned()` con `NULL` (caía netmng y la consola de pathvisor desde
  la PR #10); `routing_start()` no reiniciaba FRR al añadir un daemon (bfdd, ospfd, bgpd).
- **Estado**: fusionado (PR #13) y probado en placa con FRR en VM-A. Con esto R.74
  (monitor de túnel/interfaz con acciones por umbral) tiene sus tres fases.

## 16. Nombres de protocolo de ruta en rt_protos.d (mantenimiento, 2026-10-07)

- Con iproute2 6.7 la lista del sistema está en `/usr/lib/iproute2/rt_protos` y
  `/etc/iproute2/rt_protos` la sustituye entera. Las apps instalan solo
  `/etc/iproute2/rt_protos.d/nox.conf`: `nox` (200), `noxb` (201) y los de FRR (186-197),
  con el 196 como `frr-static` para no chocar con `static` (4).
- **Estado**: fusionado (PR #14) y probado en placa: `nox.conf` copiado a mano y el
  `rt_protos` viejo apartado a `/tmp/rt_protos.viejo` (sin reinstalar ni reiniciar).
  `ip route` enseña `proto nox`, `proto noxb` y `proto frr-static`, y se filtra y se
  añade por esos nombres.

## 17. Borrado de reglas NAT/Port Forwarding en la webif (mantenimiento, 2026-10-16)

- `webif/files/www/cgi-bin/firewall-nat.sh` pintaba el campo oculto `ruleN_sec` con
  `$_sec` (vacía) en vez de `$sec`: Delete no quitaba la regla de uci, Flush solo la
  quitaba del navegador y cada Save duplicaba las reglas existentes como `dnat` nuevas.
  Venía de la importación inicial.
- **Estado**: fusionado (PR #17) y probado en placa 2026-10-16.

## 18. busybox sin syslogd, klogd, logger ni logread (CRA, punto l; 2026-10-21)

- Para la rama de rsyslog de Nacho: `logread` (log en RAM desde el arranque o el último
  logrotate) y `syslogread` (flash cifrado + `logread`) serán comandos propios, así que
  busybox no debe instalar `/sbin/logread`.
- meta-noxium `5f9f791`: fragmento `recipes-core/busybox/configs/no-syslog.cfg` (sin
  `SYSLOGD`, `KLOGD`, `LOGGER`, `LOGREAD` ni sus opciones) y `SRC_URI:remove` del
  `syslog.cfg` de poky en `busybox_%.bbappend`. `FEATURE_SYSLOG` se mantiene: `ntpd`,
  `udhcpc`, etc. siguen escribiendo en `/dev/log`, que atiende rsyslog. `busybox-syslog` ya
  no entraba en la imagen (rsyslog lo `RCONFLICTS`) y ahora queda vacío.
- `logger` lo da `util-linux-logger` (los scripts de wanvisor usan `/usr/bin/logger`).
- **Estado**: probado en placa 2026-10-21 (`logger -V` es util-linux 2.39.3; `logread` no
  existe). Push de meta-noxium a cargo del usuario.

## 19. gpinn mínimo y GPIO con un solo flanco (mantenimiento, 2026-11-09)

- Las GPIO con interrupción no acababan de funcionar. gpinn ya no emula lo que el hardware
  no tiene: pide al kernel lo que pide la app y solo traduce eventos (sin actualizar el
  valor del gpinn). Nueva `gpinn_reset_lreq_event`. wanvisor (SIM) y zcrond (botón) con un
  flanco, debounce 0 y polling; zcrond lee el lreq compartido por botón y power_fail una
  sola vez y reparte. El usuario quitó además la consola serie del pulso breve del botón.
- **Estado**: probado en placa 2026-11-09; rama `gpinn-simple` (`90f8f4d`, `a760976`),
  pendiente de PR. Detalle en `memoria/project_gpio.md`.

## 20. GPIO sin debugfs: libgpiod-tools en la imagen dev (CRA, punto j; 2026-11-09)

- Al quitar `DEBUG_FS` y `DEVMEM` del kernel (hilo 3) dejaron de funcionar
  `/sys/kernel/debug/gpio` y `devmem2`. `libgpiod-tools` 2.1.3 entra en
  `packagegroup-nox-debug`, así que solo va en `routex-image-dev`: `gpioinfo` y
  `gpioget -a` por `/dev/gpiochipN`. Las líneas que tiene un driver se leen por ese driver
  (`/sys/class/leds/*/brightness`). El SDK no cambia.
- **Estado**: meta-noxium `68a08fc`, fusionado (PR #3, `45c51e1`) y probado en placa
  el 2026-11-09. Detalle en `memoria/project_cra_kernel.md`.
