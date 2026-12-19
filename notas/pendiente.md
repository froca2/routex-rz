# Pendiente, decisiones y trampas

## 1. Abierto ahora mismo

Lo hecho está en `trabajo-hecho.md` y, por tema, en `memoria/` (ver `memoria/INDICE.md`).

### CRA, clase I (seguridad; los R.xx funcionales en pausa) — ver `memoria/project_cra.md`

- **Análisis general abierto (2026-10-19)**: tabla del Anexo I parte I con el inventario
  técnico de la imagen. Lo más gordo: sin arranque seguro (R.72), `debug-tweaks` (root sin
  contraseña), `upgradefw` con clave simétrica común y sin A/B, herramientas de depuración
  en la imagen, `cve-check` sin pasar y kernel sin fase B.
- **Ocho hilos propuestos** en la nota. El primero: credenciales por defecto y accesos de
  depuración.
- **Hilo 1, credenciales y depuración** (`memoria/project_cra_credenciales.md`): **cerrado
  (2026-10-27)**. Yocto aplicado y probado (`30a4f2c`, `9c2b808`; `6548876`, `47f0f4a` y `701d1c4`,
  con push). Apps completas en `usuarios-uci` (cuentas en UCI, `repair`, `provision`,
  `pam_noxrepair`; `c12368b`..`8cd7b8c`), **todo probado en placa** (2026-10-27), con
  `provision done` comprobando UNESA y MAC y el arranque arreglado (`usrn_init` tras
  `parameters init`), **fusionado (PR #27)**. Cuenta `dev` de SFTP en `routex-image-dev`
  (`701d1c4`). Quedan detalles menores ("Detalles pendientes" de la nota). Mientras no esté
  la B4J se aprovisiona a mano; `reopen` no borra el `admin_hash`.
- **Hilo 2, SBOM y CVE** (`memoria/project_cra_sbom.md`): **empezado (2026-10-27)**.
  `cve-check` pasado una vez sin tocar la configuración: 2839 CVE sin parchear en 17 recetas
  (2742 del kernel sin filtrar); fuera del kernel, curl, openssl, strongswan,
  u-boot y glibc. SPDX 2.2 ya en cada imagen, pero las apps no tienen SBOM. Plan: `cve-check`
  en cada build, kernel con `vulns.git`, poky al día (139 commits), triaje, SBOM de las apps
  y procedimiento (R.182, R.188). Paso 1 hecho (meta-noxium `c3c7fe9`). Paso 2 medido
  (2026-10-28): el kernel tiene **1917 CVE reales** sin parchear (412 con CVSS ≥ 7), no
  falsos positivos; con CIP `v6.12.112-cip33` quedarían unos 415, así que la fase B es lo
  urgente. Paso 3 hecho (2026-10-28): poky, meta-oe y meta-arm en `scarthgap-2026-10`
  (`scarthgap-2026-09` y `tmp` de vuelta atrás) y pseudo propio fuera de meta-noxium;
  fuera del kernel, de 76 a 40 CVE sin parchear (openssl, libxml2 y rsyslog a 0; curl 9).
  Imagen probada en placa (lo principal); meta-noxium `f92274c` (SPDX del kernel) y
  `4110de9`/`260c267` (pseudo). Paso 4 (2026-10-28): triaje hecho, **fuera del kernel 0 sin
  parchear** (también u-boot y TF-A): 26 parcheados y el resto con `CVE_STATUS` en
  `meta-upgrades-scarthgap/recipes-cve/`, más el parche de busybox CVE-2022-48174 de vuelta.
  meta-noxium `9bca309`. En placa (2026-10-29) DHCP, `busybox ash` e IPsec (PSK, RSA,
  DPD y, el 2026-12-01, CA completa: `memoria/project_ipsec.md`) bien; **falta**
  u-boot, que se probará con el arranque desde eMMC (en desarrollo se
  usa el u-boot de Aries de la SPI). Paso 5 (2026-10-29): `make sbom` genera el SPDX de las
  apps y fuera `apps/gpio` (PR #28, fusionado). Paso 6 (2026-10-29): procedimiento de CVE
  por release decidido (`memoria/project_cra_cve_procedimiento.md`): archivo en
  `/nox/releases/routex-w5/<versión>/`, revisión mensual con el KEV de CISA, 14 días CVSS ≥ 9
  y 30 días ≥ 7, notifica froca (falta suplente y confirmar el CSIRT español). Fusionados
  `scripts/cve-report.py` (meta-noxium PR #1) y `fotas` en el repo de apps (PR #29). Sin probar: la revisión de una release antigua con `git worktree`. **4 CVE del
  kernel compilados están en el KEV** (el peor, CVE-2025-39682, 9.8, kTLS), todos arreglados
  antes de 6.12.112: la fase B del kernel (hilo 3) va antes de la primera release. El art. 14
  ya se aplica (desde el 11-09-2026), también al i.MX287 en campo.
- **Hilo 3, kernel (fase B)** (`memoria/project_cra_kernel.md`): **probado en placa
  (2026-11-04) y fusionado** (rama `kernel-cip33` de meta-noxium, `e35f168`, PR #2): CIP puro
  `v6.12.112-cip33` de kernel.org (no la rama de Renesas), `routex-reduce.cfg` y
  `routex-hardening.cfg`, parches SDHI de Renesas; `meta-renesas` sigue en `tmp`. CVE del
  kernel de 1917 a 329 (39 CVSS ≥ 7). Medido con `main` (2026-11-09): kernel 332 (33 ≥ 7) y 11 CVE nuevos de sqlite3, que salen quitando el plugin `sqlite` de strongSwan (rama `strongswan-sin-sqlite`, `c16c7f7`; túnel PSK probado en placa; fusionada, PR #4). Queda: sysctl de endurecimiento (`kptr_restrict` a 0),
  `PANIC_ON_OOPS` cuando se vea la estabilidad, corregir la letra k (PAC/BTI NOP, KASLR sin
  semilla) y SPI NOR al hilo 5. Rendimiento bajo en LAN = PC sin control de flujo.
- **i.MX287 en campo con CVE del KEV** (2026-10-29, `memoria/project_cra_kev_imx287.md`):
  CVE-2026-31431, -46300 y -53266 del kernel 5.15, compilados y sin parchear (más
  CVE-2024-36971, CVE-2025-38352 y CVE-2025-39964 si la 6.2.1 lleva el 5.15.157 de poky
  4.0.19). Falta: `uname -r` de un equipo con 6.2.1, decisión de froca sobre el art. 14,
  kernel ≥ 5.15.210 en una release PATCH y, mientras, bloquear `af_alg`/`algif_*`/`ebt_snat`.
- **Hilo 4, actualización firmada y A/B** (`memoria/project_cra_actualizacion.md`; c, f;
  R.85, R.159): **2026-11-13: arranque A/B en u-boot y RAUC (rama `uboot-propio`, `019164b`) probados en
  placa**: instalación firmada, rechazos (otra CA, sin firma, alterado) y vuelta atrás. Sin PR
  mientras la receta compile el BL31 que falla. **Apps dentro de la imagen** (rama
  `routex-apps`, `d6f198e`): bitbake las compila desde `routex-rz-apps`, `/usr/local/parameters`
  en `/data`, una sola versión (`DISTRO_VERSION`, en `/etc/routex-version`; el `registry` no lo
  toca una actualización: apps PR #35, fusionada; `SRCREV` `7a29a46`, meta-noxium `38b20cb`); `externalsrc` en
  `local.conf`. **Probado en placa el 2026-11-17** (build 20261113140925: SD, `rauc install` a
  la eMMC y la configuración se conserva entre ranuras). **Migración de la configuración** decidida el 2026-11-18 (§14): apps tolerantes, migraciones al
  cargar en `parameters`, `.nox` de versiones anteriores y copias de `startup.xml` para volver atrás; probado en placa el 2026-11-18 y fusionado en apps (PR #37, `d4a95b5`); SRCREV en `routex-apps` de meta-noxium (PR #10). Apps PR #38: `parameters oem/factory/manufacturer` cargan también la running; SRCREV en `routex-apps` de meta-noxium (rama `srcrev-oem-factory`, fusionada). Scripts de corrección firmados, para la fase 3. **Resto de lo persistente a `/data`** (PR #5 fusionada en la rama `routex-apps`, `161a48c`, §11): claves de dropbear, certificado de lighttpd, DUID de dhcpcd, urandom, `/etc/timestamp` y `/usr/local/nox` montados desde `/data` por `routex-data`; lo que sale de la configuración se queda en la ranura. **Probado en placa el 2026-11-17** (claves de host y certificado iguales tras A → B; falta el DUID con la WAN en DHCP). **Instalar en la eMMC desde la SD** (rama `rauc-external`, `993831a`, §12): u-boot arranca la SD con `rauc.external` sin tocar los contadores, y `routex-data` usa el estado de RAUC de la eMMC; FIP a mano con el BL31 de GCC 9; **probado en placa el 2026-11-17**. **Criterio de "sano"** (decisión 9, §13): `zinit` marca la ranura tras 10 min seguidos sin daemons caídos (ramas `mark-good-sano` de apps y meta-noxium; marcado y vuelta atrás probados en placa el 2026-11-17/18, §13; apps fusionadas con la PR #36, `9cd97f0`; meta-noxium PR #9 fusionada en `routex-apps`, `69a3529`). **2026-11-17: la PR #6 (`rauc-external`) se fusionó por error en `main` (`1405f26`)** en vez de en `routex-apps`, y metió en `main` toda la cadena `uboot-propio` → `routex-apps` → `data-persistente` → `rauc-external` (con el BL31 de GCC 13 que falla). Se deshace con la rama **`revertir-pr6`** (`e1f41c5`, `git revert -m 1 1405f26`; deja `main` idéntica a `40aa69b`), fusionada en `main` con la PR #7 (`5663451`); y `rauc-external` fusionada en `routex-apps` con la PR #8 (`e041872`). **Ojo al fusionar `routex-apps` en `main` más adelante**: git da esos commits por fusionados, así que antes hay que revertir el revert (`git revert e1f41c5`), si no, faltarán. **Lista blanca del entorno de u-boot** (§15, 2026-11-18): rama `uboot-env-lista-blanca` de meta-noxium (`3eeefcf`, base `routex-apps`, PR por abrir); del entorno guardado solo se leen `BOOT_ORDER`, `BOOT_A_LEFT` y `BOOT_B_LEFT`; FIP `fip-bl31gcc9-lista-blanca.srec` en `Downloads\w5-apps`; **probado en placa el 2026-11-19** (todo correcto) y fusionado en `routex-apps` (PR #12, `0a6785f`). Watchdog externo TPS3851 (refresca
  `zinit`): tiempo de la serie **aparcado hasta hablar con HW** (§16: hoy 14,1 µF, unos 14 min; propuesta 1 µF, unos 55-105 s, `wdit = 60` y refresco temprano en `zinit`; faltan medidas de arranque). **Fase 3, `upgradefw` como envoltorio de RAUC** (§17, 2026-11-19/20): ramas `upgradefw-rauc` de apps (`e751e5f`) y meta-noxium (`92de707`, base `routex-apps`), compiladas (build 20261120140601), **sin PR**; revisadas el 2026-11-26 (detalles menores en §17). En placa (plan en las notas compartidas, `fase3-prueba-en-placa.md`): pasos 0 y 1 OK (2026-11-20; release por la web), paso 2 (SFTP con huella, VM Ubuntu en NAT en FOX-PC-05) OK (2026-11-27/30), paso 3 (rechazos) OK; el bundle alterado dejaba la otra ranura `bad`: `upgradefw` lo lee entero antes (apps `739ec65`, probado en placa: 18 s). Paso 4 (correcciones) OK, también zmodem tras el arreglo (apps `2711bdb`) y con el motivo del rechazo en la salida (apps `f26e144`), probado el 2026-11-30. Pasos 5 (SNMP, `origin=snmp`) y 6 (vuelta atrás, `rollback` en el historial) OK el 2026-11-30: **prueba en placa completa**. **PR abiertas el 2026-11-30**: apps #39 (`upgradefw-rauc` → `main`) y meta-noxium #13 (`upgradefw-rauc` → `routex-apps`). Apps #39 fusionada (`ea91ac4`); `SRCREV` de `routex-apps` subido a `ea91ac4` en la rama de la #13 (`f915d75`). meta-noxium #13 fusionada en `routex-apps` (`7799324`, 2026-11-30): **fase 3 cerrada**; `externalsrc` comentado en `local.conf` (las apps salen del `SRCREV`). Quedan detalles menores sin decidir (§17): reintentos de `remote` ante fallo de autenticación o de clave de host, `zmodem_do` silencioso y si "time not synced" debe contar `webSYNCed`. **Fase 4, comprobación automática y aviso** (§18, 2026-11-30): índice firmado en CMS con EKU propio, `upgradefw check/install-available/auto/status`, `zcrond`, consola, web y SNMP (`routexFirmware`, trap); `auto_install` off por defecto (decidido). Rama `upgrade-check` de apps (`26b272c`), compilada; **probada en placa completa** (2026-11-30/12-01: comprobación, rechazos, aviso en consola y web, instalación, SNMP, trap y `auto_install` con una sola vez por versión, §18); apps #40 fusionada (con #41, NTP sin WAN: `main` `d4bfd96`); meta-noxium rama `upgrade-check` (`0f51eed`, SRCREV, compilada) subida, fusionada en `routex-apps` (PR #14, `812ebd6`): **fase 4 cerrada** (2026-12-01). **Fase 5, anti-rollback, EKU y firma con token** (§19, 2026-12-02; R.192, R.193): svn por release, suelo en `mmcblk0boot1` + `/data` que sube al marcar buena, `pre-install` de RAUC, EKU `.2` release y `.3` correcciones, `mkrelease.sh` con PKCS#11; **probada en placa completa** (pasos 0-10, con SoftHSM2); apps #43 fusionada (`main` `52316d4`); meta-noxium PR #16 (`anti-rollback`, SRCREV `1585167`) fusionada en `routex-apps` (`c4d4763`): **fase 5 cerrada** (2026-12-02). **Siguiente (decidido 2026-12-02): hilo 6, endurecimiento de servicios** (`memoria/project_cra_servicios.md`): propuesta en 6 fases aprobada el 2026-12-03; **fase 1 (ajustes de configuración) probada en placa** y apps #44 fusionada (`main` `1caeb57`); meta-noxium rama `endurecer-fase1` (SRCREV `22cd335`) **con PR a `routex-apps` por abrir/fusionar**. **Fase 2 (sesiones web, CSRF, faillock) probada en placa** (2026-12-04) y apps #45 fusionada (`main` `2884be5`); meta-noxium rama `endurecer-fase2` (SRCREV `932f5dc`, incluye la fase 1) **con PR a `routex-apps` por abrir/fusionar**. Pendiente: probar SSH con AAA real (antes nunca se aplicaba). **Fase 3 (certificado por equipo, huellas, mTLS) probada en placa** (2026-12-09, pasos 1-8; 7 fallos encontrados y arreglados) y apps #46 fusionada (`main` `a3d7ccd`); meta-noxium PR #18 (`endurecer-fase3`, SRCREV `a3d7ccd`) fusionada en `routex-apps` (`f001bf8`): **fase 3 cerrada** (2026-12-09). Ojo: con CRL hace falta una por cada CA (lighttpd `CRL_CHECK_ALL`); B4J debe tolerar las líneas de huellas en `provision status/done`. Sin probar: `zmodem crl` con terminal y `provision done` completo. **Fase 4 (canales de gestión: paquete `mgmt`, cadena `MGMT`, guarda, WAN cerrada de fábrica, SMS sin `AT*secret`) probada en placa** (2026-12-10/11) y apps #48 fusionada (`main` `7366b97`); meta-noxium PR #19 (`endurecer-fase4`, SRCREV `7366b97`) fusionada en `routex-apps` (`8a1aeb4`): **fase 4 cerrada** (2026-12-11). Pendientes aparte de la fase 4 (syslog `peers`, SMS con Quectel y Fibocom, zserial, `system-settings.sh` y `ssh.authorizedKeys`) en `memoria/project_cra_servicios.md`. **Fase 5 (clave SFTP Ed25519 por equipo, CA de host, `%serial`, XML 0.1.0 sin secretos que siguen a la imagen) probada en placa** (2026-12-14) y apps #49 fusionada (`main` `79405d1`); meta-noxium PR #20 y #21 (`endurecer-fase5`, SRCREV `79405d1`, `branch=main`, con `routex-parameters.init`) fusionadas en `routex-apps` (`bb4c84a`): **fase 5 cerrada** (2026-12-14). B4J debe tolerar las líneas `sftp`/`sftp-pubkey` de `provision`. **Fase 6 (`cry` con clave por equipo, `.nox` con frase, `provision oem`, `%serial`/`%unesa` en APN) probada en placa** (2026-12-15) y apps #50 fusionada (`main` `59b18b6`); meta-noxium PR #22 (`endurecer-fase6`, SRCREV `59b18b6`, `branch=main`) fusionada en `routex-apps` (`0a4aa55`): **fase 6 cerrada, hilo 6 hecho**. Pendientes que deja: **quitar la clave común 0 de `cry_key_get.c` antes de la primera release** (los `.nox` y XML heredados dejarán de leerse); B4J pasa a `provision oem <fichero.nox>` con la frase por stdin y deja de usar `cry`; vuelta a fábrica real al hilo 7 (`memoria/project_cra_fabrica.md`). **Hilo 7, fase 1 (vuelta a fábrica real y botón) probada en placa** (2026-12-17, pasos 0-8) y apps #52 fusionada (`main` `0f09840`); meta-noxium PR #23 (`fabrica-real`, SRCREV `0f09840`, `branch=main`) fusionada en `routex-apps` (`05ef3df`): **fase 1 cerrada**. **Fase 2a (log guardado en trozos cifrados, retención, volcado al apagar, historial de ranuras) probada en placa** (2026-12-18) y apps #53 fusionada (`main` `042af2a`); meta-noxium PR #24 (`logging`, K19syslog-store, SRCREV `042af2a`) fusionada en `routex-apps` (`044d0ef`): **fase 2a cerrada**. Siguiente: **2b (formato y SIEM)** y **2c (eventos)**; `timestamp` cada hora hecho (apps #54 `f82a47e`, meta-noxium #25); menores en la nota. Falta: comprobar `floor-reset` en `routex-image`, decidir el modelo de YubiKey de producción (5 FIPS o 5 NFC) y ceremonia real con dos CA (YubiKey 5C NFC de desarrollo ya firma release e índice por PKCS#11, probado en placa el 2026-12-09, `memoria/project_yubikey_dev.md`; **bloquea la primera release: el `ca.cert.pem` de `routex-image` es hoy la CA de desarrollo**, sustituirlo por las dos CA de la ceremonia), ayuda de la web. **Detalles de la fase 3** (2026-12-01): rama `remote-zmodem-errores` de apps (`b8de3c3` y `4a6f182`; apps #42 fusionada, `main` `4f7efdd`; meta-noxium PR #15 (`srcrev-remote-zmodem`, SRCREV) fusionada en `routex-apps` (`d2782d8`): **cerrado** (2026-12-01)): `remote` sin reintentos ante fallos definitivos (clave de host, autenticación, fichero; mira el stderr del cliente) y con el motivo en el mensaje; `zmodem_do` dice por qué falla y la cancelación. `4a6f182`: la consola lanza `rz -t 30` (3 s por lectura) y avisa de que Ctrl-X ×5 aborta; si Tera Term corta un envío ya empezado sin cancelar, `rz` antes esperaba indefinidamente en la práctica (10 s × 20 reintentos). **Probado en placa el 2026-12-01** (bundle `20261201142214`): todo OK; Ctrl-X ×5 aborta al momento; tras un corte, la consola vuelve sola en unos 2 min (se deja así). Bundles de prueba `20261201131934` y `20261201142214` (meta-noxium rama local `prueba-remote-zmodem` en luna, ya borrada). "time not synced" en las líneas `boot` se deja así (decidido). Configuración NTP de W32Time del PC ya restaurada (2026-12-01). Lo de abajo es el estado anterior.
  Hoy `upgradefw` solo actualiza
  las apps (`tar` sobre `/` de un `.nox` con una de las claves AES fijas de `cry_key_get.c`,
  SFTP sin comprobar el servidor). Propuesta: RAUC sin D-Bus, apps dentro de la imagen,
  `wks` con `rootfs_a`/`rootfs_b`/`data`, u-boot propio con contador y entorno con lista
  blanca (cambia el diff 6), `upgradefw` como envoltorio con historial (R.159) y SNMP (R.85),
  comprobación diaria con aviso. Decidido (2026-11-09): RAUC, apps dentro de la imagen,
  u-boot propio en la SPI-NOR sin red con el entorno en `mmcblk0boot1`, SD instaladora y SPI
  deshabilitada en producción; eMMC de 3,69 GiB. **Rama `uboot-propio` de meta-noxium**
  (`ef5f07a`): TF-A con la DDR de Aries, u-boot 2024.07 `routex-w5`, flash writer y DT de la
  SPI; compila, **sin probar en placa**. Falta preguntar a Aries si entregan los SOM grabados
  y aprobar el cambio del diff 6.
- **Herramienta de firma del desafío-respuesta** (sale del hilo 1, hilo propio sin empezar):
  firma el reto `noxrepair-v1 <serie> <nonce>` con la privada de reparación Ed25519; dónde se
  guarda (YubiKey/HSM o máquina sin red) y registro de quién pide.
- **Cuentas, fases 2 a 6** (`memoria/project_cra_roles.md`): roles en consola y web, política
  y caducidad, `pam_faillock`, inactividad, rol del AAA por PAM, `support` y SNMPv3 por rol.
  Sin empezar; falta la lista de comandos de `operator` y de diagnósticos (usuario).
- **Hora sin RTC** (`memoria/project_cra_hora.md`): guardar la hora cada hora, hora del
  navegador endurecida, RTC en el hardware definitivo.
- **Entradas para los hilos 5, 6 y 7**: `memoria/project_cra_arranque.md` (u-boot, diff 6,
  JTAG, SCIF), `memoria/project_cra_servicios.md` (web con sesiones, R.190, clave SFTP por
  equipo, limpieza de los XML 0.1.0, `cry` por equipo, aprovisionamiento automático) y
  `memoria/project_cra_fabrica.md` (botón y vuelta a fábrica).
- **SoC**: prototipos con R9A07G043U11GBG; la serie, probablemente con R9A07G043U15GBG (OTP y
  criptografía). El pack de seguridad de Renesas (`doc/renesas-seguridad/`) dice que el U11
  **no** admite las funciones de seguridad: el arranque seguro necesita muestras con U15.
- **Falta del usuario**: lo que recopile de la empresa.
- **rsyslog (rama de Nacho, punto l)**: busybox ya sin comandos de log (meta-noxium
  `5f9f791`, probado en placa). Falta en las apps: `logread` propio en `/sbin/logread` (o
  cambiar `CMD_LOGREAD` en `include/cmd.h`; hasta entonces `syslogread` falla), `syslogread`
  = flash cifrado + `logread`, quitar `struct shbuf_ds` de `include/syslogn.h` (era del
  `logread` de busybox) y `console/source/mod_status.c:762`, que busca `syslogd` en vez de
  `rsyslogd` (sale "not running").

### IPv6 y DHCP (R.49, R.54-56, R.76) — ver `memoria/project_ipv6.md`

- **`ipv6-off-firewall` fusionada y probada en placa** (PR #6, 2026-10-05: `ip6tables -S` da
  INPUT/FORWARD en DROP y solo `-i lo`, `forwarding = 0`): con
  `network.@ipv6[0].enable=off`, el cortafuegos IPv6 carga un ruleset cerrado (solo
  loopback, `/tmp/ip6tables.off.run`, también al parar el cortafuegos) en vez del de por
  defecto que lo aceptaba todo, y `net.ipv6.conf.all.forwarding=0`. Antes la LAN quedaba
  abierta a la WAN por IPv6 con IPv6 "desactivado".
- **Probar en placa** al validar la WAN por SFP con los routers de la oficina: cliente
  DHCPv4/DHCPv6 y PD en la SFP (con una LAN `pd` anunciada por dnsmasq), IPv6 estática en la
  SFP, reenvío real del relay DHCPv4/DHCPv6, tráfico LAN↔WAN por IPv6 (estáticas IPv6
  activas) y reglas de Firewall > IPv6 desde la WAN, incluida la de máscara. Después SSH y
  SNMP por IPv6, y OSPFv3/BGP con IPv6 en el modo experto de FRR.
- **Sin decidir**:
  - Cómo será la WAN de la red privada. Túneles sobre IPv4 → comprobar que `vpnvisor`
    (IPsec/GRE/DMVPN) admite IPv6 dentro. APN privada con IPv6 → falta la parte QMI
    (`worker_qmi.sh` solo pone IPv4; `ipv4v6` necesita dos sesiones WDS). Preguntar al
    operador si da ruta fija de un prefijo (*framed route*) o DHCPv6-PD.
  - Si IPv6 viene activado de fábrica (las configuraciones 6.2.1 lo traen a `off`).
- **Menores**: relay por multicast (`ff05::1:3`) y varios servidores de relay.

### IPsec (R.67-71, R.82) — ver `memoria/project_ipsec.md`

- **Fusionado (PR #8, 2026-10-06)**: lo de Nacho + cierre de la revisión + interfaces XFRM
  `ipsecN` con rutas en staticd. **Probado en placa (2026-10-07)**: túnel PSK LAN↔LAN con
  CHILD_SA, `if_id`, ruta por `ipsec1` y ping. **Nacho verifica el resto** con la lista de
  `project_ipsec.md` (stop, DPD, RSA/CA, web) y «Cómo probarlo» del documento de revisión.
- **Entre dos Routex (2026-10-29)**: PSK, RSA y DPD (reconexión al volver la fibra) bien.
  **CA aplazada hasta que vuelva Nacho**: falló por usar los certificados del escenario
  Routex↔VM Ubuntu; repetir con una CA nueva, un certificado por equipo y sin el certificado
  del otro extremo cargado (detalle en `project_ipsec.md`).
- **Página web IPsec fusionada** (PR #9, 2026-10-06; "Monitoring" pasa a "DPD" en consola
  y webif). **Guardado probado como CGI en placa (2026-10-07)** con PSK; falta el modo
  RSA/CA (carga de PEM y obligatorios).
- Si `--list-sas` muestra CHILD_SA duplicadas: quitar el `swanctl -i` de `do_ipsec_up`.
- Syslog no se reinicia si solo cambian sus certificados (`pem_save` no dice si reescribió).
- INPUT desde `ipsecN` al router (para OSPF/BGP por IPsec).
- Kernel: AES/SHA ARMv8 CE si `/proc/cpuinfo` lo confirma.

### pathvisor, monitor de caminos (R.74) — ver `memoria/project_pathvisor.md`

`vpnvisor` descartado; demonio nuevo `pathvisor`, hasta 8 monitores, sin conmutación de SIM.
- **Fase 0 fusionada** (PR #7 GRE en staticd, PR #8 IPsec por XFRM): falta probarla en
  placa (GRE: ruta `proto static`, cae y vuelve con `ip link set tun_gre0 down/up`).
- **Fase 1 + webif fusionada** (PR #10, `17eac69`, 2026-10-07) y **probada en placa**
  (cambio de camino por estáticas, reinicio de IPsec, reinicio de FRR, parada de
  pathvisor; webif vista en el navegador).
- **Rutas de los túneles IPsec y GRE con `monitor` y `distance`** fusionadas (PR #11,
  `68d9578`) y probadas en placa (cambio de camino al respaldo sin oscilar).
- **Probados en placa (2026-10-07)**: la consola de pathvisor entera (alta icmp/tcp, las
  13 opciones, 8 valores no válidos rechazados, `info`, `exec`, `monitor delete`) y el
  método `tcp` (UP con RTT ~1,7 ms al 22 de VM-B; DOWN en ~5 s a un puerto cerrado).
- Sin probar: `bind()` de `tcp` a `source`; ruta GRE repuesta con un túnel GRE real;
  páginas GRE e IPsec (Route Distance) en el navegador. (El POST de la página IPsec, con
  Monitor y Route Distance, ya está probado: ver `memoria/project_ipsec.md`.)
- La placa de pruebas queda con estáticas (también el respaldo a 10.30.0.0/24 por VM-B),
  monitores `vma`/`tun` (`tun` con `iface ipsec1` + `source`) y túnel 1 de prueba **solo
  en running** (WAN SFP sí guardada).
- **Fase 2 (RTT y pérdida, estado DEGRADED)** fusionada (PR #12, `552b551`) y probada en
  placa con `netem` (con `tcp` se mide el RTT de la conexión, visto en placa).
- **Fase 3 (BFD)** fusionada (PR #13, `0043baa`) y probada en placa. Sin probar:
  multisalto y BFD por un túnel.
- La placa lleva además el monitor `vmabfd` (bfd a VM-A) del que depende la ruta
  principal a 10.20.0.0/24, y `bfdd` en marcha (solo en running). VM-A tiene FRR con
  `bfdd` y la sesión hacia la placa.
- La placa de pruebas lleva además `vma` con `rtt_max 100`, `loss_max 20`, `window 5`
  (solo en running).
- wanvisor al arrancar: `mdm1: mdm_keep_init failed, WAN sin keepalive` (visto
  2026-10-06, ajeno a pathvisor). Mirar por qué: ¿`keep` con nombre (`google.com`) en vez
  de IP? `keep_init` solo acepta IPs.
- **Hecho: fusionado (PR #25) y probado en placa el 2026-10-21**: quitar restos de vpnvisor: DMVPN entero (página `vpn-dmvpn.sh`, consola `mod_dmvpn`, el
  caso `dmvpn` de `apply.sh` y la parte DMVPN de `status-vpn.sh`) y el propio `vpnvisor/`
  del repo. La página IKEv2 y el caso `ikev2` ya salieron (PR #9).

### FRR (R.54, R.55, R.60) — ver `memoria/project_frr_routing.md`

Falta la parte modelada de OSPF/BGP (hoy solo el "modo experto" en base64) y VRF (R.60).

### Quectel RG255C-GL — funcionando; ver `memoria/project_rg255c.md`

- Verificar el roaming (`data_roaming`, ya corregido en `main`) con una SIM en roaming.
- 5G SA (PR #1): probar con cobertura SA real (en el laboratorio la n78 da `srxlev` −24):
  `AT+QENG="servingcell"` frente a la consola, RAT y generación mostrados, y si el registro
  en SA llega antes con `redcap_search_timer` a 10 s.
- Dos propuestas sin decidir sobre el encendido en placas sin M.2 (en la nota).

### Telit FN920C04 — conecta en placa, lo integra Nacho; ver `memoria/project_fn920c04.md`

M.2 5G RedCap con QMI. El kernel CIP ya lo reconoce. Apps rama `telit-fn920c04` (sin fusionar):
wanvisor lo enciende, identifica, registra y conecta por QMI (2026-12-18). Falta info de
celda, SMS largos, CCLK sin NITZ, probar SIM2 y el bloqueo de roaming. Hardware Design leído:
encendido por nivel; falta esperar ~1 s entre bajar `pkey` y cortar `power` al apagar
(pines 20 y 67 del M.2 al aire en el W5: correcto).
Manuales en `doc/FN920C04/` del PC de la oficina (sin subir).

### Nueva placa W5 (rev. 2) — ver `memoria/project_w5_rev2.md`

Análisis hecho (2026-12-18): switch, módulo OSM y sugerencias; manual de TRIA leído; propuesta a HW:
LAN9646 y una sola MAC, ETH_B opcional (2026-12-19). Falta: prueba del PMIC a 3,3 V
(RGMII a 1000; antes confirmar con Aries qué cuelga del raíl), hablar con HW y pedir datos a TRIA.

### W5 de Nacho — por preparar; ver `memoria/reference_nacho.md`

Arranca de SD con una versión antigua: bootloader propio en la SPI, `.wic` a la eMMC,
`provision` y el `.nox` del W5 de froca (con frase). Nacho: clave SSH en su cuenta de GitHub.

### Registro de una SIM TGEL con el FG132-GL — a la espera de Fibocom

La SIM (`iot.tgel.es`, Vodafone GDSP) acampa con `+CEREG: 3,2` sin causa de rechazo; registra
en otros módulos. Preguntado a Fibocom el 2026-09-25 (carga automática de perfiles, IMS,
roaming). Detalle y pasos siguientes en `memoria/project_modem_qmi_registration.md`.

### SAVA-RC2100 — aparcado (2026-09-28)

El módem rechaza `AT+CGDCONT`/`AT+CGAUTH` hasta `+CPIN: READY`, lo que obliga a cambiar la
máquina de estados de wanvisor. Retomar solo si el usuario lo pide. Estado del código y
funciones por portar en `memoria/project_sava_rc2100.md`.

### Ayuda de la webif en Markdown — ver `memoria/project_webif_help.md`

- **Mecanismo + piloto QoS fusionados** (PR #18, `7030f63`), probados en placa.
- **Resto de páginas** (8, con el CSS viejo fuera) fusionadas (PR #19, `6c9d88d`),
  probadas en placa el 2026-10-17.
- Páginas sin ayuda todavía (las que no tenían texto): escribirla al tocarlas.
- Quitar el código viejo de ayuda de `common.awk`/`form.awk` (sin uso).
- **Manual** con pandoc a partir de los `.md`, en el orden del menú.
- Panel cortado en el móvil: viene de que la webif es más ancha que la pantalla.

### Fase B de la actualización de capas

El kernel ya no depende de `meta-renesas`: CIP 6.12.112-cip33 desde el `.bbappend` de
meta-noxium (hilo 3, `memoria/project_cra_kernel.md`). `meta-renesas` sigue en `tmp`;
ponerlo al día (fase B2) es opcional y sin prisa: quita `crypto` de `TUNE_FEATURES`
(recompila el userland), su parche `it6263` no aplica y trae u-boot/TF-A nuevos.

### Requisitos sin empezar

R.50 (L2TPv3: fusionado (PR #21) y probado en placa; VLAN de la consola arreglada y en CIDR (PR #22); LAN/switch/dummy/secundarias en CIDR fusionado (PR #23) y probado en placa (`memoria/feedback_cidr.md`); ver `memoria/project_l2tpv3.md`), R.60 (VRF, **aparcado para el final**: borrador en `memoria/project_vrf.md`; necesita
`CONFIG_NET_VRF=m`, `CONFIG_NF_CONNTRACK_ZONES=y` y `CONFIG_NETFILTER_XT_TARGET_CT=m`), R.65 (QoS multi-bearer; R.63-64 hechos con consola y web: `memoria/project_qos.md`), R.72 (root of
trust hardware), R.75 (802.1X), R.78 (gestión
out-of-band). Lista en `memoria/project_functional_requirements.md`.

### GPIO con gpinn — ver `memoria/project_gpio.md`

- Rama `gpinn-simple` de apps probada en placa (2026-11-09): subir el cambio de la consola
  serie de zcrond, abrir la PR y fusionar.
- zio sigue con `PINN_INT_BOTH`: pasarlo a un flanco + polling si algún RZ tiene entradas
  digitales.

### Comprobaciones en equipo

- **Ethernet caída en un arranque** (2026-12, una vez, no reproducido): `ravb` `eth0` con
  `NETDEV WATCHDOG` y reset a los 665 s, `sfp0` rebota y `page_pool` atascado; volvió al
  reiniciar. Si se repite, recoger lo de `memoria/project_ravb_tx_timeout.md` antes de
  reiniciar.

- Avahi y rpcbind fuera de la imagen (2026-09-30): confirmar que `netstat -tuln` ya no
  muestra el 5353/udp ni el 111.

### Cosas pequeñas apuntadas

- **Consola con comandos por tubería** (visto 2026-10-07, ajeno a pathvisor; **el usuario
  lo deja pendiente** para más adelante, sin arreglo ni rama abierta): con
  `printf … | console`, al entrar en cualquier submenú (también `ntp`) se pierde el resto
  de la entrada, y al acabarse stdin no sale sino que entra en bucle (prompt sin fin, CPU
  al 100 %, 16 MB de salida en 3 s). El código lo prevé (`zmod_read_line` salta líneas `#`
  "caso no interactivo, pipes"), así que debería funcionar. Sospechas: algo vacía stdin al
  entrar en un módulo (`tcflush`/reabrir) y `fgets` en EOF no termina el bucle. Con un
  terminal (`ssh -tt`) va bien.

- **Vistos en la prueba de la fase 4 del hilo 6** (2026-12-10/11, detalle en
  `memoria/project_cra_servicios.md`): syslog `peers` admite solo 3; SMS: espera de 10 s tras
  el Ctrl+Z de `AT+CMGS` (Quectel hasta 120 s), SMS que quedaban sin borrar, órdenes por SMS
  con los Fibocom; zserial sin filtro de origen (R.77); `system-settings.sh` vacía
  `ssh.authorizedKeys`.
- **Visto en la fase 5 del hilo 6** (2026-12-14): con SNMP apagado, `/etc/snmp/snmpd.conf`
  se queda del último arranque con SNMP (comunidades y contraseñas v3 en claro, 0600); zinit
  debería borrarlo.
- **SFTP con certificados SSH de usuario** (para más adelante, si un cliente quiere una sola
  línea de confianza para la flota): `webcert sftp cert import` y `CertificateFile` en `remote`;
  ver `memoria/project_cra_servicios.md` (fase 5, clave de flota).
- `AT+CEMODE` no se usa en ninguna parte del árbol.
- `wanvisor/source/wan_eth.c` — `simActive = 1` escrito a mano.
- `ztest.c` — mezcla convenciones de numeración de SIM.
- Los nombres de puerto del modo switch no están en shmem.
- Selectores `br0|lan0..` fijos en la webif.
- Parche de endurecimiento del `ntpd` de busybox.
- Decisión sobre el respaldo por NITZ para la hora.
- `TMPDIR` en los buildpaths de clixon (el QA de cligen del packagegroup ya está resuelto:
  `PACKAGE_ARCH` iba después del `inherit packagegroup`, meta-noxium `5fefea4`).

---

## 2. Decisiones tomadas y por qué

- **dnsmasq en vez de kea (2026-10-04)** para DHCPv4, DHCPv6, relay y DNS de la LAN (R.56).
  kea con boost y log4cplus ocupa ~21 MB en el rootfs y no tiene ni relay ni DNS; dnsmasq
  (2.90, meta-networking, con parches de CVE de 2026) cubre todo en unos cientos de KB, y
  como proxy DNS da a la LAN un DNS IPv6 (el router) aunque la WAN solo dé DNS IPv4. ISC
  dhcp descartado (EOL 2022), odhcpd descartado (depende de ubus/UCI de OpenWrt). Cliente
  DHCPv6: `dhcpcd` (poky). Los RA también los hace dnsmasq, no zebra, para seguir un prefijo
  delegado que cambie (`constructor:`). Aplicado en meta-noxium `5fefea4`.
- **Con prefijo delegado, cada LAN elige con `ip6 pd`** (no todas automáticamente), y el
  acceso desde la WAN se filtra con reglas IPv6 con máscara sobre la parte baja.
- **Sin cliente DHCP en la WAN móvil** (2026-10-05): no hace falta; por la móvil, prefijo
  para la LAN solo con ruta fija del operador o RFC 7278.
- **Con ACL de WAN activa, los RA de la WAN se dejan detrás de `ACL_WAN`** (2026-10-05): el
  usuario prefiere no tocarlo.

- **FRR en vez de Quagga**, estáticas en `staticd`, y "modo experto" en base64 antes que la
  parte modelada: ver `trabajo-hecho.md` §1. El motivo del base64 es que cabe en una opción
  UCI y es idéntico por consola (`cry_b64_encode`) y por web (`base64 -w 0`).
- **`frr.conf` es generado**: se acepta a cambio de que la configuración viva en UCI como todo
  lo demás. Consecuencia que hay que recordar: `vtysh write memory` no sirve de nada.
- **Actualizar toda la rama estable en vez de seguir con cherry-picks**: los cherry-picks solo
  tapaban lo que se veía (net-snmp, FRR) y dejaban abierta la deuda de seguridad de más de un
  año; el requisito R.82 pide seguridad al día. El kernel se separa en una fase B.
- **`debug-tweaks` fuera de producción** (2026-10-20, CRA hilo 1; antes se mantenía):
  la decisión anterior era esta: se quitó, se explicó qué implica (root sin contraseña,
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
- **Los dos módems no se encienden a la vez** porque la fuente sufre con los picos
  simultáneos. Con los gpio-leds (`default-state = "off"`, PR #20) el
  escalonado lo da la máquina de estados, que enciende `mdm1` y luego `mdm2`. No encenderlos
  juntos desde el DT.
- **wanvisor no gestiona el reset de los módems** (2026-10-19): si la señal existe, la levanta
  el kernel en el arranque (DT). En routex-w5 no existe y el HW hace un pull-up.
- **RG255C con el `qmi_wwan` de serie, no con el `qmi_wwan_q` de Quectel**: el de Quectel
  fuerza QMAP en ese PID y no encaja con `worker_qmi.sh` (ver `memoria/project_rg255c.md`).

---

## 3. Trampas encontradas — no repetir

- **En el RZ/G2UL una ED con ambos flancos o con debounce tumba la petición de todo el
  gpiochip** (EINVAL): el IRQC no admite `IRQ_TYPE_EDGE_BOTH` y el debounce por software del
  kernel pide los dos flancos. Y las ED de un proceso en el mismo gpiochip comparten fd:
  leer una vez y repartir. Ver `memoria/project_gpio.md`.

- **Liberar un GPIO de salida en el RZ/G2L lo deja como entrada** (`rzg2l_gpio_free()` en
  `pinctrl-rzg2l.c`): una línea que tiene que conservar su valor sin depender de un proceso
  no puede ir por el char device. Un `gpio-hog` tampoco vale si userspace tiene que
  manejarla (devuelve `EBUSY`). Usar `gpio-leds` (ver `memoria/project_modem_power.md`).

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
  El push a GitHub (`origin`, desde el 2026-10-29) va por SSH con la clave de `noxium` y lo
  puede hacer Claude con `sudo -u noxium git … push`; el del remoto `luna` (HTTP) pide
  credenciales: lo hace el usuario, desde `sdk 7`.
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
- **Probar la consola de la placa sin teclear**: no por tubería (ver «Cosas pequeñas»), sino
  con un terminal y pausas: `( sleep 2; for c in "pathvisor" "info" "exit" "quit"; do echo
  "$c"; sleep 1; done; sleep 3 ) | ssh -tt -i root-key root@192.168.13.1 console`. Como
  root no pide contraseña; `exec` guarda y aplica, `noexec` guarda, `quit` descarta. La
  placa no tiene `timeout`: si algo se cuelga, `killall console`.
- **`chk_is_unsigned()` no aceptaba `pn` NULL** hasta la PR #13 (escribía en `*pn`); el
  uso habitual "validar sin guardar" con `NULL` es el de `chk_is_integer()`. Antes de
  pasar `NULL` a un `chk_*`, mirar que lo admita.
