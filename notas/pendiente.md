# Pendiente, decisiones y trampas

## 1. Abierto ahora mismo

### Repositorio de las apps en GitHub — HECHO (2026-10-03)

Repo privado `froca2/routex-rz-apps`, clones en la VM y en luna, flujo de ramas y PR. Detalle
en `memoria/project_apps_github.md`. Falta: que el usuario invite a su colaborador.

### Quectel RG255C-GL (M.2) — FUNCIONANDO (2026-10-03)

Detalle técnico en `memoria/project_rg255c.md`. Kernel (`0009` en meta-noxium, `qmi_wwan` +
`option`) e imagen hechos. Con el wanvisor normal (`POWERON_ONLY = 0`) el usuario lo da por
bueno: registra, conecta por QMI y las conmutaciones de SIM son muy rápidas. Visto en el
equipo de pruebas el 2026-10-03: unas 14 h encendido, `wwan0` con IP y ruta por defecto,
P14_2 en alto.

**Estado en wanvisor (aplicado por el usuario, 2026-10-02/03):**
- Encendido por nivel según la placa: campo `mdm_m2` en `sysi_hw_str` (`include/sysi.h`), a 1
  solo en `SYSI_HWID_4S_0C_0` (routex-w5), leído con `sysi_hw_mdm_m2()` → `pmdm->m2`
  (se rellena en `rtx_init()`). Con `m2`, `modem_pwrkey_on/off()` ponen la línea en
  `PINN_ON`/`PINN_OFF` en vez de pulsar. `state_powering_up()` alimenta, llama siempre a
  `modem_pwrkey_on()` y busca el modelo hasta 15 veces cada 5 s.
- `quectel_rg255c_gl()` con `manun = MDM_MANU_QUECTEL` y `modeln = MDM_QUECTEL_RG255C_GL`
  (en `include/wani.h`). Despacho propio ya hecho para roaming (`AT+QNWCFG="data_roaming"`) y
  modo de red (`AT+QNWPREFCFG="mode_pref"`), en `mdm_cmds_device.c`.
- APN de registro: `mbn_check_sec` eliminado; `state_noreg()` llama a
  `apn_reg_context_check()` cada `NOREG_CONTEXT_SEC` (10 s) para todos los módems. La
  comprobación que había en `STATE_NOWAN` solo para PPP se ha movido a `mdm_ppp_start()`
  (`mdm_setne_context_apn()` sobre `cid_ppp` antes de lanzar `pppd`), así cubre también las
  reconexiones.
- `CREG` solo si `has2G` (`mdm_unset_urc()`, `mdm_set_urc()`, `mdm_reg_now()`); `CREG`,
  `CEREG` y `C5GREG` en modo 2 para todos; `+C5GREG:` en `mdm_drv_flush()` (`mdm_com.c`, que
  ahora es LF).

**Roaming:** ya corregido en `main` (`data_roaming = !(enabled)` en
`mdm_setne_roaming_quectel_rg255c_gl()`, 0 = activado según el manual AT 6.16.4). Falta
verificarlo con una SIM en roaming.

**5G SA (PR #1, fusionada 2026-10-04):** AcT 10–13, celda NR5G-SA en `AT+QENG`, `lac`/`cid`
más anchos en la shmem, `redcap_search_timer` a 10 s y SINR de LTE escalado. Detalle en
`memoria/project_rg255c.md`. **Por probar con cobertura 5G SA real** (en el laboratorio la
celda n78 da `srxlev` −24): `AT+QENG="servingcell"` frente a la consola, RAT y generación
mostrados, y si el registro en SA llega antes con el temporizador a 10 s.

**Propuestas sin decidir (2026-10-02)** — retomarlas si se prueba una placa sin M.2 o si se ve
un apagado del módem al reiniciar wanvisor:
1. En placas sin M.2, pulsar solo si el módem está apagado:
   `if (pmdm->m2 || mdm_model_find (pmdm) != 0) modem_pwrkey_on (pmdm);`. Hoy se pulsa siempre,
   también a un LGA ya encendido al reiniciar wanvisor.
2. Pedir `mdm1_pkey`/`mdm2_pkey` en `gpio_init()` con `mob->mdm[i].m2 ? PINN_IVAL1 : PINN_IVAL0`,
   para que un M.2 ya encendido no vea un bajo al arrancar wanvisor (`rtx_init()` va antes).

**Sin revisar en el despacho del RG255C:** IMS (no hay comando), ICCID, `QMBNCFG`, SMS largo
(no hay `AT+QCMGS`), `AT+CGAUTH` (no existe; en QMI la autenticación va en `qmicli`) y `AT+QUIMSLOT`.

### Integración del SAVA-RC2100 — APARCADA (2026-09-28)

**Aparcada** en el hilo "SAVA-RC2100 integración en wanvisor": el módem rechaza
`AT+CGDCONT`/`AT+CGAUTH` hasta tener `+CPIN: READY` (intencionado según UTA), lo que obliga a
cambiar la máquina de estados de wanvisor. Retomar solo si el usuario lo pide. Detalle y
comandos AT en `memoria/project_sava_rc2100.md`. Lo de abajo es lo que quedó hecho y lo que
falta.

Empezado en `wanvisor/source/mdm_models.c`: `utaw_rc2_ppp()` con fabricante
`UTA Wireless` / `MDM_MANU_UTAW`, modelo `SAVA-RC2100` / `MDM_UTAW_RC2_PPP`, 5G y 4G sí,
3G y 2G no; ttys `ttyUSB1` GNSS, `ttyUSB2` AT, `ttyUSB3` PDP; `tty_qmi = NULL`,
`data_mode = WAN_DATA_PPP`, `ifname = ppp0`; cids 1..15, `cid_reg = cid_ppp = 1`.
Detección por USB VID `3910` PID `9074` en `identify_modem_model()`.
En el código queda marcado `KIMO-ToDo: averiguar los tty del segundo modem SAVA-RC2100`
(con `id != 0` devuelve -1).

**Lo que falta**: todas las funciones que despachan por fabricante están escritas solo para
Quectel y Fibocom, así que el SAVA cae en el `default`:

| Función | Fichero:línea | Qué hace hoy con UTAW |
|---|---|---|
| `mdm_setne_gen` (RAT) | `wanvisor/source/mdm_cmds_device.c:272` | aviso + `-1` |
| `mdm_setne_ims_disable` | `wanvisor/source/mdm_cmds_device.c:142` | aviso + `-1` |
| `mdm_setne_roaming` | `wanvisor/source/mdm_cmds_device.c:208` | aviso + `0` |
| `mdm_get_net_cell_info` | `wanvisor/source/mdm_cmds_net.c:594` | aviso + `-1` |
| `mdm_get_sim_iccid` | `wanvisor/source/mdm_cmds_sim.c:111` | rama `_other` genérica |
| `mdm_setne_sim_detection_mode` | `wanvisor/source/mdm_cmds_sim.c:142` | `-1` (solo Quectel) |
| `mdm_setne_dual_sim_switch` | `wanvisor/source/mdm_cmds_sim.c:172` | `-1` (solo Fibocom) |
| `mdm_send_sms_segment` | `wanvisor/source/mdm_cmds_sms.c:201` | `-1` (solo Quectel) |
| `mdm_setne_context` | `wanvisor/source/mdm_cmds_context.c:189` | genérica: `AT+CGDCONT` + `AT+CGAUTH` |

Hay manuales en `/nox/yocto-routex-rz6`:
`SAVA-RC2 Series_AT Commands Manual_(UTD-04022501) (1).pdf` y
`SAVA-RC2 Series_Linux USB_User Guide_(UTD-04022502)_R02.pdf`.

### Registro de una SIM concreta con el FG132-GL

Una SIM de la VPN TGEL del cliente (Vodafone GDSP, IMSI `901280027191726`, APN
`iot.tgel.es`) **no consigue registrarse**: acampa en celdas de 214-01 con `+CEREG: 3,2`
indefinidamente y **sin ninguna causa de rechazo** (nadie la rechaza; el módulo descarta la
red). La misma SIM registra bien en otros equipos del laboratorio con módulos distintos, y
otras SIM del mismo cliente registran bien en este equipo.

Descartado: el APN de attach (con el cid 1 correcto sigue igual), el roaming
(`Roaming preference` sale `(null)`, o sea 0x00, un campo heredado de CDMA sin uso en 3GPP;
`Registration restriction: unrestricted`), las PLMN prohibidas (el propio código borra
EF_FPLMN cada 180 s) y el modo voz/datos (`AT+CEMODE=0` se acepta y no cambia nada — aunque
quedó sin confirmar con `qmicli --nas-get-system-selection-preference` si
`Usage preference` pasa realmente de `voice-centric` a `data-centric`, que puede necesitar
`AT+CFUN=1,1`).

**Estado: a la espera del fabricante.** El 2026-09-25 se pidió asistencia técnica a Fibocom
preguntando (a) cómo desactivar la carga automática de perfiles de operador (el equivalente
de `AT+QMBNCFG="AutoSel",0` de Quectel), (b) cómo desactivar IMS/VoIP, y (c) cómo
activar/desactivar roaming.

Sin ejecutar todavía, por si se retoma: `qmicli --nas-network-scan` (da
`forbidden/home/roaming` por PLMN), `--nas-get-serving-system`, `at+cops=1,2,"21401"`,
`at+ceer`.

### Direccionamiento IPv6 (R.49, R.54-56)

Implementados el reenvío y las rutas estáticas, pero **no el direccionamiento**: sin una IPv6
global en el enlace, las estáticas IPv6 se quedan `inactive`.

**Decidido (2026-10-04): el escenario es una red privada** (APN privada o túneles hacia la
red del cliente), no Internet pública. El prefijo de la LAN **lo configura el usuario** (ULA
RFC 4193 o un prefijo del cliente; se puede proponer una ULA generada) y no depende del
operador. DHCPv6-PD, RFC 7278 (extender a la LAN el `/64` del contexto PDP) y NPTv6 quedan
como opcionales, solo para una salida a Internet pública.

Orden de trabajo:
1. Dirección/prefijo IPv6 en la LAN: `nnet_ifa_add_address()` es solo IPv4 (pasa por
   `nnet_ipmask_to_hostcidr`); falta además UCI, consola y webif (`network.@ipv6[0].enable`
   ya existe). **Hecho en la rama `ipv6-lan` (2026-10-04), compila, sin probar en placa ni
   fusionar**: opción UCI `ip6` (dirección con prefijo) en las secciones `switch`/`lan`,
   `nnet_ifa_add_address6()`, consola (`ipv6 <on|off>`, `<iface> ipv6 <ip6/len|none>`) y
   webif (Network > LAN, tipo `cidr6` en `revalidate`). netmng ahora toma `ipv6.enable`
   como activo salvo `off`, igual que `cnf_network_ipv6_enabled()`.
   Ojo, sin tocar: con `ipv6.enable=off` el cortafuegos carga el `ip6tables.up.run` por
   defecto (todo ACCEPT), mientras que el reenvío IPv6 sigue activo siempre.
2. RA, DHCPv6 y DNS de la LAN con **dnsmasq** (sustituye a kea; ver Decisiones). **Hecho en
   la rama `ipv6-dnsmasq` (sobre `ipv6-lan`, 2026-10-05), compila, sintaxis de la
   configuración comprobada con `dnsmasq --test` 2.90 en luna. Probado en placa
   (2026-10-05, modo noswitch, `lan3` con `fd00:13::1/64`, PC Windows): DHCPv4, DNS de la
   LAN, RA (SLAAC, ruta por defecto y DNS por RDNSS), `ping -6` y `nslookup` por IPv6, y
   DHCPv6 stateless y stateful, todo correcto. Fusionadas en `main` (PR #2 `ipv6-lan` y
   #3 `ipv6-dnsmasq`)**. Ojo: con `network.@ipv6[0].enable=off` (así viene en
   las configuraciones de fábrica 6.2.1) la IPv6 de la LAN no se aplica; la consola
   `network` ahora lo avisa. Correcciones ya en la rama: pools
   de `lan1..N` que la consola `dhcp` no guardaba (bug de origen, bucle con `brs`), índice
   `lanN` de más en consola `dhcp`/`network`, solo las LAN del hardware (`sysi_hw_lans`) y
   reinicio del cortafuegos al guardar el DHCP (el 67/udp sale solo en LAN con pool).
   Ojo al probar: un PC ya conectado no pide IP hasta que reconecta o renueva.
   `netmng/dnsmasq.c` (antes `dhcp4.c`) genera un solo `/tmp/dnsmasq.conf` (enlace desde
   `/etc/dnsmasq.conf`), lo valida con `dnsmasq --test` y arranca `/etc/init.d/dnsmasq`;
   `netmng dhcp4|dhcp6|dnsmasq` lo regeneran entero. DNS: el router reenvía a resolv.conf
   y se reparte a sí mismo (cambio frente a kea, que repartía los DNS de la WAN leídos al
   arrancar); solo escucha en br0/lanN. IPv6: `enable-ra` y `dhcp-range=...,constructor:<if>`
   (toma el prefijo de la interfaz: vale para ULA y para un prefijo delegado que cambie);
   DHCPv6 apagado → `ra-only`, stateless → `ra-stateless`, stateful → pool + `slaac`;
   DNS por DHCPv6/RDNSS: los configurados o `[::]` (el router). Cortafuegos: 53 udp/tcp en la
   LAN. `parsedhcp4` lee `/tmp/dnsmasq.leases` (IPv4 e IPv6). Paquete UCI `dhcp6` (sección
   `dhcp6`: enable, mode, leasetime, pool_start, pool_end, dns_primary, dns_secondary),
   consola `dhcp6`, webif Network > DHCPv6. **Las ramas `ipv6-ra` (RA de zebra) e
   `ipv6-dhcp` (kea-dhcp6) quedan sustituidas**: no fusionarlas.
3. Encaminamiento: estáticas IPv6 (hechas) u OSPFv3/BGP con FRR; OSPFv3 usa siguientes saltos
   link-local, así que los túneles no necesitan dirección global.
4. WAN, según cómo sea la red privada (**sin saber todavía**): si es APN privada con IPv6,
   `worker_qmi.sh` solo lee los datos IPv4 de `--wds-get-current-settings` e `ipv4v6` se pide
   como IPv4 (`mdm_qmi.c:pdp2qmi`; el doble stack necesita dos sesiones WDS); si son túneles
   sobre IPv4, comprobar que `vpnvisor` admite IPv6 dentro.
5. Relay DHCPv6 (R.56). **Hecho en la rama `dhcp6-relay` (2026-10-05), compila, sintaxis
   comprobada con `dnsmasq --test`, sin probar en placa**: `mode relay` y `relay_server`
   (unicast IPv6) en el paquete `dhcp6`; por cada LAN con IPv6, `dhcp-relay=<IPv6 del
   router en esa LAN>,<servidor>` más el `dhcp-range` de stateful solo para los RA (flags
   M/O y SLAAC): en dnsmasq 2.90 el relay tiene preferencia sobre el rango en las peticiones
   (`dhcp6.c`) y los flags del RA salen del rango (`radv.c`). Las respuestas del servidor
   entran por conntrack (ESTABLISHED). Consola `dhcp6` (`mode relay`, `relay <ip6>`) y webif.
   **Relay DHCPv4** en la misma rama: `mode` (server|relay) y `relay_server` en la sección
   `dhcp` de `dhcp4`; `dhcp-relay=<IPv4 del router en cada LAN activa>,<servidor>`, sin
   pools ni reservas; 67/udp abierto en todas las LAN activas (`cnf_dhcp4_relay_enabled`).
   Consola `dhcp` (`mode`, `relay <ip>`) y webif Network > DHCP. De paso, la webif no
   validaba los pools de las lanN (`indx` sin inicializar). Web y consola de los dos relay
   **comprobadas en placa por el usuario** (2026-10-05); el reenvío real se probará al
   validar la WAN por SFP, con los servidores DHCP de los routers de la oficina.
   Sin hacer: relay por multicast (`ff05::1:3` con interfaz de salida) y varios servidores.
   Relay fusionado (PR #4).
6. Cliente DHCPv4/DHCPv6 en la WAN Ethernet (R.56). **Hecho en la rama `wan-dhcp-client`
   (2026-10-05), compila, sin probar en placa**; `dhcpcd` ya en la imagen (meta-noxium
   `55b6c64`, aplicado y subido por el usuario). wanvisor (`wan_eth.c`) lanza dhcpcd 10.0.6
   según `wan.@ethernet[0]`: `proto static|dhcp`, `dhcp6 on` (IA_NA), `pd on` + `pd_len`
   (IA_PD). Configuración en `/tmp/dhcpcd-sfp0.conf`; script propio
   `/usr/bin/wan_dhcpc_hook.sh` en lugar de dhcpcd-run-hooks (solo DNS →
   `/etc/ppp/resolv.conf`, modo auto). LAN con IPv6 `pd` → un /64 cada una (sla_id
   consecutivo), que pone dhcpcd; dnsmasq lo anuncia con `constructor:`. Cortafuegos:
   68 y 546 en la WAN antes de las ACL. **Arreglado de paso: `wan_eth.c` nunca marcaba
   `configured`, así que la IP estática de la SFP no se aplicaba nunca** (afecta a la
   validación de la WAN por SFP). Consola `wan > ethernet` pasada del modelo antiguo
   (`interface`/`nexthop`) al real (`ip`, `dhcp6`, `pd`). IPv6 estática en la SFP en la misma rama (`ip6`,
   `gateway6`; consola `ip6 <ip6/len> [<gw6>]`; webif). **Decidido por el usuario
   (2026-10-05)**: no hace falta cliente DHCP en la WAN móvil; se deja como está que, con ACL
   de WAN activa, los RA de la WAN (ICMPv6) van detrás del salto a `ACL_WAN`.

**Prefijo del operador (DHCPv6-PD): el usuario no quiere descartarlo** (2026-10-05; ya lo
han probado en otros equipos). Acceso a la LAN con el prefijo delegado. Lo que ya sirve: el
`constructor:` de dnsmasq sigue al prefijo de la interfaz, y el cortafuegos IPv6 ya acepta
destino `IPv6/máscara` (`local-ipv6-dst` en `firewall-ipv6.sh` → `--dst ::10/::ffff:ffff:ffff:ffff`
en FORWARD desde la WAN), que es la solución que usaron en los otros equipos (filtrar solo la
parte baja). Ojo: los equipos tienen que tener la parte baja estable (EUI-64, token fijo o
DHCPv6 stateful con reserva; con privacy o stable-privacy RFC 7217 cambia con el prefijo), y
con un PD mayor que /64 y varias LAN la máscara debe incluir los bits de subred. Cliente
con PD en la WAN Ethernet: punto 6. Falta en WAN móvil: comprobar si el módem deja pasar DHCPv6 por `wwan` en raw-ip, y la parte QMI
(leer IPv6 de `--wds-get-current-settings`, dos sesiones WDS para `ipv4v6`). Alternativa sin
PD: RFC 7278 (anunciar el `/64` del contexto PDP; una sola subred).

Ya preparado para IPv6: cortafuegos `ip6tables` (ICMPv6 en INPUT, FORWARD en DROP con reglas
WAN->LAN de `firewall-ipv6.sh`, ACL de las dos familias), SNMP (`udp6`), dropbear, ntpd.

### Fase B de la actualización de capas

`meta-renesas` sigue en la rama `tmp`, 128 commits por detrás de `origin/scarthgap/rz`, que
sube el kernel de 6.12.43-cip7 a 6.12.59-cip14. Se dejó aparte **a propósito**: es donde una
regresión cuesta más de localizar, y exige revalidar hardware (GPIO, pinctrl, switch DSA,
módem USB, SFP).

### Requisitos sin empezar

De la lista del cliente (ver `memoria/project_functional_requirements.md`): R.50 (L2TPv3),
R.60 (VRF), R.63-65 (QoS: clases, colas WFQ, multi-bearer), R.72 (root of trust hardware),
R.74 (monitor de túnel/interfaz, encaja con `bfdd`), R.75 (802.1X), R.78 (gestión
out-of-band).

### Avahi y rpcbind: falta comprobarlo en un equipo

Quitados de la imagen el 2026-09-30 (ver `trabajo-hecho.md` §8). Falta confirmar en un equipo
con la imagen nueva que `netstat -tuln` ya no muestra el 5353/udp ni el 111.

### Cosas pequeñas apuntadas

- `AT+CEMODE` no se usa en ninguna parte del árbol.
- `wanvisor/source/wan_eth.c:307` — `simActive = 1` escrito a mano.
- `ztest.c:137` — mezcla convenciones de numeración de SIM.
- Los nombres de puerto del modo switch no están en shmem.
- Selectores `br0|lan0..` fijos en la webif.
- Parche de endurecimiento del `ntpd` de busybox: pendiente.
- Decisión pendiente sobre el respaldo por NITZ para la hora.
- QA de `packagegroup-nox-apps` con cligen: **causa encontrada (2026-10-05)**,
  `PACKAGE_ARCH = "${MACHINE_ARCH}"` iba después de `inherit packagegroup`, así que la
  clase lo trataba como allarch y fallaba con los paquetes renombrados (`cligen` →
  `libcligen7.8`). Movido antes del inherit en `packagegroup-nox-apps.bb` y
  `-bringup.bb`; aplicado en luna junto con el cambio kea→dnsmasq (`recipes-support/dnsmasq`),
  commit `5fefea4` en meta-noxium (2026-10-05). Queda `TMPDIR` en los buildpaths de clixon.

---

## 2. Decisiones tomadas y por qué

- **dnsmasq en vez de kea (2026-10-04)** para DHCPv4, DHCPv6, relay y DNS de la LAN (R.56).
  kea con boost y log4cplus ocupa ~21 MB en el rootfs y no tiene ni relay ni DNS; dnsmasq
  (2.90, meta-networking, con parches de CVE de 2026) cubre todo en unos cientos de KB, y
  como proxy DNS da a la LAN un DNS IPv6 (el router) aunque la WAN solo dé DNS IPv4. ISC
  dhcp descartado (EOL 2022), odhcpd descartado (depende de ubus/UCI de OpenWrt). Cliente
  DHCPv6, si hace falta: `dhcpcd` (poky). Los RA también los hace dnsmasq (no zebra) desde
  el 2026-10-05, por el prefijo delegado. **Pendiente**: aplicar el diff de Yocto (kea
  fuera, dnsmasq dentro con `PACKAGECONFIG = "dhcp dhcp6 inotify loop no-id"` e
  `INITSCRIPT_PARAMS = "disable"`; parche en luna `/tmp/dnsmasq-yocto.patch`) **a la vez**
  que la rama `ipv6-dnsmasq`, o la imagen se queda sin DHCPv4. La UCI no cambia.

- **FRR en vez de Quagga**, estáticas en `staticd`, y "modo experto" en base64 antes que la
  parte modelada: ver `trabajo-hecho.md` §1. El motivo del base64 es que cabe en una opción
  UCI y es idéntico por consola (`cry_b64_encode`) y por web (`base64 -w 0`).
- **`frr.conf` es generado**: se acepta a cambio de que la configuración viva en UCI como todo
  lo demás. Consecuencia que hay que recordar: `vtysh write memory` no sirve de nada.
- **Actualizar toda la rama estable en vez de seguir con cherry-picks**: los cherry-picks solo
  tapaban lo que se veía (net-snmp, FRR) y dejaban abierta la deuda de seguridad de más de un
  año; el requisito R.82 pide seguridad al día. El kernel se separa en una fase B.
- **`debug-tweaks` se mantiene**: se quitó, se explicó qué implica (root sin contraseña,
  login de root permitido) y el usuario prefirió conservarlo porque la cuenta de root se
  normaliza en el primer arranque.
- **`keyid` del NTP configurable**, no fijo a 1.
- **Autenticación NTP con claves simétricas MD5/SHA1** tal cual la da busybox: el requisito
  (R.57) es escueto y si el cliente espera algo más moderno (AES-CMAC de la RFC 8573, o NTS
  de la RFC 8915, que necesitaría chrony) se cambiará entonces.
- **`accept_ra=2` solo en la WAN**: en la LAN se dejan ignorados los RA a propósito, para que
  un RA ajeno no instale una ruta por defecto en el router.
- **`V4V6` se pide como `ip-type=4` en QMI**: una sesión WDS lleva una sola familia y el doble
  stack necesitaría dos sesiones; además el `worker_qmi.sh` solo sabe parsear los settings
  IPv4.
- **APN de registro comprobado cada 10 s en `STATE_NOREG` para todos los módems, y el de PPP
  en cada `mdm_ppp_start()`** (2026-10-03, sustituye a `mbn_check_sec` por modelo y a la
  comprobación en `STATE_NOWAN`). En QMI da igual porque la APN va en la llamada `qmicli`.
- **El contexto de PPP se escribe siempre como `IPV4V6`** (`WAN_CNF_PDP_TYPE_V4V6` en
  `mdm_ppp_start()`), aunque el APN esté configurado solo IPv4: a propósito, para que `pppd`
  negocie la familia. No "corregirlo" a `papn->pdp`.
- **El firewall no se reprograma en `make_bridge_up`**: su función es protegernos de la WAN y
  hacer los NAT, así que mientras la WAN no esté arriba no merece la pena reprogramar reglas
  de acceso desde la LAN. Queda una incoherencia conocida y asumida.
- **3G no se tiene en cuenta en wanvisor** (2026-10-01): está apagado en nuestros mercados.
  Las decisiones por tecnología miran `has2G`, `has4G` y `has5G`, nunca `has3G`.
- **En routex-w5 todos los módems son M.2 y se encienden por nivel** (`FULL_CARD_POWER_OFF#`):
  SAVA-RC2100, RG255C-GL y FG132-GL. El manual del FG132 lo documenta como pulso, pero el
  usuario lo ha probado por nivel y funciona. Por eso el modo nivel va por placa
  (`mdm_m2` en `sysi_hw_str`), no por modelo.
- **`mdm2_pwr` se pide a 0 en `gpio_init()` a propósito** (y `mdm1_pwr` a 1): para que los dos
  módems no arranquen a la vez, porque la fuente sufre con los picos simultáneos. No igualarlos.
- **RG255C con el `qmi_wwan` de serie, no con el `qmi_wwan_q` de Quectel**: el de Quectel
  fuerza QMAP en ese PID y no encaja con `worker_qmi.sh` (ver `memoria/project_rg255c.md`).

---

## 3. Trampas encontradas — no repetir

- **Comprobar el formato del módulo antes de leer su Hardware Design** (2026-10-01): con el
  RG255C se leyó el del LGA (PWRKEY por pulso) cuando el equipo lleva el M.2
  (`FULL_CARD_POWER_OFF#` por nivel), y se diagnosticó mal un apagado a los 69 s.
- **El wanvisor de prueba en `pause()` ignora `SIGTERM`**: `/etc/init.d/wanvisor restart` deja
  el viejo vivo y el nuevo sale con `EBUSY` en los GPIO. Usar `kill -9` y luego `start`.
- **No escribir en `/dev/ttyUSBx` desde un script sin comprobar `[ -c … ]`**: si el nodo no
  existe se crea un fichero normal que impide que aparezca el dispositivo.

- **Las fuentes de las apps en luna (`/nox/sbox/apps`) están viejas.** La fuente válida es el
  repo de GitHub `froca2/routex-rz-apps` (clones en la VM y en `~/sbox-apps` de luna). Hacer
  `git pull` y **releer** antes de citar o parchear un fichero, incluso si ya se leyó antes en
  la misma sesión. Se dio una sugerencia sobre `ifas.c` basada en una versión recordada que
  ya no existía.
- **No poner `*.d` en el `.gitignore` de las apps** (2026-10-03): casa con los directorios
  de fuentes `init.d`, `etc-pam.d`… y los deja fuera del repo sin avisar. Tras tocar el
  `.gitignore`, mirar `git status --ignored`.
- **La IP de la VPN del PC que aloja la VM (FOX-PC-05, VM `sbox-rz`) cambia entre sesiones.** Ante
  "No route to host", preguntarla y volver a aceptar la clave de host para la IP nueva.
- **En luna todo se hace como `noxium`, nunca como `froca` directamente**: el árbol Yocto es
  de `noxium`. El usuario entra con `sdk 7` (`/nox/scripts/sdk.sh`): hace `sudo -u noxium`,
  saca de `/nox/scripts/gitusers` la identidad de git (`froca` →
  `froca <francisco.caceres@noxium.es>`) para el alias `git` del `.bashrc` de `noxium`, y abre
  una shell con `oe-init-build-env build` cargado. Claude no puede usar `sdk 7` (es
  interactivo), así que hace lo mismo en una línea:
  `sudo -u noxium bash -c 'cd /nox/yocto-routex-rz6 && . poky/oe-init-build-env build >/dev/null && bitbake …'`
  y `sudo -u noxium git -C /nox/yocto-routex-rz6/meta-noxium -c user.name=froca -c user.email=francisco.caceres@noxium.es commit …`.
  El 2026-09-30 se hicieron los commits como el usuario `froca` y dejaron `index`, refs y
  objetos de `.git` con grupo `froca` (hubo que arreglarlo con `chgrp noxium`): no repetir.
  El push a `luna.local/git` pide credenciales HTTP: lo hace el usuario, desde `sdk 7`.
- **Hay ficheros con finales CRLF** en el árbol de apps (lo era `zcrond/Makefile`). Un
  `sed 's/…$/…/'` **no casa y no da error**: el fichero sale igual y se llega a subir sin
  cambios. Comprobar con `od -c` y editar en binario conservando el CRLF.
- **`STRNCPY` con un cast en el primer argumento** rompe el `sizeof` (ver §7 de
  `trabajo-hecho.md`). Por eso el cast se metió dentro de la macro.
- **`pshmem` es `volatile`**: hay que castear a `(void *)` antes de pasar sus direcciones a
  funciones de libc (`inet_ntop`, `memcpy`…).
- **`proc_noshell` / `proc_noshell_args` son síncronos** (fork + waitpid), no asíncronos.
- **La carrera de `zserv.api` en FRR 9.1**: el hilo del dataplane subía privilegios durante el
  bind y el socket quedaba de root en vez de de `frr`. Arreglado en 9.1.3 dividiendo
  `zserv_open()` (temprano, monohilo) de `zserv_start()`. Llegó con la fase A; no escribir un
  parche propio.
- **`apply_mask()` de FRR normaliza los bits de host**, así que FRR no rechaza un prefijo con
  bits de host puestos (yo afirmé lo contrario y era falso).
- **`AT+CGDCONT` programado en la ventana de `CFUN=0` se pierde** cuando el módem cambia de
  configuración de operador al detectar una SIM nueva. La tabla de contextos es del módulo
  (MBN seleccionado por el IMSI), **no de la SIM**. Solo muerde en el primer arranque tras
  conmutar de SIM.
- **Las URC del módem se las traga `parser_cr3`**. Mitigado desactivándolas alrededor de los
  comandos vulnerables; queda riesgo residual en el `AT+CSQ` periódico.
- **Antes de actualizar capas**, comprobar los `.bbappend` atados a una versión concreta
  contra la receta de la punta nueva: es la causa típica de "No recipes available for".
- Al compilar apps en la VM hay que exportar `PHOME` y `SDK_SUBNAME`: sin ellos el Makefile
  busca `/apps/zlib/output/zlib-.a` y falla con "No rule to make target".
