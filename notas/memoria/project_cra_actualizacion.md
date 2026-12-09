---
name: project-cra-actualizacion
description: CRA hilo 4 (letras c y f; R.85, R.159) — actualización firmada y atómica A/B con vuelta atrás que sustituye o envuelve upgradefw; fase 1 (2026-11-09): análisis del upgradefw actual y del arranque, propuesta (RAUC, apps dentro de la imagen, u-boot propio con contador de arranques) y decisiones abiertas
metadata:
  type: project
---

**Estado (2026-11-12): arranque A/B en u-boot hecho y probado en placa (sección 8); RAUC
(fase 2) en la rama `uboot-propio` de meta-noxium (`019164b`), probada en placa el 2026-11-13:
instalación firmada, rechazos y vuelta atrás (sección 9). Apps dentro de la imagen, compiladas
por bitbake desde `routex-rz-apps` (rama `routex-apps`, `b8fed5f`, sale de `uboot-propio`; versión
en `/etc/routex-version`, apps PR #35 fusionada, `SRCREV` `7a29a46`),
probado en placa el 2026-11-17 (sección 10).** Lo que sigue es el análisis del 2026-11-09 y su historia. Hilo 4 de [[project-cra]]:
Anexo I parte I letras **c** (actualizaciones de seguridad, automáticas por defecto y
desactivables, con aviso) y **f** (integridad del software); requisitos de ENEL **R.85**
(gestión de versiones desde el NMS) y **R.159** (registrar los cambios de firmware). Deja
sitio al arranque seguro del U15 (hilo 5, [[project-cra-arranque]]).

## 1. Lo que hay hoy: `upgradefw` (apps `origin/main` `3a6dea3`, leído el 2026-11-09)

**Formato `.nox`** (`include/crypton.h`, `zlib/source/crypto/`): cabecera (`magic`, fecha,
`type`, algoritmo, versión) + atributos AES-256-GCM (`key_indx`, nonce) + UAAD de FOTA
(`reboot`, `family`, `hskp`, `mcu`, `sdk`, versiones `new/min/max` de fw y de kernel) como
AAD, y el `tar.gz` cifrado con su etiqueta GCM. **La clave es una de las 10 claves AES
fijas compiladas en `zlib/source/crypto/cry_key_get.c`** (`CRY_META_KEY_NOXIUM` = índice 0),
iguales en todos los equipos y en el `cry` del host: quien tenga un binario (o el `.nox` y
un equipo) puede descifrar **y fabricar** una actualización válida. La etiqueta GCM solo da
integridad frente a quien no tiene la clave: **no es una firma**.

**`upgradefw/source/main.c`**:
1. Origen: `upgradefw <fichero>.nox`, `upgradefw /tmp/...` (web) o `upgradefw remote
   [<fichero>]`, que baja por SFTP (`zlib/source/remote/remote.c`, servidor de UCI `remote`,
   clave `/home/root/.ssh/remote_privkey` o `sshpass`) con **`StrictHostKeyChecking=no`**:
   el servidor no se autentica.
2. Descifra a `/tmp/fota.tar.gz` (en RAM) y comprueba en `meta_cb`: tipo FOTA, familia
   Routex, `swid` = el del `registry`, `min`/`max` de versión de fw y kernel contra el
   `registry` (si el `registry` no tiene versión, **no comprueba**).
3. Extrae y ejecuta `tmp/script_pre.sh`, luego **`tar -xpf … -C /`** sobre el sistema en
   marcha, luego `/tmp/script_post.sh`. Si algo falla a medias, el equipo queda mezclado: no
   hay vuelta atrás.
4. Escribe la versión nueva en el `registry` (`registry_fw_iversion_set`; `k` si viene) y lo
   registra con `syslogn` (`new version: X -> Y`), `sync` y reinicio a los 5 s si `reboot 1`.

**Qué lleva el `.nox` de release** (`fotas/base`, `make base` → `BAS_<ver>_H6S4.bin.nox`):
el `apps-rzg2ul.tar.gz` entero **menos `usr/local/parameters`** (`EXCLUDE_OF_BIN`), con
`script_pre/post.sh` vacíos, `new-version` = `BUILD_VERSION` y sin `max-version` (para poder
pasar de una beta a la release). `fotas/beta` pone `new-version` y `max-version`
`<ver>.<n>`. **Solo actualiza las apps**: ni rootfs de Yocto, ni kernel, ni DT, ni u-boot.
Ojo: el tar de las apps **pisa ficheros de la imagen** (`/etc/inittab`, `/etc/init.d/*`,
`/etc/pam.d/passwd`, `/etc/lighttpd/*.conf`, `/etc/default/dropbear`, `iptables.up.run`…).

**Quién lo llama** (las tres por `proc_noshell_args`, síncrono):
- Consola, `console/source/mod_upgrade.c`: `upgrade remote [<fichero>]` y `upgrade zmodem`.
- Web, `webif/files/www/cgi-bin/system-upgrade.sh`: subida con `haserl
  --upload-limit=4096 --upload-dir=/tmp` (4 MiB, a RAM) o remoto; saca el texto de salida.
- SNMP, `zmibs/source/rtx_cmd_fota.c`: un SET de `COMMAND_MAKEFOTA` ejecuta `upgradefw
  remote` **dentro del SET** (el agente se bloquea mientras dura).

**Detalles vistos de paso**: en `do_script` la comprobación de modo usa `||` en vez de `|`
(`(st_mode & 1) != 1`: solo mira el bit de ejecución de "otros"). El texto de error de la web
compara `$XML_MSG`, que no existe en ese script. Irrelevantes si se sustituye.

**Datos persistentes que hoy viven en el rootfs** (`include/nxset.h`): `/usr/local/parameters`
(XML y `registry`, 0600), `/usr/local/nox` (log cifrado, `iccids`, `ft12`), `/usr/local/files`,
`/home/root/.ssh/remote_privkey`. Falta inventariar el resto (claves de host de dropbear,
certificado de lighttpd, certificados y claves de strongSwan, `/etc/noxrepair`, lo que
escriba `provision`).

## 2. Lo que hay hoy: imagen y arranque (luna, meta-noxium `40aa69b`)

- `routex-image-bootpart-mmc.wks`: **una sola partición** `--source rootfs --fstype=ext4
  --label root`, sin tamaño fijo. El kernel (`Image.gz` → `Image.gz-6.12.112-cip33…`) y los DT
  (`routex-w5.dtb` y la copia `msrzg2ul-baa.dtb` que pide el u-boot de Aries) van en
  `/boot` del rootfs. Imagen de producción del 2026-11-09: `ext4` de 280 MB, `wic` de
  365 MB, `tar.gz` de 60 MB.
- **Las apps no están en la imagen** (`packagegroup-nox-apps` solo trae terceros): se
  instalan después con el `.nox` o con `tar` sobre `/`. Por eso la imagen y las apps tienen
  versiones separadas (el `registry` guarda la de las apps).
- **u-boot**: los prototipos arrancan con el u-boot de Aries grabado en la SPI del SOM; el
  de meta-renesas (2024.07, `smarc-rzg2ul_defconfig`) se construye pero no se usa. Su
  entorno por defecto (`u-boot-initial-env-smarc-rzg2ul`) busca `boot/Image` y
  `r9a07g043u11-smarc.dtb` en la **partición 2**, que nuestra imagen no tiene: el `bootcmd`
  hay que hacerlo nuestro de todos modos. `bootdelay=2`, `env default -a` al principio del
  `bootcmd`, entorno en eMMC. Nadie en Linux toca el entorno (sin `libubootenv`).
- TF-A 2.10 con `BL2_BOOT_TARGET = "spi mmc esd"`; `flash-writer` y `firmware-pack` en el
  `wic`. **Diff 6** del hilo 5 (sin aplicar): u-boot sin pausa, sin consola y **sin entorno
  guardado** (`CONFIG_ENV_IS_NOWHERE`): choca con el A/B (ver 3.4).
- **eMMC: `mmcblk0` = 7733248 sectores = 3,69 GiB** (medido por el usuario, 2026-11-09;
  eMMC de 4 GB). **Confirmado que es la eMMC**: tiene `mmcblk0boot0`, `mmcblk0boot1` y
  `mmcblk0rpmb`, y hoy está sin particiones; se arranca de la SD (`mmcblk1p1`). Falta el
  `printenv` del u-boot de Aries. La **RPMB** (zona con escritura autenticada) sirve para
  guardar el suelo del anti-rollback fuera del alcance de quien reescriba `data`, aunque su
  clave hay que grabarla en cada equipo y protegerla (mejor con el U15). Con 2 ranuras de 1 GiB quedan unos 1,6 GiB para `data`.
- Init con sysvinit (rc5); sin D-Bus en la imagen que se sepa (comprobar).
- **No hay ningún W5 vendido**: solo los 5 prototipos, que se pueden grabar de nuevo.

## 3. Propuesta

### 3.1 Herramienta: RAUC (recomendada) frente a SWUpdate y un A/B propio

Ninguna de las dos está en meta-openembedded: son capas externas con rama `scarthgap`
(`meta-rauc` de rauc/meta-rauc y `meta-swupdate` de sbabic). Añadir una es tocar
`bblayers.conf` y clonar una capa en luna: **se propone, lo aplica el usuario**.
`libubootenv` (`fw_printenv`/`fw_setenv`) sí está en poky.

| | RAUC | SWUpdate | A/B propio (`upgradefw` nuevo) |
|---|---|---|---|
| Modelo | Ranuras A/B declaradas en `system.conf`; el paquete (`.raucb`) es un squashfs con las imágenes y un manifiesto | Muy flexible (`sw-description`, manejadores, Lua); A/B se monta a mano | Lo que se escriba |
| Firma | CMS/X.509 sobre el paquete; formato `verity` (dm-verity sobre el propio paquete, se comprueba al leer); cadena de CA y PKCS#11 al firmar | RSA o CMS sobre `sw-description`, hash por imagen | Por hacer (p. ej. Ed25519 con OpenSSL) |
| Cifrado | Formato `crypt` (1.8+): clave del paquete cifrada para cada certificado de equipo | AES-256-CBC con **clave simétrica** (el mismo problema que hoy, salvo clave por equipo) | Por hacer |
| u-boot | Integración hecha: `BOOT_ORDER`, `BOOT_A_LEFT`/`BOOT_B_LEFT`, `rauc status mark-good` | Por script (`bootcount`, variables propias) | Todo a mano |
| Superficie | Demonio pequeño (glib, OpenSSL); se puede compilar sin el servicio D-Bus | Servidor web propio, suricatta/hawkBit, Lua: más superficie | Mínima, pero código de seguridad propio que mantener y justificar |
| Comprobación periódica | `rauc-hawkbit-updater` aparte (o script propio) | suricatta integrado | Script propio |

**Recomendación: RAUC**, sin servicio D-Bus (instalación desde `upgradefw`), con paquetes
formato `verity`. Hace solo lo que falta (A/B, firma, contador, vuelta atrás), está muy
usado en industria, y lo que se deja fuera (web, servidor de despliegue) ya lo tienen la
webif, la consola y el SNMP. Un A/B propio exigiría escribir y defender ante el organismo
notificado la verificación de firma, la escritura de la ranura y el protocolo con u-boot.

### 3.2 Particiones (eMMC del SOM, tamaño por confirmar)

| Partición | Contenido | Tamaño orientativo |
|---|---|---|
| boot0/boot1 de la eMMC (hardware) | TF-A + u-boot propios cuando se pase a eMMC (hilo 5) | — |
| p1 `rootfs_a` | rootfs completo (Yocto + apps), con `/boot` (kernel y DT) | 1 GiB |
| p2 `rootfs_b` | la otra ranura | 1 GiB |
| p3 `data` (ext4) | todo lo persistente: `/usr/local/parameters`, `/usr/local/nox`, `/usr/local/files`, claves (`/home/root/.ssh`, dropbear, lighttpd, strongSwan), estado de RAUC, historial de actualizaciones | el resto |

`/usr/local` y los demás caminos persistentes pasan a la partición `data` (montaje o
enlaces), con los permisos actuales (`registry` 0600). Una actualización **nunca toca `data`**
salvo una migración explícita en el paquete (manejador `post-install` de RAUC), que sustituye
a los `script_pre/post.sh`.

**rootfs de solo lectura**: es el objetivo (letra f y base de dm-verity en el hilo 5), pero
las apps escriben en `/etc` (p. ej. `usrn.sh` con las cuentas). Propuesta: en esta fase rootfs
rw sin nada persistente en él (lo que se escriba se pierde al cambiar de ranura, que es lo
correcto), y auditar escrituras para pasar a ro.

### 3.3 Las apps dentro de la imagen

Una versión por release (SemVer, [[project-versioning]]) para todo el equipo: receta en
meta-noxium (`routex-apps`) que mete en el rootfs el `apps-rzg2ul.tar.gz` de la release
(con su `sha256` y fuera `usr/local/parameters`), con un `ROOTFS_POSTPROCESS_COMMAND` para
que pise los ficheros de la imagen igual que hoy. Ventajas: actualización atómica de todo, el
SBOM de la imagen ya incluye las apps, y desaparece el doble número de versión (`registry`
frente a imagen). El `.nox` de FOTA deja de usarse; `cry` y el `.nox` de configuración
siguen (son del hilo 6, `cry` por equipo).

Para desarrollo, instalar las apps a mano sobre la ranura activa sigue valiendo (lo que se
hace hoy con `tar`), sabiendo que se pierde al actualizar.

### 3.4 Arranque, contador y vuelta atrás

- Hace falta **nuestro u-boot** (el de Aries no sabe de ranuras). Es la parte del hilo 5 que
  **no** necesita el U15: TF-A + u-boot de meta-renesas, grabados con el flash writer en la
  SPI (como hoy el de Aries) o en la boot partition de la eMMC.
- `bootcmd` propio con el script de RAUC para u-boot: recorre `BOOT_ORDER` (`A B`),
  descuenta `BOOT_x_LEFT` (3 intentos), arranca `root=/dev/mmcblk0p1|p2 rauc.slot=A|B`; si las
  dos ranuras agotan intentos, vuelve a poner los contadores (o se queda en la última buena)
  y `reset`. Linux, cuando el equipo está sano, hace `rauc status mark-good`.
- **Choque con el diff 6**: el A/B necesita entorno guardado. Se resuelve con entorno
  redundante en eMMC (`CONFIG_ENV_REDUNDANT`) y **lista blanca**
  (`CONFIG_ENV_WRITEABLE_LIST` + `CONFIG_ENV_FLAGS_LIST_STATIC` con solo `BOOT_ORDER`,
  `BOOT_A_LEFT`, `BOOT_B_LEFT`): todo lo demás sale del entorno por defecto, así que nadie
  puede cambiar `bootargs` ni `bootdelay` escribiendo el entorno. `bootdelay=-2` y sin
  consola se mantienen. `fw_setenv` en Linux con `libubootenv` y `/etc/fw_env.config`.
- **Watchdog** hardware activo desde u-boot y alimentado en Linux: un cuelgue reinicia y
  gasta un intento.
- **"Sano"** (cuándo `mark-good`): ver la sección 13 (2026-11-17). Propuesta inicial: arranque completo de `zinit` y
  servicios clave en marcha a los N minutos; opcionalmente, alcanzar el servidor de gestión.

### 3.5 Firma y claves

- Paquete firmado en luna (o en una máquina aparte) con `rauc bundle`, dentro del
  procedimiento de release ([[project-cra-cve-procedimiento]]), y archivado con el resto.
- Jerarquía: **CA raíz de actualizaciones fuera de línea** → certificado de firma de
  release (y otro distinto de desarrollo, que solo aceptan las imágenes `-dev`). El equipo
  lleva solo el certificado de la CA en el rootfs (`/etc/rauc/ca.cert.pem`), así que cambiarla
  o revocar una clave de firma va en una actualización normal.
- Algoritmo: **ECDSA P-256 o RSA-3072** (los dos seguros en CMS con RAUC). Ed25519 en CMS no
  lo doy por soportado sin probarlo. Conviene alinearlo con lo que admita el arranque seguro
  del U15 (manual R11AN1002) para usar un solo HSM.
- Clave privada **en un token** (YubiKey/HSM por PKCS#11) o, como mínimo, en una máquina sin
  red; es el mismo problema que la clave de reparación del hilo 1 (herramienta de firma del
  desafío-respuesta): resolverlos juntos.

### 3.6 Cifrado (opcional)

El CRA pide integridad, no confidencialidad del firmware. Propuesta: **paquete firmado sin
cifrar**. Si la empresa quiere seguir cifrándolo, el formato `crypt` de RAUC con un
certificado por equipo (necesita aprovisionamiento por equipo; mientras no haya U15 la clave
estaría en `data` sin proteger). Nunca con una clave común, que es el problema de hoy.

### 3.7 Anti-rollback

- RAUC no lo trae: manejador propio (`pre-install`) que compara la versión del paquete con un
  **suelo de seguridad** guardado en `data` (y en el propio paquete: "esta release sube el
  suelo a X"). Bajar de versión se permite mientras no baje del suelo; la vuelta atrás
  automática a la otra ranura no cuenta como instalación.
- Con el U15, el suelo de la cadena de arranque va además al contador de OTP
  (`SECBTOPTION0`, hilo 5).

### 3.8 Kernel, DT y u-boot

- **Kernel y DT**: van en `/boot` de cada ranura y se actualizan con ella (hoy no se
  actualizan nunca). Con el hilo 5, `fitImage` firmado (kernel + DT, y la raíz de dm-verity)
  en la misma ranura.
- **TF-A y u-boot**: fuera de las actualizaciones normales (no son A/B: si falla la escritura,
  el equipo no arranca). Si algún día hace falta, procedimiento aparte con las dos boot
  partitions de la eMMC. Decisión abierta.

### 3.9 `upgradefw` como envoltorio (R.159)

Mismo nombre y misma interfaz (`<fichero>`, `/tmp/...`, `remote [<fichero>]`, salida
`OK`/`ERROR`), así que consola, web y SNMP no cambian salvo:
- Acepta `.raucb`; un `.nox` de FOTA se rechaza.
- `rauc install` a la ranura inactiva y cambio de `BOOT_ORDER`; reinicio según la opción.
- Descarga a `data` (no a `/tmp`): un paquete de unos 60-70 MB no cabe en el límite de 4 MiB
  de la web. La web sube por trozos o a `data`; SNMP lanza la instalación en segundo plano y
  expone el estado.
- **R.159**: cada intento queda en syslog (origen, versión anterior y nueva, firmante,
  resultado, vuelta atrás) y en un historial persistente en `data`
  (`/usr/local/nox/upgrade.log`), consultable desde consola, web y SNMP. También el arranque
  tras una vuelta atrás automática ("rolled back from B to A").
- Servidor remoto autenticado (sin `StrictHostKeyChecking=no`): SFTP con `known_hosts`
  fijado o HTTPS con la CA del servidor. Se cruza con el hilo 6 (clave SFTP por equipo).

### 3.10 Comprobación automática y aviso (letra c, R.85)

- `zcrond` comprueba cada día (hora aleatoria) un **índice firmado** en el servidor
  configurado: última versión, URL, `sha256`, si es de seguridad y su suelo.
- Aviso al usuario: banner en la web, línea al entrar por consola, objeto y trap SNMP
  ("hay actualización X").
- Opciones en UCI: `auto_check` (por defecto sí), `auto_install` (por defecto: decisión
  abierta), ventana de mantenimiento y **aplazar** N días. El CRA pide automáticas por
  defecto con opción de desactivarlas; en un router industrial gestionado por NMS se puede
  justificar en el análisis de riesgos (hilo 8) que por defecto solo avise, pero hay que
  escribirlo.
- **R.85 (versiones desde el NMS)**: objetos SNMP con la versión de cada ranura, la activa,
  la disponible, el estado de la última instalación y su historial; orden de instalar
  (remota o URL) y de cambiar de ranura. NETCONF cuando llegue R.87.

### 3.11 Encaje con el arranque seguro (hilo 5)

Este diseño es el que pide el hilo 5, sin rehacer nada: TF-A (firmado con la RoT de OTP) →
u-boot propio (sin consola, entorno con lista blanca) → `fitImage` firmado de la ranura →
rootfs con dm-verity (raíz en el FIT) → apps. La misma PKI con claves separadas para
arranque y para actualizaciones. Mientras no haya U15, la firma del paquete protege la
actualización remota, pero no frente a quien tenga el equipo en la mano (al análisis de
riesgos).

### 3.12 Migración

No hay W5 en campo: los prototipos se graban de nuevo con el `wic` nuevo (flash writer o
SD). No hace falta un `.nox` de transición. El i.MX287 queda fuera ([[project-cra]]).

## 4. Fases propuestas

1. u-boot propio con A/B (contador, entorno con lista blanca, watchdog) y `wks` de tres
   particiones; probar ranuras y vuelta atrás a mano con `fw_setenv`. (meta-noxium; el
   cambio de capas o `bblayers.conf`, propuesto.)
2. RAUC: capa, `system.conf`, `rauc-mark-good`, paquete firmado con claves de desarrollo;
   apps dentro de la imagen; `data` con lo persistente.
3. `upgradefw` como envoltorio, historial (R.159), web/consola/SNMP (R.85).
4. Comprobación automática y aviso (letra c); índice firmado en el servidor.
5. Claves de release en token, procedimiento de firma en la release y anti-rollback.

## 5. Decisiones abiertas (para el usuario)

1. **Herramienta**: **RAUC (decidido, usuario, 2026-11-09)**.
2. **Apps dentro de la imagen, una versión por release (decidido, usuario, 2026-11-09)**.
3. **u-boot propio ya, en la SPI-NOR** (usuario, 2026-11-09: "más ventajas"; ver sección 7),
   sin red y con el entorno en `mmcblk0boot1`. Falta aprobar el cambio del diff 6 (entorno con
   lista blanca en vez de sin entorno).
4. **Algoritmo y custodia** de la clave de firma: ECDSA P-256 o RSA-3072; YubiKey/HSM o
   máquina sin red; quién firma.
5. **Cifrado** del paquete: sin cifrar (recomendado) o `crypt` con certificado por equipo.
6. **Instalación automática por defecto** o solo aviso por defecto (con justificación en el
   análisis de riesgos); ventana de mantenimiento. **Decidido (usuario, 2026-11-30): solo aviso (`auto_install off`)**, §18.
7. **TF-A/u-boot** fuera de las actualizaciones de campo, o con procedimiento aparte.
8. **rootfs** rw en esta fase y ro después, o ro desde ya.
9. **Criterio de "sano"** para `mark-good`.
10. **Tamaño de las ranuras** (eMMC de 3,69 GiB: propuesta 2 × 1 GiB + `data`).

## 6. Preguntas del usuario (2026-11-09)

- **¿Actualizaciones parciales?** La instalación siempre escribe la ranura entera (es lo que
  la hace atómica). Lo que puede ser parcial es la **descarga**: RAUC con *adaptive updates*
  (`block-hash-index`, por streaming HTTP con peticiones por rangos) o con paquetes `casync`
  baja solo los bloques que cambian. Sin eso, un paquete completo ronda los 60-70 MB.
- **¿Descomprimir en cada arranque?** No. El paquete se abre una vez, al instalar, y se
  escribe en la ranura inactiva de la eMMC. Al arrancar, la ranura es un ext4 normal montado
  desde la eMMC, como hoy. Lo único que se descomprime a RAM en cada arranque es el
  `Image.gz` del kernel (unos 7 MB, lo hace u-boot), igual que ahora. El paquete se guarda en
  `data` (o se lee por streaming), no en RAM.
- **¿Apps en la imagen = compilarlas con bitbake?** No hace falta: se siguen compilando con
  el SDK en la VM y una receta o un `ROOTFS_POSTPROCESS_COMMAND` mete el tar ya compilado en
  el rootfs (decenas de líneas). Lo delicado: el tar pisa ficheros de otros paquetes
  (`inittab`, `init.d`, `pam.d/passwd`, `lighttpd.conf`), así que como paquete normal choca en
  `do_rootfs` (o se quitan esos ficheros de sus recetas con `.bbappend`); y el tar tiene que
  llegar a luna antes del `bitbake` (o el SDK pasa a luna, ya previsto). Compilar las apps
  dentro de bitbake sería otro paso, más largo, y no hace falta para el A/B.
- **¿Una imagen por equipo?** No: **una imagen y un paquete firmado para todos los W5**. Lo
  propio de cada equipo (configuración, `registry`, claves, certificados, lo de `provision`)
  vive en `data` y no lo toca la actualización. La única excepción sería el cifrado `crypt`
  con certificado por equipo (un fichero con un destinatario por equipo): otra razón para no
  cifrar. Con el U15, lo propio de cada equipo va además en la OTP.
- **¿Sin cifrar se cumple el CRA?** Sí. Para las actualizaciones el CRA pide integridad y
  autenticidad (letra f: proteger programas frente a manipulación; letra c: actualizaciones
  de seguridad), y eso lo da la firma. La confidencialidad de la letra e es de los datos
  (personales, configuración, secretos), en reposo y en tránsito; el canal de descarga
  (HTTPS o SFTP con el servidor comprobado) ya la da en tránsito. La EN 18031-1 (mecanismo
  de actualización segura) y la IEC 62443-4-2 piden lo mismo: firma, no cifrado. ENEL
  tampoco pide cifrar el firmware (R.85, R.159). **Condición**: que la imagen no lleve
  secretos. Hoy los lleva: las claves AES comunes de `cry_key_get.c` van dentro de las apps
  (ya se sacan de cualquier equipo, sin cifrar o cifrado da igual; se arregla con `cry` por
  equipo, hilo 6); y hay que comprobar que `/etc/noxrepair/repair.pem` es pública. Se
  justifica por escrito en el análisis de riesgos (hilo 8).
- **Adaptive update: ¿un cambio al principio obliga a bajar todo?** No. RAUC calcula el hash
  de cada bloque de 4 KiB de la imagen nueva y lo busca **en cualquier sitio** de las dos
  ranuras locales (no en la misma posición); solo baja del servidor lo que no encuentra. Y lo
  que compara es el ext4 sin comprimir: un fichero cambiado toca sus bloques de datos y unos
  pocos de metadatos, y los ficheros que se desplazan siguen alineados a 4 KiB. Lo que manda
  es **cuántos ficheros cambian** (una app, pocos MB; un kernel nuevo, kernel y módulos).
  Matices: hace falta **build reproducible** (`SOURCE_DATE_EPOCH`, UUID y semilla del ext4
  fijos) o cada build cambia muchos bloques; lo que se baja es el bloque del squashfs del
  paquete que contiene el de 4 KiB (128 KiB por defecto, ajustable); servidor HTTP(S) con
  rangos y `NBD` en el kernel; la ranura se escribe entera en local (~1 GiB, casi todo copiado
  de la activa). Ahorra descarga, no escritura.
- **Configuración común a la flota sin clave común**: es del hilo 6, apuntado en
  [[project-cra-servicios]]. No condiciona la herramienta: para el hilo 4 basta con que la
  configuración viva en `data` y la imagen no lleve claves comunes.

## 7. u-boot propio y forma de trabajar (2026-11-09)

**Respuestas del usuario**: hay **BSP de Aries** del MSRZG2UL (en luna,
`/nox/yocto-routex-rz/sources/meta-aries-msrz`, dunfell; público en
github.com/ARIES-Embedded/meta-aries-msrz); el W5
tiene **accesibles los pines de modo de arranque y el SCIF**; la ranura SD en la serie **no está
decidida** (al usuario le gustaría); el bootloader de la serie, **en la SPI-NOR** como hoy
(sin cambiar los pines de modo; las boot partitions de la eMMC quedan libres para un A/B del
bootloader en el futuro).

**Riesgo previo**: el TF-A y el u-boot de meta-renesas son para la SMARC de Renesas (el build
saca `Flash_Writer_SCIF_RZG2UL_SMARC_DDR4_1GB_1PCS.mot`). El SOM de Aries puede llevar otra
DDR, PHY o SPI: nuestro TF-A/u-boot se hace sobre meta-renesas con los cambios del BSP de
Aries (parámetros de DDR, DT y configuración de u-boot). Un BL2 con la DDR mal no arranca:
solo queda el SCIF.

**Dos variantes, las dos en la SPI-NOR**:

| | Desarrollo (`ROUTEX_UBOOT_DEBUG = "1"`) | Producción |
|---|---|---|
| Consola y pausa | sí (`bootdelay` 2) | no (diff 6) |
| SD con imagen | arranca de la SD | no la mira (hasta el arranque seguro: solo FIT firmado) |
| Sin SD | eMMC A/B con contador y vuelta atrás | igual |

**Día a día**:
1. App: `scp`/`tar` sobre la ranura en marcha (rootfs rw en desarrollo), como hoy.
2. Imagen entera: Balena Etcher del `.wic` a la SD, como hoy. La SD lleva la misma
   distribución (`rootfs_a`, `rootfs_b`, `data`); raíz por `PARTUUID`, así que el mismo `.wic`
   vale para SD y eMMC.
3. A/B: la primera vez, arrancado de la SD, `rauc install` a la eMMC (`rauc.external`) o
   `bmaptool`/`dd` del `.wic`; luego sin SD. Después, `.raucb` del `bitbake` con
   `upgradefw`/`rauc install` y reinicio. Vuelta atrás: imagen que no llega a `mark-good` o
   `fw_setenv`.
4. eMMC rota: meter la SD.

**Grabar la SPI** (una vez por prototipo y cuando cambie): antes, copia del u-boot de Aries
(`sf read` a la SD). Luego, desde la consola del de Aries, `bl2_bp_spi-routex-w5.bin` y
`fip-routex-w5.bin` de la SD con `sf update`, o con el flash writer por SCIF
(`Flash_Writer_SCIF_*.mot` y los `.srec` del build, con los pines en modo SCIF). Un u-boot
nuestro que no arranque se recupera por SCIF.

### BSP de Aries frente a meta-renesas (leído el 2026-11-09)

SOM MSRZG2UL-BAA: U11, 1 GB DDR4, eMMC 4 GB, SPI-NOR 128 Mbit (AT25QL128A), como la SMARC.
- **Aries solo da soporte del G2UL en dunfell**: TF-A con `BOARD=msrzg2ul` y u-boot 2021.10
  (`ARIES-Embedded/renesas-u-boot-cip`, rama `dev/v2021.10/msrz`, `0755755`). Su rama
  `scarthgap/msrz` solo trae el G3E y su u-boot `v2024.07/rz` no tiene nada de MSRZ.
- **TF-A**: el parche `0001-MSRZG2UL-board-configuration.patch` solo **añade** la placa
  `plat/renesas/rz/board/msrzg2ul/` (parámetros de DDR generados con la herramienta de
  Renesas v3.0.1, `DDR_PLL4 = 1600`). El TF-A 2.10 de meta-renesas tiene la misma estructura
  de placas: el parche se aplica tal cual. **Los parámetros de DDR difieren de los de
  `g2ul_smarc`** (12 valores del controlador y 46 del swizzle): **nuestro TF-A actual
  probablemente no arrancaría el SOM**. FIP en la SPI en `0x1D200`, BL2 en 0. El flash writer
  también lleva parche de placa (`0001-MSRZG2UL-board-support.patch`).
- **u-boot de Aries**: `msrzg2ul-baa_defconfig`, `msrzg2ul.dtsi` (eth0 RGMII con PHY KSZ9031 en
  la dirección 7 y sus retardos, SD en `sdhi1` con alimentación por P11_2, eMMC en `sdhi0` de
  8 bits, SPI por RPC en dual, `wdt0` a 60 s), `include/configs/msrzg2ul.h` y
  `msrz-env.h`. **Entorno ya redundante en la SPI** (`0x100000` y `0x110000`, 64 KiB cada
  uno; su `fw_env.config` usa `/dev/mtd1`). Mapa de la SPI: BL2+FIP en el primer MiB,
  entorno, DT en `0x120000`, kernel en `0x140000` e initramfs en `0x740000` (sistema de rescate
  en la SPI). `spi_update` graba BL2 y FIP por TFTP; `mmc_boot` arranca `boot/Image.gz` de la
  SD `1:1` con `root=/dev/mmcblk1p1`. MAC fija en el entorno por defecto.
- **Propuesta**: TF-A 2.10 de meta-renesas + el parche de DDR de Aries (`TFA_BOARD =
  "msrzg2ul SOC_TYPE=1 SPI_FLASH=AT25QL128A"`), y **u-boot 2024.07 de meta-renesas con la
  placa de Aries portada** (DT, defconfig y cabecera; parche en meta-noxium). No usar el
  2021.10 de Aries: sin los 11 parches CVE de poky (R.188). Entorno donde lo tiene Aries.
- **Red en u-boot: no** (aclaración del usuario, 2026-11-09). El EVK de Aries tiene un PHY
  KSZ9131 (id `0022.1640`, dirección 7) en `eth0`; el W5 no tiene PHY: `eth0` va en RGMII
  `fixed-link` a 100 al puerto 5 (CPU) del LAN9646, que se configura por SPI (retardos RGMII
  internos en el lado del switch). Con el u-boot de Aries, el TFTP en el W5 seguramente no
  funciona. Arrancar el switch en u-boot exigiría un driver DSA por SPI (el `ksz9477` de u-boot
  2024.07, hasta donde sé, solo va por I2C) y no hace falta: la SPI se graba desde Linux
  (el DT del W5 ya parte la SPI-NOR en `bootloader`, `env`, `dtb`, `kernel` y `ramdisk`, como
  Aries) o desde u-boot leyendo de la SD, y se recupera por SCIF. **u-boot sin red** (también
  menos superficie de ataque, letra j).
- **Linux no ve la SPI-NOR**: `/proc/mtd` vacío en un W5 (2026-11-09), y `dmesg` da JEDEC `ff`
  (ya visto en el hilo 3, [[project-cra-kernel]]). El nodo `&sbc` del W5 es copia del de Aries
  para su kernel 5.10 (quad, 30 MHz, modo SPI 3 con `spi-cpol`/`spi-cpha`); el 6.12 usa el
  driver `rpc-if` de mainline, y el u-boot de Aries la lee en dual a 40 MHz sin modo 3.
  Arreglarlo es probar el DT en placa (sin modo 3, ancho 1 o 2).
- **Propuesta: entorno de u-boot en la boot partition 1 de la eMMC** (`mmcblk0boot1`, dos
  copias, `CONFIG_ENV_IS_IN_MMC` + `CONFIG_SYS_MMC_ENV_PART=2`), no en la SPI. Así
  `fw_setenv` funciona sin tocar la SPI desde Linux, y el nodo `&sbc` se puede **deshabilitar
  en Linux**: un root comprometido no puede reescribir el bootloader (letra f; el bootloader no
  se actualiza en campo, decisión 7). La SPI se graba desde u-boot (SD) o por SCIF. Ojo: las
  boot partitions salen con `force_ro` en Linux; comprobar que `libubootenv` lo gestiona.
  Alternativa: arreglar la SPI en Linux y dejar el entorno donde lo tiene Aries.
- **Decidido (usuario, 2026-11-09), pensando en la producción: las dos cosas.** (1) Arreglar la
  SPI en Linux (DT en placa), para que una **SD instaladora** (u-boot de Aries de fábrica →
  Linux de la SD) grabe SPI + eMMC y aprovisione en un solo paso, y para grabar nuestro u-boot
  desde Linux en desarrollo. (2) **Entorno en `mmcblk0boot1`** y `&sbc` deshabilitado en la
  imagen de producción; activo solo en la instaladora y en `-dev`. (3) **Preguntar a Aries** si
  entregan los SOM con nuestro bootloader grabado: entonces la instaladora solo graba la eMMC.
  El SCIF queda para recuperar. Con el U15, el instalador tendrá un paso más (claves en la OTP).
- **Kernel**: `routex-reduce.cfg` quita `SQUASHFS`, y RAUC lo necesita (los paquetes son
  squashfs), con `BLK_DEV_LOOP` y `DM_VERITY` (y `NBD` para el streaming). Falta ver si el
  kernel ve la SPI-NOR (RPC + MTD) para que `fw_setenv` llegue al entorno.

### Rama `uboot-propio` de meta-noxium (`ef5f07a`, 2026-11-09, sin probar en placa)

- TF-A 2.10 con la placa `msrzg2ul` de Aries (`TFA_BOARD`), u-boot 2024.07 con la placa
  `routex-w5` (parche propio: DT, defconfig, cabecera y placa portados de la `msrzg2ul` de
  Aries; sin red, USB ni PCI; entorno en `mmcblk0boot1`, offsets 0 y `0x10000`; sin
  `pwr-gpios` en `sdhi1` porque **P11_2 es `mdm2_pwr` en el W5** y el u-boot de Aries lo pone
  a 1), flash writer `Flash_Writer_SCIF_MSRZG2UL_DDR4_1GB_MSRZ.mot` y DT del kernel con la
  SPI-NOR sin modo 3 ni escritura en quad. Compila (`bitbake u-boot trusted-firmware-a
  firmware-pack flash-writer`). Arranque como hoy: SD si hay tarjeta (`boot/Image.gz`,
  `boot/routex-w5.dtb`, `mmcblk1p1`), si no eMMC (`mmcblk0p1`). Sin A/B todavía.
- **Por probar en placa**: copia de la SPI del u-boot de Aries antes; grabar
  `bl2_bp_spi-routex-w5.bin` en 0 y `fip-routex-w5.bin` en `0x1D200`; arranque de la SD;
  `/proc/mtd` con el DT nuevo; `saveenv` y `fw_printenv` en `mmcblk0boot1`; USB (módems) sin
  la inicialización de USB de u-boot; MAC de las interfaces (el entorno de Aries traía
  `ethaddr` fijo); módem 2 que no se enciende en el arranque; watchdog; flash writer por SCIF.
- **Prueba en placa, 2026-11-09/10.** Lo que pasó:
  - **La copia de la SPI de Aries salió a ceros.** El `mmc write` y el `dd` dieron ceros, y el
    equipo se quedó sin bootloader. Se recuperó por SCIF con los binarios de Aries que estaban
    en la sstate dunfell de luna (copia en `/tmp/aries-fw` de luna, que se borra al reiniciar;
    hay que guardarla en un sitio fijo).
  - **Lección: comprobar la copia antes de borrar nada.**
  - Recuperación por SCIF: `XLS2` → `11E00` → `00000` (BL2) y `XLS2` → `00000` → FIP en
    `20000` (el nuestro) o `1D200` (el de Aries).
- **Arreglos (en el clon de luna, rama `uboot-propio`, sin commit):**
  - **DDR.** Con los parámetros de Aries, el BL2 2.10 se colgaba en `ddr_setup` (paso 24). El
    `param_mc` pasa a ser el de la SMARC de 2.10, y el swizzle de Aries lleva `mc_mr2` 0xEC0 y
    `DDRMC_R040` |= 0x8000.
  - **FIP.** En TF-A 2.10 va en la SPI en **`0x20000`**, no en `0x1D200`.
  - **u-boot.** Ya entiende tablas de particiones: `PARTITIONS`, `DOS/EFI_PARTITION` y
    `CMD_PART`.
  - **USB.** `board_usb_init()` de Aries, tal cual.
- **Funciona:** TF-A 2.10, u-boot 2024.07, el entorno en `mmcblk0boot1`, Linux desde la SD,
  `/proc/mtd`, el USB con el módem 1 (RG255C-GL) y wanvisor. `stress-ng --vm --verify` pasó sin
  errores durante 28 minutos, así que la DDR está bien.
- **Abierto (2026-11-10): `reboot` no reinicia.** Linux se para en `reboot: Restarting system`
  y el equipo se reinicia a los 60 s con el watchdog (corrección del 2026-11-12: wanvisor **no**
  abre `/dev/watchdog`, ni nadie; por qué saltó el WDT0 ahí no está aclarado). Además,
  algunos arranques después de ese reinicio se cuelgan en `Starting kernel`. Lo que sabemos:
  - La causa más probable es que TF-A 2.10 implementa PSCI `SYSTEM_RESET`, que la v2.9 de
    Aries no tenía. Con la v2.9, Linux usaba su driver `rzg2l_wdt`.
  - El `rzg2l_system_reset` de 2.10 apaga y enciende los relojes del WDT0 y solo escribe
    `PEEN=1`, sin poner antes `PECR=0` como hace Linux.
  - Pruebas pendientes desde u-boot (`devmem` no está en la imagen):
    - `md.l 0x12800810 1`
    - A: `mw.l 0x12800814 1`
    - B: `mw.l 0x12800810 0; mw.l 0x12800814 1`
    - C: `reset`, que usa el driver de u-boot.
  - Si solo funciona B, el arreglo es añadir `PECR=0` en el `wdt.c` de BL31. Si funciona A,
    hay que quitar el `system_reset` de BL31.
  - Ver también si el cuelgue en `Starting kernel` sale solo después de un reinicio del
    watchdog: probar arranques quitando la alimentación.
  - **Resultado (2026-11-10):** `PECR` vale 0, y A, B y C reinician en el acto. El WDT0
    funciona y lo que falla es el `rzg2l_system_reset()` de BL31: o se queda esperando el
    `CLKMON` del WDT o no llega a ejecutarse.
  - **Arreglo, compilado pero sin probar:** el parche `0002-routex-w5-sin-PSCI-SYSTEM_RESET.patch`
    quita el hook, como en v2.9, y Linux vuelve a usar el restart de `rzg2l_wdt`. Está en el
    clon de luna, sin commit. Para probarlo, grabar
    `Descargas/w5-recuperacion/fip-routex-w5-sinreset.srec` de FOX-PC-05 en `20000` y hacer
    varios `reboot` seguidos: tiene que reiniciar en el acto, y hay que ver si desaparece el
    cuelgue en `Starting kernel`.
- **2026-11-11: el `reboot` ya reinicia, pero el kernel se cuelga al arrancar.**
  - Con el FIP sin PSCI `SYSTEM_RESET`, `reboot` reinicia en el acto. El parche 0002 de TF-A
    funciona.
  - **Abierto:** el kernel se cuelga sin escribir nada tras `Starting kernel`. Falla en torno a
    la mitad de los `reboot` y alguna vez en frío (1 de 3). El LED de run no parpadea: está
    muerto. Parando u-boot y haciendo `boot` a mano no ha fallado. Con el bootloader de Aries
    no pasaba.
  - **Descartado, con pruebas en placa:**
    - La DDR: `stress-ng`, `crc32` y `mtest` en u-boot, también con `dcache off`.
    - La lectura de la SD: el `crc32` del `Image.gz` es bueno en los arranques que fallan.
    - El tiempo desde el reinicio: con `sleep 5` falla igual.
    - El watchdog de u-boot: sin `CONFIG_WDT` falla 5 de 10.
    - La descompresión: con `boot/Image` sin comprimir falla 4 de 10.
    - El salto de u-boot: con trazas, el kernel y el DT tienen el mismo `crc32` en el
      arranque bueno y en el malo, también leídos sin cachés, y u-boot llega al salto.
  - **Dónde muere.** Se ve en la RAM desde u-boot tras el reinicio del watchdog; las
    direcciones salen del `System.map` de 6.12.112-cip33:
    - `boot_args` (`0x49075000`) tiene `57ff6000`.
    - `init_idmap_pg_dir` (`0x48f00000`) está construido.
    - La pila inicial (`0x49205f00`) está usada.
    - El `__log_buf` (`0x49172198`), rellenado antes con `ee`, sigue con `ee`.
    - Conclusión: el kernel entra y muere **al activar la MMU y las cachés**, antes de limpiar
      el BSS.
  - **No sirve para separar:** nuestro BL2 con el FIP de Aries en `20000` no arranca.
  - **Siguiente prueba:** `fip-routex-w5-PRUEBA-inval.srec`, que antes de saltar invalida por
    direcciones la caché de toda la RAM, la caché de instrucciones y la TLB. La hipótesis es
    que quedan restos en la caché L3 que el vaciado por set/way de u-boot no limpia.
    - Si arranca siempre, dejarlo en el parche de u-boot.
    - Si no, mirar el estado en que BL31 2.10 deja el procesador (EL2 sin usar, kernel en EL1).
  - **Trampas:**
    - El u-boot de Renesas reescribe `wdt_status` y `wdt_timeout` cada segundo: `setenv
      wdt_status 0` no dura.
    - Su `bootm.c` hace `strcat` sobre `bootargs` del entorno sin reservar sitio (hoy cabe
      justo): corregirlo en el parche.
    - `devmem` no está en la imagen: usar `md`/`mw` de u-boot.
    - Los FIP de prueba (`-PRUEBA-*`) no están en la receta de luna.
- **2026-11-12: el culpable es TF-A 2.10; la rama pasa a TF-A 2.9.**
  - **Pruebas en placa:**
    - Invalidar las cachés por direcciones antes de saltar: falla 2 de 10. No son las cachés.
    - BL2 de Aries (2.9) + FIP mixto (BL31 2.9 de Aries + nuestro u-boot 2024.07) en `1D200`:
      **10 de 10**. Nuestro u-boot es inocente.
    - BL2 2.9 + nuestro FIP con BL31 2.10: no arranca. Las mitades de 2.9 y 2.10 no se pueden
      mezclar en ningún sentido.
  - **Comparando el código de 2.9 y 2.10 no aparece la causa.** BL31 prepara el EL2 sin usar
    igual que en 2.9. Los dos cambios hechos a mano en el swizzle (`mc_mr2` y `DDRMC_R040`)
    son todos los que Renesas hizo en los suyos. El driver de DDR de 2.10 está reescrito en
    buena parte y es la sospecha principal, sin confirmar.
  - **Decisión del usuario: TF-A 2.9 con el parche de Aries sin tocar.** En el clon de luna
    (rama `uboot-propio`, sin commit hasta probarlo en placa):
    - `PREFERRED_VERSION_trusted-firmware-a ?= "2.9%"` en `routex-w5.conf`.
    - `trusted-firmware-a_2.9.0.bbappend` con el `0001-MSRZG2UL-board-configuration.patch`
      original de meta-aries-msrz.
    - Fuera el parche 0002: 2.9 no trae PSCI `SYSTEM_RESET`.
    - **El FIP vuelve a ir en `1D200`.**
  - **Por probar:** `bl2_bp_spi-routex-w5-tfa29.srec` (`11E00` → `00000`) y
    `fip-routex-w5-tfa29.srec` (`00000` → `1D200`), compilados en luna.
  - **Pendiente:**
    - Pasar las CVE de TF-A 2.9 por el procedimiento del hilo 2.
    - Pedir a Aries los parámetros de DDR del MSRZG2UL para TF-A 2.10, junto con la pregunta
      de los SOM grabados.
    - Guardar en un sitio fijo los binarios de Aries de `/tmp/aries-fw` de luna.
- **2026-11-12 (tarde): no era TF-A 2.10, es el BL31 compilado en scarthgap (GCC 13).**
  - **Pruebas en placa, todas con TF-A 2.9 y nuestro u-boot:**
    - BL2 y BL31 compilados por nosotros en scarthgap: falla 2 de 5.
    - Nuestro BL2 + BL31 de Aries: 10 de 10. Nuestro BL2 es inocente.
    - Nuestro BL2 + BL31 recompilado con el GCC 9.5 de dunfell: **10 de 10**.
  - **Conclusión:** el mismo código de BL31 funciona con GCC 9.5 y binutils 2.34 y falla con
    GCC 13.5 y binutils 2.42. Lo de TF-A 2.10 era lo mismo: nunca se probó un 2.10 compilado
    con GCC 9. Las notas de más arriba que culpan a 2.10 o a la DDR quedan superadas.
  - **Causa sin encontrar.** Comparados los dos BL31 función a función:
    - El ensamblador, las tablas y la distribución en memoria son idénticos.
    - Las funciones en C hacen las mismas llamadas y tocan los mismos registros del sistema.
    - Las diferencias de código leídas a mano (GIC, TZC, MMU de EL3, `cm_prepare_el3_exit`,
      `cm_setup_context`, manejador SiP) son equivalentes.
    - No hay avisos del compilador ni instrucciones AT en el binario.
  - **Cómo acotarlo:** mezclar ficheros objeto de GCC 9 y de GCC 13 al enlazar BL31 y probar
    en placa, unas seis rondas de 10 `reboot`.
  - **Estado de la placa:** BL2 2.9 de scarthgap (`bl2_bp_spi-routex-w5-tfa29.srec`) y FIP con
    BL31 de GCC 9 y u-boot 2024.07 (`fip-PRUEBA-bl31-gcc9.srec` en `1D200`). Arranca siempre.
  - **Guardado en luna, en `/home/noxium/w5-bootloader`:**
    - `aries-fw/`: los binarios de Aries sacados de la sstate dunfell.
    - `gcc9-toolchain.tgz`: GCC 9.5 y binutils 2.34 de la sstate dunfell, con el intérprete
      cambiado a `/lib64/ld-linux-x86-64.so.2` para que corran fuera de bitbake.
    - `gcc9-bl31/`: el BL31 de GCC 9 (`bl31.bin`, `bl31.elf`), el ELF de GCC 13 para comparar y
      `preparar-gcc9.sh`, que extrae el compilador y las fuentes.
    - El FIP y el BL2 que lleva la placa.
  - **Rama `uboot-propio` subida (`29e1dce`, 2026-11-12):** TF-A 2.9 con el parche de Aries,
    y u-boot con particiones y USB. Ojo: el BL31 que compila esa receta (GCC 13) falla; el
    bueno es el de GCC 9 guardado en luna. Sin PR hasta resolverlo.

## 8. Fase 1 del A/B hecha (2026-11-12)

Decisiones del usuario: ranuras de **2 × 1 GiB** y **rootfs `rw` por ahora** (solo lectura
cuando entre RAUC con verity). Tamaños medidos: el rootfs de producción ocupa 199 MiB (206 MiB
el de desarrollo) sin las apps; comprimido, 57 MB. Una eMMC de 2 GB serviría con ranuras de
512 MiB.

En la rama `uboot-propio` de meta-noxium (`827a2bf`, subida, sin PR):

- **`wic/routex-image-ab.wks`**: `rootfs_a` y `rootfs_b` de 1 GiB con el mismo rootfs (kernel y
  DT en `/boot` de cada una) y `data` de 1,5 GiB, sin montar todavía. Tabla msdos; 3,5 GiB.
- **u-boot**: `bootcmd` = `run dev_sel; run slot_sel; run slot_boot; reset`, con las variables
  de RAUC.
  - `BOOT_ORDER` (por defecto `A B`), `BOOT_A_LEFT` y `BOOT_B_LEFT` (3 intentos).
  - Descuenta un intento por arranque y guarda el entorno; una ranura a 0 se salta. Si no
    queda ninguna, repone los contadores y reinicia.
  - Ranura A = partición 1, B = partición 2. De la SD si hay tarjeta, si no de la eMMC.
  - Pasa `rauc.slot=A|B` al kernel.
- **u-boot, parche 0002**: `wdt_overflow` ya no se añade con `strcat()` sobre el valor guardado
  del entorno (escribía fuera con `bootargs` largos).
- **Linux**: `libubootenv-bin` y `u-boot-env` (con `/etc/fw_env.config`: `mmcblk0boot1`, dos
  copias de 64 KiB). `fw_setenv` escribe sin tocar `force_ro` a mano.

**Probado en placa**: arranque de las dos ranuras desde la eMMC, cambio con `fw_setenv
BOOT_ORDER "B A"`, y vuelta a la otra ranura al cuarto arranque sin reponer el contador.

**El watchdog de u-boot no cubre a Linux** (confirmado por el usuario en placa, 2026-11-12):

- Arrancando de la eMMC con `routex-image-dev` sin las apps, o sea sin wanvisor, que es quien
  abre `/dev/watchdog`, la placa **no** se reinicia a los 60 s. El WDT0 que u-boot deja
  encendido deja de contar cuando arranca el kernel, sin que nadie lo refresque.
- Consecuencia, deducida y sin comprobar: ese watchdog solo cubre hasta que arranca el kernel.
  Si Linux arranca y se cuelga antes de marcar la ranura como buena, no hay reinicio
  automático y la vuelta atrás no salta sola.
- Para la fase 2 (decisión 9, criterio de "sano"): probar un rootfs que arranca el kernel pero
  no llega a userspace, y ver si algo tiene que mantener el watchdog activo en Linux hasta el
  `mark-good`.
- `fw_setenv` escribe en `mmcblk0boot1` sin tocar `force_ro` a mano (confirmado).

**Para grabar un equipo**: FIP en `1D200` (con el BL31 de GCC 9), `env default -a; saveenv` en
u-boot si había un entorno anterior, y `zcat imagen.wic.gz | dd of=/dev/mmcblk0 bs=1M` desde
un Linux arrancado de la SD.

## 9. Fase 2 del A/B: RAUC (2026-11-12, probada en placa el 2026-11-13)

**Capa**: `meta-rauc` rama `scarthgap` (`d63878f`) clonada en luna en
`/nox/yocto-routex-rz6/meta-rauc` y añadida a `build/conf/bblayers.conf` antes de
`meta-upgrades-scarthgap` (aprobado por el usuario; copia en `bblayers.conf.antes-rauc`). La
misma línea en la plantilla de meta-noxium.

En la rama `uboot-propio` de meta-noxium (**`c3ac288`** y **`019164b`**, subida, sin PR; u-boot sin tocar, así
que vale el FIP que lleva la placa):

- **Sin `DISTRO_FEATURES rauc`** (solo añade `nghttp2` a curl y opciones de `tar` a busybox,
  para streaming): `SKIP_META_RAUC_FEATURE_CHECK = "1"` en `routex.conf`.
- **rauc 1.15.2** con `PACKAGECONFIG = "json nocreate"`: sin servicio D-Bus (`rauc install`
  instala en el propio proceso), sin red, sin streaming y sin GPT. Sin `squashfs-tools` en el
  equipo (`BAD_RECOMMENDATIONS`): los paquetes verity los monta el kernel.
- **`system.conf`**: `compatible=routex-w5`, `bootloader=uboot`, `data-directory=/data/rauc`,
  `bundle-formats=-plain` (solo verity), keyring `/etc/rauc/ca.cert.pem` con
  `check-purpose=codesign`; `rootfs.0` = `/dev/mmcblk0p1` (A) y `rootfs.1` = `/dev/mmcblk0p2`
  (B), ext4 con `resize=true` (la imagen ext4 ocupa unos 290 MB y crece a la ranura de 1 GiB al
  instalar; `e2fsprogs-resize2fs`).
- **`rauc-mark-good` propio** (S99 de rc2-rc5): `rauc status mark-good` solo si `root=` es la
  eMMC (desde la SD, `rauc.slot` apunta a la ranura de la SD); con `/data/rauc/no-mark-good` no
  marca (para probar la vuelta atrás). Criterio de "sano" (decisión 9): sección 13 (ya no S99).
- **`routex-data`** (rcS S04): monta la partición 3 **del disco de `root=`** en `/data` (`noatime,
  nodev,nosuid`), no por etiqueta, que se repite en la SD y en la eMMC. Todavía no se ha movido
  nada persistente a `/data`.
- **Kernel**: `routex-rauc.cfg` con `SQUASHFS` (zlib y xz), `MD`, `BLK_DEV_DM` y `DM_VERITY`;
  `routex-reduce.cfg` ya no quita `SQUASHFS`. `BLK_DEV_LOOP` ya estaba; sin `NBD` (sin
  streaming).
- **Paquetes**: `routex-bundle` (de `routex-image`) y `routex-bundle-dev` (de
  `routex-image-dev`), verity, squashfs xz, unos 51 MB, `compatible=routex-w5`, versión
  `DISTRO_VERSION`. Firmados con `ROUTEX_RAUC_KEYDIR` (por defecto las claves de desarrollo; la
  release lo cambia en `local.conf`). `bitbake routex-bundle-dev routex-bundle`.

**Claves de DESARROLLO** (no son las de release; no van al repositorio, solo el certificado
público de la CA, en `recipes-core/rauc/files/ca.cert.pem`): en luna,
`/home/noxium/rauc-claves-dev`, ECDSA P-256 a 10 años: `dev-ca.*`, `dev-firma-1.*` (con
`extendedKeyUsage codeSigning`), y `otra-*`, una CA ajena para la prueba de rechazo; `LEEME` y el
script del 2026-11-12 en la carpeta. En luna, `rauc` necesita `--conf` con `check-purpose=codesign`
(`/home/noxium/rauc-pruebas/host-dev.conf` y `host-otra.conf`), o falla con "unsuitable
certificate purpose".

**Paquetes de prueba** en luna, `/home/noxium/rauc-pruebas`, copiados en FOX-PC-05 a
`Downloads\w5-rauc` junto con el `.wic.gz` de `routex-image-dev` del mismo build: `bueno`,
`otra-firma` (firmado por la CA ajena), `sin-firma` (squashfs sin firma) y `alterado` (un byte
cambiado a mitad). En luna se rechazan el sin firma ("Signature size is 0") y el de la otra CA
("unable to get local issuer certificate"); el alterado pasa `rauc info`, que solo comprueba la
firma del manifiesto: lo tiene que cazar dm-verity al instalar.

**Probado en placa el 2026-11-13** (eMMC grabada con el `.wic` de `routex-image-dev` desde la
SD y paquetes del build `20261113110610`), todo como se esperaba:
1. Arranque de A desde la eMMC: `/data` montada (`mmcblk0p3`), A y B `good`, `A B`/3/3.
2. `rauc install /data/bueno.raucb` desde A con el reloj en 2018: escribe B, `BOOT_ORDER=B A`;
   tras `reboot`, `root=/dev/mmcblk0p2 rauc.slot=B`, B `good` y `/` de 949 MB (`resize`).
3. Rechazos desde B: otra CA ("unable to get local issuer certificate") y sin firma ("Signature
   size is 0"), sin tocar A; el alterado pasa la firma, RAUC marca A `bad` **antes** de escribir y
   dm-verity corta la copia en el bloque cambiado (`data block 6222 is corrupted`, E/S): queda
   `BOOT_ORDER=B`, `BOOT_A_LEFT=0`.
4. Vuelta atrás: reinstalada A sin marcarla buena (`/data/rauc/no-mark-good`), tres arranques en
   A (`BOOT_A_LEFT` 2, 1, 0) y el cuarto en B (`BOOT_B_LEFT` 2); marcada B a mano, A `bad`.

**Arreglado durante la prueba** (`019164b`): la primera instalación falló con "certificate is not
yet valid" porque sin RTC, y sin NTP mientras no arrancan las apps, el reloj del W5 empieza en
2018, antes de la fecha de los certificados. `use-bundle-signing-time=true` en `[keyring]`: los
certificados se comprueban con la hora de firma del paquete. Consecuencias: las marcas de
`rauc status` (`installed`, `activated`) salen con la hora falsa, lo que importa para el historial
de R.159 ([[project-cra-hora]]); y un certificado de firma caducado o revocado sigue valiendo para
paquetes firmados antes, así que la revocación va por cambio de CA en una actualización.

**Trampas de la prueba**: sin apps no hay red (configurarla a mano: `eth0` y el puerto `lanN`
arriba, dirección en `lanN`) ni entrada por SSH como root (`-g` de dropbear, hilo 1): o la clave
de la cuenta `dev` (`ROUTEX_DEV_SSH_KEY`, privada en ningún PC conocido) o añadir una clave a
`/home/root/.ssh/authorized_keys` por la consola. La SD con una imagen anterior a la fase 1 no
tiene `fw_setenv`: los contadores, desde u-boot (`setenv …; saveenv`).

**Watchdog (2026-11-12)**: el kernel para el WDT0 que deja u-boot (`rzg2l_wdt` no detecta que
está en marcha: sin `WDOG_HW_RUNNING`), y en Linux **nadie abre `/dev/watchdog`** (comprobado en
apps `3a6dea3`). Pero el W5 lleva un **watchdog externo TPS3851G30EDRBR** (usuario) que refresca
`zinit` con el GPIO `wdi` (`zinit.c`, `gpinn_toggle (GPINN_WDI)` salvo `sys.wdi_off`, que ponen
`sys_reset`/`sys_reboot`/`sys_halt`). En los prototipos el tiempo es de **14 min** y una regleta
de postes lo deshabilita. Cubre los cuelgues desde el encendido hasta `zinit` (u-boot, kernel,
rcS): cada reinicio gasta un intento y al tercero u-boot vuelve a la otra ranura, sin necesidad
del WDT0. Condiciones: **las apps tienen que ir dentro de la imagen** (una ranura sin `zinit` se
reinicia siempre al agotar el tiempo; en la prueba con `routex-image-dev`, cada 14 min si la
regleta lo deja activo). **Decisión nueva: tiempo del watchdog en la serie**: más que el
arranque hasta `zinit` en el peor caso (sin medir), y una ranura rota tarda unas 3 veces ese
tiempo en volver (con 14 min, unos 42 min sin servicio).

**Reset hardware ordenado (usuario, 2026-11-12)**: `wdit` (`sysi_hw.h`, tiempo del TPS3851 en
segundos) está para el **reset hardware** que se ordena por SNMP, CLI, `console_at` o web:
`sys_reset` pone `wdi_off` (`zinit` deja de refrescar) y programa un `halt` a `wdit - 30` s (o
inmediato si `wdit` ≤ 60), para que cuando llegue el reset del TPS3851 el equipo esté parado y
se pueda quitar la alimentación sin riesgo. El usuario pide analizar una forma más rápida y
segura. Del TPS3851 (página de TI): tiene **entrada de reset manual `MR`**, salidas `WDO` y
`RESET` separadas, retardo de reset típico de 200 ms y el watchdog se puede deshabilitar con
pines lógicos.
**Circuito (usuario, 2026-11-13)**: el `MR` del TPS3851 va a la regleta de postes; su `RESET` no
va a ningún sitio (pull-up); su `WDO` va al `MR` de un TPS3840, cuyo `RESET` **corta la
alimentación principal de la tarjeta**. El reset hardware es un corte de alimentación de todo
(SoC, módems, switch), y hoy no hay camino por software más rápido que `wdit`. Propuesta:
- **Serie (hardware)**: un GPIO del SoC, en drenador abierto, al `MR` del TPS3840 en paralelo
  con `WDO` (también de drenador abierto). Apagado ordenado (parar servicios, `sync`, desmontar
  `/data`, `/` en solo lectura) y GPIO a 0: corte en segundos y solo con los discos limpios.
  Vale también como power cycle de todo desde consola o NMS. El GPIO tiene que quedar sin
  activar al encender y durante el arranque (entrada en alta impedancia con pull-up), o el
  equipo se queda cortándose la alimentación sin fin.
- **Ahora, sin hardware (apps)**: en `sys_reset`, apagado ordenado primero y luego dejar de
  refrescar (`wdi_off`): tarda lo mismo, pero el estado seguro ya no depende del margen de
  `wdit - 30`. El equipo deja de dar servicio durante todo el tiempo; con un `wdit` de 1-2 min
  apenas importa.
- Con el A/B: el corte cuenta como un arranque (gasta un intento; `mark-good` lo repone); el
  entorno de u-boot tiene dos copias. `sys_reset` no debe cortar un `rauc install` en curso
  (esperar o rechazar).

**Pendiente de la fase 2 y siguientes**:
- Apps dentro de la imagen: hecho en la rama `routex-apps` (sección 10), probado en placa el 2026-11-17.
- Resto de lo persistente a `/data`: hecho (PR #5 a `routex-apps`, sección 11), probado en
  placa el 2026-11-17 (falta el DUID de dhcpcd con la WAN en DHCP).
- u-boot: `rauc.external` al arrancar de la SD: hecho (sección 12), probado en placa el
  2026-11-17; PR #6 fusionada por error en `main`, revertida (PR #7) y fusionada
  en `routex-apps` (PR #8, `e041872`; sección 12); FIP a mano con el BL31 de GCC 9.
- Criterio de "sano" para `mark-good` (decisión 9): sección 13, probado en placa (marcado y vuelta atrás); fusionado (apps PR #36, meta-noxium PR #9 a `routex-apps`).
- Tiempo del watchdog en la serie: propuesta de 1 µF y `wdit = 60` (§16), aparcado hasta hablar con HW.
- Fase 3: `upgradefw` como envoltorio (R.159, R.85); claves de release en token; rootfs de solo
  lectura; por qué falla el BL31 compilado con GCC 13.

## 10. Apps dentro de la imagen (2026-11-13, probada en placa el 2026-11-17)

Rama **`routex-apps`** de meta-noxium (sale de `uboot-propio` `019164b`; `d0462ee` y **`d6f198e`**,
subida, sin PR por el BL31 de GCC 13). El clon de luna queda en esa rama. Compilan
`routex-image(-dev)` y `routex-bundle(-dev)` (build `20261113140925`, copias en FOX-PC-05
`Downloads\w5-apps`).

**Receta `routex-apps`: bitbake compila las apps** (decisión del usuario: "nivel 2"; la primera
versión, `d0462ee`, metía el tar del SDK con su `sha256` y quedó sustituida el mismo día):
- `SRC_URI = git://git@github.com/froca2/routex-rz-apps.git;protocol=ssh` (con `git@`, si no
  entra como `noxium`), `SRCREV` fijado (hoy `7a29a46`, `main` con la PR #35); `make build pack` con el Makefile de
  siempre: `PHOME=${WORKDIR}/phome` (enlace `phome/apps` → `S`), `SDK_SUBNAME=rzg2ul`,
  `SDKTARGETSYSROOT=${RECIPE_SYSROOT}`, `PARALLEL_MAKE = ""` (cada app hace `all: build pack`).
  `DEPENDS` = openssl, libpam, libxcrypt, uci, net-snmp; `RDEPENDS` salen solos (+ haserl).
  Sin cambios en `routex-rz-apps`.
- Paquete `routex-apps 0.1.0+git0+7a29a46654` (compilado sin `externalsrc` el 2026-11-17): el commit queda en el `.manifest` y el SBOM.
- Comparado con el tar del SDK: mismos ficheros, setuid de `console`/`console_at`, textos
  idénticos, binarios iguales salvo el build-id; ficheros sin escritura de grupo (umask 022).
- **Desarrollo** (aplicado en `local.conf`, ver abajo):
  `INHERIT += "externalsrc"` y `EXTERNALSRC:pn-routex-apps = "/home/noxium/sbox-apps"`: compila
  lo que haya en el clon de luna, con o sin commit. Para una release se quita y manda `SRCREV`.
- El SDK de la VM sigue para pruebas rápidas con la SD, con `tar -xpzf … -C /
  --exclude=./usr/local/parameters` (si no, pisa la configuración de `/data`); regenerarlo
  (`bitbake routex-image -c populate_sdk`) si cambian las bibliotecas de la imagen.

**Ficheros de otros paquetes**: comparado con el `.manifest` y el rootfs de `routex-image`, el tar
pisa 8: `etc/default/dropbear`, `etc/init.d/keepalived`, `etc/init.d/lighttpd`, `etc/inittab`,
`etc/lighttpd/lighttpd.conf`, `etc/pam.d/passwd`, `etc/profile`, `www/pages/index.html`. **Paquete
normal + capa encima**: van a `/usr/share/routex-apps/overlay` y `routex_apps_overlay`
(`ROOTFS_POSTPROCESS_COMMAND` de `routex-image.bb`) los copia al final. Así las apps están en el
`.manifest`, el SPDX y el cve-check (con solo el post-proceso quedarían fuera) sin `.bbappend` en 6
recetas de terceros. Si las apps traen otro fichero de otro paquete, `do_rootfs` falla con un
conflicto: añadirlo a `ROUTEX_APPS_CONFLICTS`. Directorios a 0755 (el tar sobre `/` dejaba `/`,
`/etc`, `/usr/bin` a 0775).

**Arranque**: `zinit` en S98 de rc2-rc5 (antes de `rauc-mark-good`, S99, para que el criterio de
"sano" pueda mirar las apps) y K09 en rc0/rc6. En los prototipos el usuario ponía el enlace a mano
cuando las apps arrancaban bien (comentado en `zinit/Makefile`); **no se conserva la opción de
arrancar sin `zinit`** (usuario, 2026-11-13): con A/B una ranura rota vuelve sola.

**`/usr/local/parameters` en `/data`** (necesario: sin `registry` ni `startup.xml`, `zinit` no
arranca y el TPS3851 corta): los valores por defecto del tar van en
`/usr/share/routex-apps/parameters`; `routex-parameters` (rcS S05, tras `routex-data`) los copia la
primera vez a `/data/parameters` y lo monta (bind) en `/usr/local/parameters`. Sin `/data`, se
quedan en la ranura con un aviso. Configuración, número de serie y MAC sobreviven a una
actualización. Ojo: el primer arranque lleva el `registry` de ejemplo (`LB2-XXX`,
`B4:37:D1:E0:00:00`) hasta `provision`. `factory.xml` y `oem.xml` también se copian una sola vez
(como hacía el `.nox`): decidido que así se queda (ver criterio del usuario abajo).

**Una versión** ([[project-versioning]]): `DISTRO_VERSION = "0.1.0"` en `routex.conf` (antes 1.0)
= `BUILD_VERSION` de `xom.mk` = versión del paquete RAUC. `SDK_VERSION = "1.0"` fijo para que el
SDK siga en `/opt/routex/1.0`.

**Criterio del usuario (2026-11-13): una actualización no modifica las configuraciones ni el
`registry`.** Por eso la versión del firmware **sale de la imagen**: `config` instala
`/etc/routex-version` (`BUILD_VERSION`) y `fw_sversion`/`fw_iversion` (`zlib/source/version`) la
leen en `zinit`, consola, `parameters` (export y comprobación de configuraciones) y `upgradefw`
(que ya no escribe el `registry`, solo deja el cambio en syslog). El `registry` queda solo con lo
del equipo (fabricante, serie, MAC, `hwid`/`swid`, `provisioned`), que escribe `provision`. **Fuera
la `k-version`** (usuario: con imagen única no tiene sentido): `BUILD_K_VERSION`, `registry_k_*`;
el formato `.nox` no cambia y sus campos de kernel se ignoran. Rama `version-imagen` de
`routex-rz-apps` (`75fe23f`), **fusionada con la PR #35** (`7a29a46`, 2026-11-17); meta-noxium
`b8fed5f`: `do_install` compara `/etc/routex-version` con `DISTRO_VERSION` y `routex-parameters`
ya no toca el `registry`. `SRCREV` subido a `7a29a46`: la receta compila desde GitHub sin
`externalsrc` (con un `SRCREV` anterior a la PR #35 falla por falta de `/etc/routex-version`).

**`externalsrc` aplicado en `local.conf` de luna** (usuario, 2026-11-13; copia en
`build/conf/local.conf.antes-externalsrc`): la imagen sale de la rama en que esté
`/home/noxium/sbox-apps`. Para una release, quitar las dos líneas.

**Configuraciones en las releases** (usuario, 2026-11-13): `factory.xml`, `oem.xml` y `startup.xml`
iguales: funcionalidad básica, acceso por Ethernet (probablemente modo switch, IP conocida), usuario
por defecto (el de la etiqueta) y poco más. En producción se entrega así (clientes difusos) o con una
`oem.xml` acordada con el cliente (`startup.xml` igual). Pulsador: pulso largo (> 5 s) recupera la
OEM; pulso extra largo (por definir) la factory. Se copian a `/data` una sola vez y la actualización
no las toca.

**Cambios de configuración que exija una release** (añadir, quitar o cambiar `option`,
`config` o `package`): **decidido el 2026-11-18, sección 14**. Propuesta inicial: (1) por defecto, apps tolerantes (lo que falta toma
el valor por defecto del código, lo que sobra se ignora), así añadir y quitar no necesitan migración;
(2) para renombrados o cambios de formato, migraciones en `parameters` **al cargar** un XML de una
versión anterior (el XML ya lleva la versión que lo generó, `ops.c`), en memoria: valen para
`startup.xml`, para `oem.xml`/`factory.xml` recuperadas con el pulsador y para una importada, sin
reescribirlas; `startup.xml` pasa al formato nuevo al guardar; (3) vuelta atrás: antes de guardar un
`startup.xml` de versión mayor, copia `startup.xml.<versión>`; una versión que encuentra un
`startup.xml` más nuevo carga esa copia o, si no hay, la OEM, y lo deja en el log.

**Prueba en placa** (build 20261113140925; hecha por el usuario el 2026-11-17, todo correcto): SD con el `.wic` (zinit, `/data/parameters`, red,
`/etc/routex-version` 0.1.0 y la misma en `status` de la consola, sin corte a los 14 min); desde la SD `rauc install` → eMMC B; sin SD, B con apps y
`/data/parameters` nuevo; cambiar algo de la configuración, `rauc install` → A y comprobar que
sigue.

**i.MX287** (usuario, 2026-11-13): su última release está en luna (`yocto-routex` y `sbox`) y no
condiciona al W5; la receta solo compila `rzg2ul`. Más adelante se decidirá si se deja de
fabricar en favor del W5 o se le pasa lo hecho para el W5.

## 11. El resto de lo persistente a `/data` (2026-11-17, probado en placa)

meta-noxium rama **`data-persistente`** (sale de `routex-apps` `38b20cb`), commit `e41aea1`,
**fusionada en `routex-apps`** con la PR #5 (`161a48c`, 2026-11-17; `routex-apps` sigue sin ir a `main`). Build 20261117122720 (las cuatro: imagen y paquete, dev y producción).

**Criterio**: a `/data` solo lo que es de cada equipo y **no se puede regenerar desde la
configuración**. Lo que las apps reescriben desde la configuración en cada arranque se queda
en la ranura (se pierde al cambiar de ranura y vuelve a salir igual). Inventario de
`routex-rz-apps` `main` `7a29a46` y del rootfs de `routex-image-dev`:

| Ruta | Qué es | Decisión |
|---|---|---|
| `/etc/dropbear` | claves de host SSH (las genera `/etc/init.d/dropbear` si faltan) | `/data/dropbear` |
| `/etc/ssl/private` | `lighttpd.pem`, autofirmado, lo genera el init de lighttpd de las apps si falta | `/data/ssl-private` |
| `/var/lib/dhcpcd` | DUID, secreto y leases de dhcpcd (dueño `dhcpcd`, uid dinámico 999): un DUID nuevo = prefijo delegado nuevo | `/data/dhcpcd` |
| `/var/lib/urandom` | semilla de urandom (rcS S38, rc0/6 S38) | `/data/urandom` |
| `/etc/timestamp` | hora al apagar (`save-rtc.sh` rc0/6 S25; `bootmisc.sh` la recupera): sin RTC, sin esto la hora volvía a la de la ranura | `/data/timestamp` |
| `/usr/local/nox` | log guardado (`sys.log`, `pwfail`), `iccids`, `ft12` (lo crea `zinit`) | `/data/nox` |
| `/usr/local/parameters` | configuración y `registry` | ya en `/data/parameters` (sección 10) |
| `/home/root/.ssh` | `authorized_keys` (`init_sshd`, `users.c`) y `remote_privkey` (`remote.c`): salen de la configuración | en la ranura |
| `/etc/swanctl/x509*`, `private` | certificados y claves de IPsec: `ipsec.c` los escribe desde la configuración | en la ranura |
| `/etc/rsyslog.d/*.pem` | certificados de syslog TLS: desde la configuración | en la ranura |
| `/etc/passwd`, `shadow`, `/etc/config`, `/etc/frr`... | cuentas en UCI y ficheros generados | en la ranura |
| `/var/lib/net-snmp` | `zinit` lo borra al arrancar snmpd | en la ranura |
| leases de dnsmasq | en `/tmp/dnsmasq.leases` | volátil, como ahora |
| `/usr/local/files` | ficheros fijos de las apps | en la imagen |

**Cómo**: `routex-data` (rcS S04), después de montar `/data`, monta (bind) cada ruta de su
lista `PERSIST` desde `/data/<nombre>`. La primera vez copia lo que haya en la ranura (`cp -a`; si
el equipo viene de una imagen anterior se conservan sus claves; si es la primera instalación,
las generan los servicios y quedan ya en `/data`). En cada arranque ajusta el propietario al de la
ranura (`chown -R` si difiere: los uid dinámicos pueden cambiar entre releases). Sin `/data`, todo
se queda en la ranura con un aviso. `/usr/local/parameters` sigue en `routex-parameters` (S05,
tiene su semilla). Al apagar, `umountfs` (S40) desmonta después de `save-rtc.sh` (S25) y
`urandom` (S38).

**Ojo**: la primera actualización desde una imagen sin esto (p. ej. A con el build 20261113140925 →
B) copia lo de **B**, así que las claves de host de A se pierden esa vez. No hay equipos en campo
con el A/B, así que no se migra.

**Prueba en placa propuesta** (`Downloads\w5-apps`, build 20261117122720): SD con el `.wic`;
`grep -E "/data|/etc/dropbear|ssl/private|dhcpcd|urandom|timestamp|local/nox" /proc/mounts` (seis
binds más `/data` y `/usr/local/parameters`); desde la SD `rauc install` → eMMC B; sin SD (u-boot
sigue `BOOT_ORDER=B A`), B. **La SD y la eMMC tienen cada una su `/data`** (p3 de cada disco), así
que la comparación se hace entre ranuras de la eMMC: en B anotar la huella de la clave de host
(`dropbearkey -y -f /etc/dropbear/dropbear_rsa_host_key | tail -1`), `md5sum
/etc/ssl/private/lighttpd.pem` y `/var/lib/dhcpcd/duid`; `rauc install` desde B → A, arrancar A y
comparar, y que `/usr/local/nox/log` sigue; `reboot` y comprobar que la hora no retrocede
(`/etc/timestamp`).

**Hallazgos de la prueba (2026-11-17)**: desde la SD, u-boot arranca la partición del
primer `BOOT_ORDER` **de la SD** y pasa ese `rauc.slot`; con `BOOT_ORDER=B A` arrancó la p2 de la
SD como B y `rauc install` escribió la **eMMC A** (no B). Además RAUC guarda el estado en el
`/data` **del disco arrancado**: instalado desde la SD, el `central.raucs` de la eMMC no se entera
(`rauc status` en la eMMC seguía con el build viejo en A). Las dos cosas se arreglan con el
pendiente de `rauc.external` al arrancar de la SD. Mientras, mirar `BOOT_ORDER` antes de instalar
desde la SD, y `rauc status mark-active rootfs.0|rootfs.1` para elegir ranura sin reinstalar. A
con 20261117122720: seis binds; huella de host y `lighttpd.pem` anotados; sin `duid` (dhcpcd no
lo crea hasta que pide dirección). `rauc install` A → B y arranque de B sin SD: **misma huella
de host (`uin8nsU9…`) y mismo `lighttpd.pem` que en A**; la hora no retrocede (`/etc/timestamp`
13:01:30 UTC, `date` 13:01:55 UTC). `/usr/local/nox/log` vacío en las dos (sin nada que
comparar) y DUID sin probar.

## 12. Instalar en la eMMC desde la SD: `rauc.external` (2026-11-17, probado en placa)

meta-noxium rama **`rauc-external`** (sale de `routex-apps` `161a48c`), commit `993831a`. Build
20261117132834. **2026-11-17: la PR #6 (`rauc-external`) se fusionó por error en `main` (`1405f26`)** en vez de en `routex-apps`, y metió en `main` toda la cadena `uboot-propio` → `routex-apps` → `data-persistente` → `rauc-external` (con el BL31 de GCC 13 que falla). Se deshace con la rama **`revertir-pr6`** (`e1f41c5`, `git revert -m 1 1405f26`; deja `main` idéntica a `40aa69b`), fusionada en `main` con la PR #7 (`5663451`); y `rauc-external` fusionada en `routex-apps` con la PR #8 (`e041872`). **Ojo al fusionar `routex-apps` en `main` más adelante**: git da esos commits por fusionados, así que antes hay que revertir el revert (`git revert e1f41c5`), si no, faltarán.

**Problema** (sección 11, hallazgos): desde la SD, u-boot usaba el `BOOT_ORDER` y los contadores
de la eMMC para elegir partición **de la SD** (y los descontaba y guardaba), y pasaba `rauc.slot`;
RAUC escribía la ranura de la eMMC "contraria" a esa, y guardaba su estado en el `/data` de la SD.

**Ahora** (la SD es el medio de instalación y rescate, sin A/B):
- **u-boot, parche `0003`**: con tarjeta, `slot_sel` arranca siempre la p1 de la SD con
  `rauc.external` y no toca `BOOT_*` ni hace `saveenv`. Sin tarjeta, `slot_sel_ab` (lo de antes) y
  `rauc.slot=A|B`.
- **RAUC con `rauc.external`** (leído en las fuentes de 1.15.2, `context.c` e `install.c`): todas
  las ranuras inactivas; elige la de estado `failed` o sin fecha de instalación y, si no, **la de
  instalación más antigua** según su fichero de estado; luego la pone primera en `BOOT_ORDER` con 3
  intentos. `rauc.external` gana a `rauc.slot`. No hay opción para elegir la ranura; si hace falta
  otra, `rauc status mark-active rootfs.0|rootfs.1` después.
- **`routex-data`**: con `rauc.external` monta la `data` de la eMMC (`mmcblk0p3`) en
  `/mnt/emmc-data` y su `rauc/` sobre `/data/rauc`, para que RAUC decida y apunte con el estado
  de la eMMC. Si la eMMC no tiene `data` (equipo virgen: la primera vez se graba con `dd` del
  `.wic`, RAUC no crea particiones), avisa y usa el de la SD.
- Ojo: desde la SD se sobrescribe la ranura instalada hace más tiempo, que puede ser la que está
  arrancando (si la otra se instaló después y falló). Para rescate vale.

**FIP**: la receta compila el BL31 con GCC 13, que falla; el FIP para la placa se hace a mano con
el BL31 de GCC 9 y el u-boot nuevo: `fiptool create --align 16 --soc-fw gcc9-bl31/bl31.bin --nt-fw
u-boot-routex-w5.bin` (fiptool-native 2.10.4; `fiptool update` dejaba el BL33 sin alinear) y
`objcopy … --adjust-vma=0x0000 --srec-forceS3`. En luna
`/home/noxium/w5-bootloader/fip-bl31gcc9-rauc-external.{bin,srec}` y copia en FOX-PC-05
`Downloads\w5-apps`. **El entorno guardado tiene los guiones viejos** (`slot_sel`, `slot_boot`):
tras grabar el FIP, `env default -a; saveenv` (deja `BOOT_ORDER=A B` y 3/3). La lista blanca del
entorno (sección 3) lo evitaría.

**Prueba en placa propuesta**: FIP en `1D200`; sin SD, `env default -a; saveenv; reset` → eMMC A.
Con la SD grabada con el `.wic` nuevo: `cat /proc/cmdline` (`rauc.external`, `mmcblk1p1`),
`fw_printenv BOOT_ORDER BOOT_A_LEFT BOOT_B_LEFT` igual antes y después de dos arranques de la SD,
`grep /data/rauc /proc/mounts` (`mmcblk0p3`), `rauc status` (`Booted from: external`, las
fechas de la eMMC); `rauc install` desde la SD: el log dice qué ranura (la de instalación más
antigua) y `BOOT_ORDER` la pone primera; sin SD arranca esa.

**Prueba en placa (2026-11-17)**: hecha según el plan anterior, todo correcto. Desde la SD,
`Detected explicit external boot`, contadores de la eMMC sin tocar, estado de RAUC de la eMMC;
`rauc install` escribió la ranura de la eMMC de instalación más antigua, la puso primera en
`BOOT_ORDER` y sin SD arrancó esa. `rauc install` sin argumentos no instala nada (pide la ruta
del bundle): copiar el `.raucb` a `/data` de la SD y pasarlo.

## 13. Criterio de "sano" para `mark-good` (decisión 9; probado en placa el 2026-11-17/18 y fusionado)

Apps: rama `mark-good-sano` (`8328051`) **fusionada en `main` con la PR #36 (`9cd97f0`)**.
meta-noxium: rama **`mark-good-sano`** (sale de `routex-apps` `e041872`): `322a7ef` y `5d9f87b`
(SRCREV de las apps a `9cd97f0`, `branch=main`), **fusionada en `routex-apps` con la PR #9 (`69a3529`)**. Build 20261117160500 (copia en FOX-PC-05 `Downloads\w5-apps`).

**Problema**: `rauc-mark-good` iba en S99, justo después de lanzar `zinit` (S98, en segundo plano):
una ranura con las apps rotas quedaba marcada buena y no volvía sola a la otra. Ejemplos: `zinit`
sale si falla `netmng network start` o `parameters init`, o un daemon cae en bucle y `zinit`
reinicia (6 min con fallos, `TIME_FAIL_CRITIC_SEC`, o 10 rearranques, `MAX_PROC_RESTARTS`).

**Criterio**: **10 min seguidos sin daemons caídos** según la vigilancia de `zinit`
(`TIME_HEALTHY_SEC`; mira cada 20 s, tras `daems_vigia`). Entonces `zinit` llama una vez por
arranque a `/etc/init.d/rauc-mark-good start` (que sigue mirando que `root=` sea la eMMC y
`/data/rauc/no-mark-good`). 10 min es más que los 6 de `TIME_FAIL_CRITIC_SEC`, así que una ranura
que `zinit` va a reiniciar por fallos no llega a marcarse; si `zinit` no arranca o se cuelga, nadie
refresca el TPS3851 y la reinicia. Cada reinicio gasta un intento y al tercero u-boot vuelve a la
otra ranura. `rauc-mark-good` queda sin enlace de arranque (`INITSCRIPT_PARAMS` solo con K20).

**Descartado**: exigir WAN o alcanzar el servidor de gestión. Una ranura sin marcar no vuelve
atrás por sí sola, pero sí con tres reinicios (cortes de luz, reset desde el NMS) durante una
caída de cobertura, y volvería en silencio al firmware viejo por un problema que no es suyo.

**Prueba en placa propuesta**: instalar el bundle; tras el reinicio, `fw_printenv` con la ranura
nueva a 2 intentos; antes de 10 min sigue a 2; a los 10 min el syslog dice `marking A/B slot as
good` y `BOOT_x_LEFT` vuelve a 3. Vuelta atrás: parar un daemon a propósito no vale (zinit lo
rearranca); para probarla, dejar `/data/rauc/no-mark-good` y tres reinicios, como en la fase 2.

**Prueba en placa (2026-11-17)**: el marcado sale bien (2 intentos antes de 10 min, a los 10 min
`marking A/B slot as good` y 3 intentos). **Falta la vuelta atrás**, prevista así (opción B, prueba
el criterio y no solo el mecanismo): reinstalar el bundle desde X; en Y, antes de 10 min,
`mv /usr/bin/zcrond /usr/bin/zcrond.off; killall zcrond`. `zinit` lo rearranca cada 20 s y a los 10
rearranques (3-4 min) reinicia sin marcar; Y se reinicia sola en cada arranque hasta agotar los
intentos y u-boot vuelve a X (`cat /proc/cmdline`, Y a 0, X se marca a los 10 min). Opción A, la de
`no-mark-good`: borrar el fichero al volver a X antes de 10 min, que `/data` es común.

**Vuelta atrás probada (2026-11-18)** con la opción B (X = B, Y = A): A con `zcrond` quitado se
reinició sola hasta agotar los intentos y u-boot volvió a B: `root=/dev/mmcblk0p2 rauc.slot=B`,
`BOOT_A_LEFT=0`, `BOOT_B_LEFT=3` (B marcada por `zinit`), `rauc status`: B `good`, A `bad`.

## 14. Migración de la configuración y scripts de corrección (decidido 2026-11-18)

**Cómo es hoy** (`parameters`): en cada arranque `parameters init` importa `startup.xml` a
`/etc/config` (si falla, `oem.xml` y luego `factory.xml`); lo que persiste es `startup.xml` en
`/data`. Todo XML exportado lleva `xml_file_info` → `device_fw_version` (nadie lo lee). Un `.nox`
de configuración (fichero o remoto) se cifra con `version_min = version_max = fw` y `meta_cb` exige
`major.minor.patch` igual: **una copia de 0.1.0 no se restaura en 0.1.1**.

**Migración (decidido)**, todo en `parameters` (apps):
1. **Apps tolerantes por norma**: lo que falta toma el valor por defecto del código y lo que sobra
   se ignora; añadir o quitar opciones no necesita migración. No reutilizar un nombre con otro
   significado.
2. **Renombrados y cambios de formato: migraciones al cargar**. `xml_import` lee
   `device_fw_version` y aplica una tabla de pasos por versión (renombrar, quitar o convertir con
   una función) al escribir cada paquete, con aviso en el log. Vale para `startup.xml`, OEM/factory
   del pulsador e importaciones; `startup.xml` no se reescribe (pasa al formato nuevo al guardar).
   Mejor que el `post-install` de RAUC, que solo arreglaría `startup.xml` y reescribiéndolo.
3. **Copias `.nox` de releases anteriores**: se aceptan si su versión es ≤ la del firmware (y pasan
   por las migraciones); una más nueva se rechaza.
4. **Vuelta atrás A/B**: antes de guardar `startup.xml` con una versión mayor que la del que hay, se
   copia el antiguo a `startup.xml.<versión>`. Una release que encuentra un `startup.xml` más nuevo
   carga la copia más reciente con versión ≤ la suya; si no hay, carga el nuevo con aviso (la OEM
   podría dejar el equipo sin acceso remoto). La vuelta atrás automática pasa en los 10 primeros
   minutos, casi siempre sin haber guardado.

El `post-install` de RAUC queda para lo que esté fuera de `parameters` (cambios en `/data`).

**Implementación** (2026-11-18): apps rama **`migracion-config`** (`e129006` y `2f2fc1d`, log de las
conversiones) **fusionada en `main` con la PR #37 (`d4a95b5`)**; meta-noxium rama `srcrev-migracion`
(`b35f197`, SRCREV a `d4a95b5`) fusionada en `routex-apps` (PR #10, `6c243f4`). Además, apps PR #38
(`30f1e69`): `parameters oem`, `factory` y `manufacturer` hacían `&&` entre copiar a `startup` y a
`running` y la segunda no se ejecutaba nunca; ahora `||` (probado en placa). SRCREV en `routex-apps` de
meta-noxium con la rama `srcrev-oem-factory` (`0b96cd9`, fusionada).
`parameters/source/migrate.c`: `xml_fw_version`, tabla `mig_steps` (versión, package, tipo de
sección o cualquiera, option, nombre nuevo, función de conversión; vacía), `mig_begin`/
`mig_option`/`mig_end` llamados desde `xml_import`, `startup_backup` (en `dst_src_cmd` cuando el
destino es `startup`) y `startup_for_fw` (en `parameters init`). `meta_cb` acepta `.nox` con
`version_max` ≤ firmware. Compila en la VM (había que recompilar `zlib`, vieja desde la PR #35).
Prueba: `parameters-test` (con tres pasos de prueba para un package `xml_test`, no en la rama) y
`prueba-migracion.sh` en FOX-PC-05 `Downloads\w5-apps`; deja `startup.xml` como estaba. Sin
probar: restaurar un `.nox` de una release anterior (no hay ninguna).
**Probado en placa (2026-11-18)**, todo correcto: migración de un `startup.xml` 0.0.9 (renombrar,
quitar y convertir) sin reescribirlo; al guardar, copia `startup.xml.0.0.9` y `startup.xml` a 0.1.0;
con `startup.xml` de 0.2.0 carga la copia (y la migra), sin copia carga el de 0.2.0 con aviso; `.nox`
de la misma versión se exporta e importa.

**Scripts de corrección (decidido, para la fase 3 con `upgradefw`)**: el equivalente seguro de los
`script_pre/post.sh` del `.nox` (caso real: un lote con el número de serie mal). Paquete con script y
metadatos **firmado** con la misma CA que las releases pero con su propio certificado de firma
(revocable aparte), comprobado en el equipo contra `/etc/rauc/ca.cert.pem`; sin la clave AES común.
Metadatos: `compatible`, rango de versiones, **lista opcional de números de serie** e identificador
único (se apunta en `/data` y no se repite). Entra por `upgradefw` (web, consola, SNMP, NMS), corre
una vez como root y deja identificador, resultado y salida en el historial de actualizaciones
(R.159). Toca `/data` (`registry`, configuración, claves), no las ranuras. Por mirar: si RAUC
1.15.2 admite un bundle solo con hook y sin imagen; si no, formato propio con `openssl cms -verify`.

## 15. Lista blanca del entorno de u-boot (2026-11-18, probada en placa el 2026-11-19)

meta-noxium rama **`uboot-env-lista-blanca`** (sale de `routex-apps` `652edaa`), commit `3eeefcf`,
**fusionada en `routex-apps` con la PR #12 (`0a6785f`)**. El clon de luna vuelve a `routex-apps`.

**Qué hace** (parche `0004-routex-w5-lista-blanca-del-entorno.patch` del `u-boot_2024.07.bbappend`):
- `CONFIG_ENV_WRITEABLE_LIST=y` en `routex-w5_defconfig` (selecciona `ENV_APPEND`) y
  `CFG_ENV_FLAGS_LIST_STATIC "BOOT_ORDER:sw,BOOT_A_LEFT:dw,BOOT_B_LEFT:dw"` en
  `include/configs/routex-w5.h`. Ojo: `ENV_FLAGS_LIST_STATIC` **no es opción de Kconfig**, es un
  `#define` de la cabecera de la placa (como `iot2050.h`).
- `BOOT_ORDER=A B`, `BOOT_A_LEFT=3` y `BOOT_B_LEFT=3` pasan al entorno por defecto: con
  `ENV_APPEND`, `himport_r` nunca vacía la tabla, así que `env default -a` **no borra** las
  variables que no estén en el entorno por defecto (sin esto, no repondría los contadores).
- El entorno ya era redundante (`SYS_REDUNDAND_ENVIRONMENT`, `mmcblk0boot1` en 0 y `0x10000`,
  como `/etc/fw_env.config`).

**Cómo funciona** (leído en las fuentes de 2024.07: `env/env.c`, `env/flags.c`, `lib/hashtable.c`):
- `env_load` carga primero el entorno por defecto compilado (`H_DEFAULT`, todo vale) y luego el
  guardado de la eMMC con `H_EXTERNAL`: `env_flags_validate` rechaza cualquier variable sin la
  marca `w`, exista o no, y se queda la del compilado. Si el guardado tiene CRC malo, queda el
  por defecto.
- La marca `w` solo frena lo importado (`H_EXTERNAL`). En tiempo de ejecución `setenv` vale para
  todo: los `setenv` de `bootdev`, `bootpart`, `bootslot`, `rauc_arg`, `bootargs` y
  `kernel_comp_size` de `dev_sel`/`slot_sel`/`slot_sel_ab`/`slot_boot` siguen funcionando, y en
  la variante de desarrollo se puede cambiar `bootargs` a mano en la consola para ese arranque.
- `saveenv` guarda todas las variables (las auxiliares también); al arrancar se ignoran. Los
  contadores son decimales (`d`): `setexpr` los escribe en hexadecimal sin `0x`, que con 0-3 es
  lo mismo; un valor que no sea número se rechaza y queda el 3 por defecto.
- La lista `.flags` guardada en el entorno no se usa (con la lista blanca solo vale la estática).
- **Linux**: `libubootenv` no conoce la lista estática (solo `.flags`, que no está), así que
  `fw_setenv` escribe cualquier variable; u-boot solo hará caso de `BOOT_*`. RAUC (`fw_setenv`
  de `BOOT_ORDER`/`BOOT_x_LEFT`) sigue igual. `fw_printenv` puede enseñar valores guardados que
  u-boot ignora.
- Consecuencia buena: al grabar un FIP nuevo, el entorno guardado ya no arrastra los guiones
  viejos (`slot_sel`...); `env default -a; saveenv` solo hace falta para reponer contadores.

**Compilado** (`bitbake u-boot`, build del 2026-11-18): en el binario están la lista y los
valores por defecto (`u-boot-initial-env-routex-w5`). **FIP a mano** con el BL31 de GCC 9 (§12):
en luna `/home/noxium/w5-bootloader/fip-bl31gcc9-lista-blanca.{bin,srec}` (u-boot en
`u-boot-routex-w5-lista-blanca.bin`), copia en FOX-PC-05 `Downloads\w5-apps`; sha256 del `.srec`
`2dafbda4…4224bcd`.

**Prueba en placa propuesta** (consola de desarrollo):
1. Grabar el `.srec` en `1D200` (`XLS2` → `1D200` → `00000`, o `sf update` desde u-boot).
   Primer arranque sin SD: debe arrancar con el entorno viejo sin `env default -a` (los guiones
   salen del compilado). Luego `env default -a; saveenv`.
2. **Ignora lo no permitido**: en u-boot `setenv bootdelay 10; setenv bootargs console=xxx;
   setenv bootcmd echo PWNED; setenv BOOT_ORDER "B A"; saveenv; reset`. Tiene que arrancar B
   (lo de `BOOT_ORDER` sí vale), con `bootdelay` 2 y el `bootcmd` de siempre; en Linux
   `cat /proc/cmdline` sin `console=xxx`. En u-boot `printenv bootdelay bootcmd` dan el valor
   compilado aunque `fw_printenv` en Linux enseñe los guardados.
3. Lo mismo desde Linux: `fw_setenv bootdelay 7; fw_setenv bootargs foo; reboot` → ignorados.
4. **A/B**: `fw_setenv BOOT_ORDER "A B"; reboot` → A; contador a 2 hasta el `mark-good` (10 min)
   y luego 3. `fw_setenv BOOT_A_LEFT 0; reboot` → B. `fw_setenv BOOT_A_LEFT xx` → se ignora (3).
5. **RAUC**: `rauc install` de un bundle → `BOOT_ORDER` con la otra primero, arranca esa y se
   marca a los 10 min. Desde la SD (`rauc.external`), los contadores de la eMMC sin tocar.
6. `env default -a; saveenv` repone `BOOT_ORDER=A B` y 3/3.

**Prueba en placa (2026-11-19)**: hecha según el plan anterior, todo correcto. `fw_setenv BOOT_A_LEFT
xx` deja `xx` en `fw_printenv` (libubootenv no filtra); al reiniciar, u-boot lo rechaza (tipo `d`), usa el
3 por defecto, arranca A y guarda 2. `rauc install` y la vuelta a `A B`/3/3 con `env default -a; saveenv`
también bien.

## 16. Tiempo del watchdog externo TPS3851 en la serie (2026-11-19, aparcado)

R.85, R.159. **Aparcado hasta que el usuario hable con desarrollo HW** (revisión de la placa para
la serie pendiente). Borrador de la sesión en la carpeta de notas compartidas
(`watchdog-tps3851.md`).

**Hoja de datos (TI SBVS300B, jun. 2025)**:
- `TPS3851G30E`: G = umbral -4 %, 30 = 3,0 V, **E = temporización extendida**. No hay SET0: solo
  **SET1** (a GND deshabilita el watchdog; se puede cambiar en marcha) y **CWD**.
- CWD sin conectar: 1,6 s; 10 kΩ a VDD: 200 ms; con condensador (E):
  **tWD = 77,4 ms/nF · C + 55 ms, ±9,5 %**. TI lo prueba de 100 pF a **1 µF (unos 77 s)**.
- **No hay tiempo de arranque distinto**: el watchdog cuenta desde que se suelta `RESET` (200 ms
  tras VDD bueno). Todo el arranque hasta el primer refresco tiene que caber en un tWD.
- WDI por **flanco de bajada** (zinit cambia cada 2 s: una bajada cada 4 s). WDO baja 200 ms.
  WDI no debe quedar al aire (sube el consumo).

**Prototipos (usuario)**: CWD = **14,1 µF** → 18,2 min por fórmula; **14 min medidos** (C real
~-23 %). Con tolerancias, entre unos 13 y 24 min: una ranura rota puede tardar más de una hora en
volver (3 intentos). SET1 a pull-up. Fuera del rango garantizado por TI.

**Apps (`main` `30f1e69`)**:
- W5 = `SYSI_HWID_4S_0C_0`, `.wdit = 510` (8,5 min) aunque el prototipo es de 14 min: seguro (el
  `halt` llega antes que el corte) pero desajustado. Regla: **`wdit` ≤ tWD mínimo real**.
- El primer flanco en WDI sale al **final de `z_init`** (bucle `z_pro`), tras `parameters init`
  (con la migración del §14 tras una actualización), `netmng auth/network/routing` y el arranque
  de daemons, que solo en esperas fijas suma 25 s (`snmpd` 10 s, `zmibs` 15 s). El pin ya está
  configurado antes (`zinit_gpio_init`, antes de `parameters init`).
- `TIME_NOWDI_HALT_SEC` (30) está en `zinit.c` y no se usa (`sys_reset` lleva el 30 a mano).

**Propuesta (preferencia del usuario: un solo tiempo, que cubre también cuelgues de u-boot y del
kernel)**:
- **1 µF** en CWD (X7R; no hay C0G de ese valor): 77 s típicos, **unos 55-105 s** con
  tolerancias y temperatura. Una ranura rota vuelve en unos 5-6 min.
- **`wdit = 60`** para el W5: `sys_reset` hace el `halt` en el acto y el corte llega 55-105 s
  después.
- **Refresco temprano en `zinit`** (apps, rama y PR): cambiar WDI cada 2 s desde
  `zinit_gpio_init`, durante `z_init`, con un tope (p. ej. 5 min) para que un `zinit` colgado en
  `z_init` no lo alimente siempre. Así los 60 s solo cubren u-boot + kernel + rcS. Sin esto, un
  arranque que pase de ~55 s se reinicia siempre y acaba en la otra ranura sin motivo.
- **Hardware de la serie**: puente (regleta) en SET1 para deshabilitarlo (ya pedido a HW;
  necesario en fábrica, consola de u-boot y desarrollo) y resistencia en WDI a GND o VDD. En la
  misma revisión puede ir el GPIO al `MR` del TPS3840 (reset hardware ordenado, sin decidir).
- `parameters init` fallido: hoy espera 5 min y reinicia; con el refresco temprano y su tope,
  igual.
- Descartada por el usuario (alternativa B): tiempo corto con `gpio-wdt` (`always-running`,
  `watchdog.open_timeout`) en el kernel, `wdt-gpio` en u-boot y `zinit` por `/dev/watchdog`.

**Falta medir en placa** (encendido → primer flanco en WDI; mejor con osciloscopio en WDI): primer
arranque tras grabar, primer arranque tras `rauc install` y desde la SD. Por software:
`dmesg | grep -m1 "Run /sbin/init"` y el arranque de `zinit`/`zmibs` con
`awk '{print $22/100}' /proc/$(pidof zmibs)/stat`, más u-boot cronometrado hasta `Starting kernel`.

## 17. Fase 3: `upgradefw` como envoltorio de RAUC (2026-11-19/20, ramas `upgradefw-rauc`)

R.85, R.159; Anexo I parte I c y f. **Sin PR todavía** en ninguno de los dos repos. Estado
reconstruido el 2026-11-26 desde los commits (no se apuntó en su día).

**Ramas**:
- apps `upgradefw-rauc` (sale de `main` `30f1e69`): `5f27b8d` (envoltorio, historial,
  correcciones), `18b189c` (`mkfix` sin claves vacías en `[meta.routex]`), `98b8691` (usuario de
  `remote` validado, CVE-2026-106583), `7b23531` (`remote` sin shell), `e751e5f` (`PATH` propio:
  desde la web `rauc` no encontraba `resize2fs`). PR contra `main`.
- meta-noxium `upgradefw-rauc` (sale de `routex-apps` `0a6785f`): `7e7780f` (`kind=release` en
  `[meta.routex]` del bundle y `openssh-ssh` en `packagegroup-nox-apps`) y `92de707` (estado de
  los CVE del cliente ssh). PR contra **`routex-apps`**, no `main`. Tras fusionar la de apps,
  subir el `SRCREV` de `routex-apps` (sigue en `30f1e69`; hoy la imagen sale de `externalsrc`).

**Qué hace `upgradefw`** (`upgradefw/source/main.c`, reescrito):
- Solo bundles `.raucb` firmados (`.nox` rechazado con mensaje). `rauc info` (firma, compatible,
  metadatos) y después `rauc install` de una copia en `/data/upgrade/bundle.raucb` (root, 0600).
  Cerrojo `flock` en `/run/upgradefw.lock`. Opciones `-o` origen, `-u` usuario, `-x` solo
  correcciones.
- **Release** (con imágenes, `kind=release` o sin `kind`): instala en la otra ranura, apunta
  `/data/upgrade/pending` y reinicia a los 5 s.
- **Corrección** (sin imágenes, `kind=fix`, `[handler]` con `fix.sh`): `id` único (se apunta en
  `fixes.done` **antes** de ejecutar: no se repite aunque falle), `fw-min`/`fw-max`, `serials`,
  `reboot`. Salida en `/data/upgrade/fix-<id>.log`. Firmada con un certificado con
  `corrections` en el Subject, hijo de la misma CA; ese certificado no vale para releases ni el
  de releases para correcciones. Se fabrican con `fotas/fix/mkfix.sh` (ejemplo `fix-ejemplo.sh`).
- **Historial (R.159)** en syslog y `/data/upgrade/history` (64 KiB, rota a la mitad): install,
  fix, download, `boot` (primer arranque de la nueva o `rollback`) y `complete` (marcada buena).
  `zinit` llama a `upgradefw boot` en `z_init` y a `upgradefw marked` tras `rauc-mark-good`.
  `upgradefw history`; marca "(time not synced)" sin NTP ni hora de red.
- **Orígenes**: consola `upgrade remote [<fichero>]`, `upgrade zmodem` (solo correcciones, `-x`) y
  `upgrade history`; web (subida hasta 128 MiB a `/data/upgrade/in`, `.raucb`, historial al pie);
  SNMP (la orden ya no bloquea al agente: `proc_delayed_work`).
- **`remote`**: sftp con el cliente de OpenSSH (`/usr/bin/ssh.openssh`; el `ssh` de dropbear
  ignora `-o`), `StrictHostKeyChecking=yes` y la clave de host comprobada por su huella SHA256
  (`remote.hostkey`, obligatoria para sftp; `KnownHostsCommand` con
  `/usr/libexec/routex/remote-knownhost`). Todo sin shell (`execv`), contraseña de sftp por
  `SSHPASS`. Usuario de hasta 63 caracteres `[A-Za-z0-9._-]` sin `-` delante (consola, web y
  configuración).

**Compilado**: build del 2026-11-20 15:06 (`20261120140601`, con `externalsrc` sobre el clon de
luna en `e751e5f`), sin avisos en `do_compile`. La imagen lleva `openssh-ssh`, `-sftp`, `-scp` y
`-sftp-server` 9.6p1, sin `sshd` ni `ssh-keygen`; CVE de openssh en `project_cra_sbom.md`.

**En placa** (plan completo, pasos 0 a 6, en las notas compartidas de FOX-PC-05:
`side-session-notes/local_30bee77a-…/fase3-prueba-en-placa.md`; bundles de prueba en luna
`/home/noxium/rauc-pruebas/fase3`, certificado de correcciones de desarrollo
`/home/noxium/rauc-claves-dev/dev-corr-1.*`), con el build `20261120140601`:
- **Paso 0 OK** (2026-11-20): eMMC con la imagen dev nueva, `/data/upgrade` y `/data/upgrade/in`
  en 0700, `ssh` de OpenSSH, historial vacío.
- **Paso 1 OK** (2026-11-20, tras `e751e5f`): release por la web, reinicio, arranque de la otra
  ranura e historial `install` → `boot` → `complete`.
- **Paso 2 (SFTP con huella) a medias**: se empezó a montar el servidor SFTP. El plan usa luna
  (`10.133.7.77`, huella ED25519 `SHA256:lDrwXWp/2JNW5B6ACS42TlCzvPcIfSTF3OHQmPSpRkk`); en luna no
  hay todavía usuario propio para SFTP (2026-11-26). **Decidido (usuario, 2026-11-26)**: el servidor será una VM Ubuntu 24.04 en FOX-PC-05
  (adaptador puente a la red de la placa), usuario `rtxsftp` enjaulado en `/srv/sftp-routex` con
  `internal-sftp` (`/etc/ssh/sshd_config.d/91-rtxsftp.conf`), bundle en `/fase3/`; la huella será
  la de la VM, no la de luna. FileZilla Server descartado para SFTP (solo FTP/FTPS).
  **Red (2026-11-27)**: con el adaptador en puente, el W5 contestaba a la VM pero las tramas
  unicast hacia la MAC de la VM no llegaban a la Intel I219-LM del PC (la difusión sí; capturas
  en el PC y `tcpdump -eni lan3` en el W5): la tarjeta no entra en promiscuo
  (`PromiscuousMode: False`, controlador 12.19.2.56). No es cosa del W5. Solución: VM
  `boxserver` en **NAT** con `192.168.3.33:2222 → 22` (regla `sftp`; ya tenía `ntp-server` y
  `ssh` 22223) y DHCP en la Ubuntu. Huella ED25519 de la VM
  `SHA256:ngGLMWmXGVjjxp0nsAKgxgadWEN+Q3bsYsUB/ZpPiRM`. En `remote`: `address 192.168.3.33`,
  `port 2222`, `username rtxsftp`, `filename /fase3/routex-bundle-dev-routex-w5.raucb`.
- **Paso 2, resultados (2026-11-27)**:
  - `upgrade remote` con huella correcta y **contraseña** (`Accepted password` en `auth.log`
    de la VM, aunque `info` enseñe `Key ****`: sin fichero `remote_privkey`): descarga,
    `rauc install` B → A, reinicio; historial `install OK origin=console user=froca slot=A` y
    `boot OK` y, a los 10 min, `complete OK`, con `(time not synced)`. **OK.**
  - Huella cambiada en un carácter: `Host key verification failed` y `ERROR`. **OK.** Detalle:
    `remote_download_do` reintenta 2 veces aunque el fallo sea de la clave de host (inútil).
  - Huella vacía: `remote server host key fingerprint not configured (remote hostkey)` y
    `ERROR`. **OK.**
  - Contraseña `a'b"c;d$e` (la del servidor): baja el bundle. **OK.**
  - Consola: `username -x`, `username a;b` y `username "a;b"` rechazados ("Incorrect
    parameter(s)"). **OK.**
  - Web System > Remote con sftp y sin huella: "Settings not saved" y "Remote Host key
    fingerprint: mandatory for sftp". **OK.**
  - `save running remote` con nombre con espacios (`/fase3/pruena con espacios.nox`): `put`
    entre comillas y fichero subido con ese nombre. **OK.**
  - Contraseña equivocada con esos caracteres: "Permission denied" (3 intentos) y `ERROR`, nada
    en `/tmp`. Usuario raro en la web: "Remote User: only letters, digits...". Usuario de más de
    15 caracteres: se admite. **OK** (2026-11-30).
  - Sin probar (menores): nombre de fichero con comillas y FTP/TFTP.
- **Paso 3, rechazos (2026-11-30)**, con `upgrade remote /fase3/<bundle>` desde la VM:
  - `release-firma-corr.raucb`: "release bundle signed with a corrections certificate". **OK.**
  - `fix-firma-release.raucb`: "correction bundle not signed with a corrections certificate". **OK.**
  - `otra-firma.raucb`, `sin-firma.raucb` y `viejo.nox` (por remote): "invalid bundle: bad
    signature, format or compatible". **OK.**
  - `.nox` por la web: el mismo mensaje, no "Legacy .nox packages are not supported": la subida
    de haserl llega con nombre temporal sin extensión. La web podría mirar el nombre original
    (`FORM_kimo_name`), pero **se deja así** (decidido 2026-11-30): el mensaje genérico es correcto
    y el rechazo funciona.
  - **`alterado.raucb`** (fase 2, release 1.0 con la carga útil modificada): la firma y el
    manifiesto pasan (el bundle es `format=verity`: la firma cubre el hash raíz, no los datos), RAUC
    marca la otra ranura (A) como `bad` y empieza a escribirla; dm-verity da `Input/output error`
    al leer la parte alterada (62 %) y la instalación falla. Lo alterado **no se instala** y la
    ranura arrancada no se toca, pero la otra queda a medio escribir y `bad`: **sin ranura de vuelta
    atrás** hasta la siguiente instalación buena. Es como funciona RAUC con verity (se comprueba al
    leer). **Decidido (usuario, 2026-11-30): leerlo entero antes de
    instalar.** Apps `739ec65` (rama `upgradefw-rauc`): tras `rauc info`, `bundle_read_all` monta
    el bundle con `rauc mount` (salida "Mounted bundle at <mp>. Use 'umount <mp>'..."), lee todos
    los ficheros con `nftw` a través de dm-verity y lo desmonta (`umount2`); si algo falla,
    "invalid bundle: corrupted contents" e historial `rejected bundle`, sin tocar ranuras.
    Compilado sin avisos con bitbake (bundle dev `20261130094613`). **Probado en placa
    (2026-11-30, desde B)**: `alterado.raucb` → "checking the whole bundle..." y "invalid bundle:
    corrupted contents", `ERROR`, sin empezar `rauc install`; el bundle bueno pasa la comprobación
    en **18 s** e instala en A. **OK.**
- **Paso 4, correcciones (2026-11-30)**, por `upgrade remote` desde la VM (bundles de luna
  `fase3/fix-*.raucb`, firmados por "Routex W5 corrections DESARROLLO 1"):
  - `fix-ok` → ejecuta `fix.sh` (handler de RAUC), `OK`, `fix OK id=prueba-ok-1`, marca y log
    `fix-prueba-ok-1.log`; otra vez → `already applied`. **OK.**
  - `fix-serie-no` → `serial number not in the list`; `fix-rango-no` (`fw-max=0.0.9`) → `firmware
    0.1.0 out of range [-, 0.0.9]`; `fix-falla` (exit 3) → `fix FAILED` con el log y, otra vez,
    `already applied`; `fix-reboot` → `OK` y reinicio. `fixes.done` = ok, falla y reboot. **OK.**
  - Ranuras sin tocar (`rauc status` igual; `BOOT_A_LEFT=2` solo por el reinicio de `fix-reboot`,
    vuelve a 3 al marcar buena).
  - `upgradefw -oconsole -x` con una release (lo que usa zmodem) → `only correction bundles can be
    loaded here`. **OK.** Lo decía después de leer el bundle entero (18 s): ahora `-x` se mira antes
    de `bundle_read_all` (apps `f26e144`).
  - **zmodem fallaba**: con Tera Term el fichero se enviaba sin errores, pero `upgradefw` no se
    lanzaba y la consola no decía nada (nada en el historial). Causa: `upgrade zmodem` no llamaba a
    `zmod_zmodem_tmp_dir_prepare` (los demás módulos con zmodem sí), así que `rz` dejaba el fichero
    en el directorio actual y el callback no lo encontraba en `/tmp/zmodem`. Arreglado en apps
    `2711bdb` (rama `upgradefw-rauc`). Bundle dev con `2711bdb` y `f26e144`:
    `20261130105351`, **probado en placa el 2026-11-30: `fix-zmodem.raucb` desde Tera Term → `OK`,
    `fix OK id=prueba-zmodem-1`.** Detalle aparte: `zmodem_do`
    (`z_mod.c`) falla en silencio en todos los módulos. Bundle nuevo
    `fix-zmodem.raucb` (id `prueba-zmodem-1`, hecho con `mkfix.sh`) en luna `fase3/` y en
    FOX-PC-05 `Downloads\w5-apps`.
  - En los rechazos de correcciones la consola solo decía `ERROR` (el motivo iba al historial y a
    syslog con `LOG_SYS`): ahora también sale en la salida (apps `f26e144`: "correction <id> already
    applied", "... not for firmware ...", "... not for this serial number"); probado en placa el 2026-11-30. Detalle: el historial sigue con "(time not synced)" aunque la hora
    del equipo es buena: `time_reliable` solo cuenta `ntpSYNCed`/`netSYNCed`, no `webSYNCed` (hora
    del navegador), que es probablemente de donde la sacó.
- Pasos 3 y 4 OK.
- **Pasos 5 y 6, 2026-11-30, OK** (juntos: el SET de SNMP reinstala la release en la otra ranura):
  - `snmpset ... .1.3.6.1.4.1.27937.50.30.3.0 i 1` (`routexCmdFota`) vuelve en el acto; historial
    `install OK origin=snmp ... slot=B` y `boot OK ... slot B ... waiting to be marked good`.
  - En B, `zcrond` quitado (`mv` + `killall`): reinicios hasta agotar los intentos y u-boot vuelve
    a A (`rauc.slot=A`, `BOOT_B_LEFT=0`, `BOOT_A_LEFT=2` hasta que `zinit` marca A). `rauc status`:
    B `bad`, A `good`. Historial: `rollback FAILED origin=boot ... release 0.1.0 in slot B did not
    become good; running slot A with release 0.1.0`.
- **Lectura previa y adaptive update (decidido 2026-11-30)**: hoy no influye, porque todos los
  orígenes dejan el `.raucb` entero en `/data/upgrade/in` antes de instalar y la lectura previa
  (`bundle_read_all`) es local (unos 18 s de eMMC); el adaptive (`block-hash-index`, §6) ahorra
  descarga, no escritura. **Con streaming** (`rauc install https://...`, NBD, peticiones por
  rangos) la lectura previa bajaría el bundle entero y anularía el adaptive: entonces, saltarla
  cuando el origen sea una URL y dejarla para ficheros locales. Precio aceptado: un bloque malo o un
  corte de red a mitad deja la ranura inactiva `bad` (la que está en marcha no se toca; la siguiente
  instalación buena la recupera). Nada que cambiar antes de las PR.
- **PR abiertas (2026-11-30)**: apps #39 contra `main`, meta-noxium #13 contra `routex-apps`. Apps #39 fusionada (`ea91ac4`, árbol idéntico a `f26e144`); `SRCREV` subido en la rama de la #13 (`f915d75`). meta-noxium #13 fusionada en `routex-apps` (`7799324`): **fase 3 cerrada**. `local.conf` de luna con `externalsrc` comentado (2026-11-30, copia en `/home/noxium/local.conf.antes-externalsrc`): `routex-apps` sale del `SRCREV` (`ea91ac4`), compilado OK. Para probar una rama de las apps sin fusionar, descomentar las dos líneas.
- **Prueba en placa de la fase 3 completa.** Sin probar: nombre de fichero con comillas en
  `remote`, FTP y TFTP.

**Revisión del 2026-11-26** (sin fallos graves; detalles):
- El certificado de correcciones se reconoce por `corrections` en **cualquier parte del Subject**
  (`strcasestr`; `mkfix.sh` igual con `grep -qi`): mejor exigirlo en el CN.
- `ftpget`/`ftpput` siguen con la contraseña en la línea de órdenes (se ve en `ps`); FTP va en
  claro de todos modos.
- La web instala dentro del CGI: minutos sin respuesta y la salida al final. Comprobar en placa
  que lighttpd no corta y que el navegador recibe el resultado.
- Sin anti-rollback: cualquier release firmada, también más vieja, se instala (fase 5).
- Los equipos con firmware anterior a RAUC no pueden pasar a una release con `upgradefw`: la
  primera vez, por la SD.

**Prueba en placa propuesta**:
1. Release por web, por consola (`upgrade remote`, sftp con `hostkey` correcta, incorrecta y
   vacía) y por SNMP; historial `install` → `boot` → `complete` a los 10 min.
2. Vuelta atrás (ranura nueva rota o `BOOT_x_LEFT` a 0): `rollback` en el historial.
3. Corrección por zmodem y por web: se aplica una vez; segunda vez "already applied"; fuera de
   rango, otra serie, firmada con el certificado de release y release firmada con el de
   correcciones: rechazadas. Release por zmodem: rechazada (`-x`).
4. `remote` con contraseña y usuario con caracteres raros (rechazado), ftp y tftp.

## 18. Fase 4: comprobación automática y aviso (2026-11-30/12-01, CERRADA)

Anexo I parte I c; R.85 (versiones y estado por SNMP), R.159 (comprobaciones en el historial).
Propuesta en las notas compartidas (`side-session-notes/local_7032bf6a-…/fase4-propuesta.md`).

**Decisiones (usuario, 2026-11-30)**: `auto_install` **off por defecto** (solo aviso; decisión 6
del §5). Justificación para el análisis de riesgos (hilo 8): router industrial de
infraestructura crítica gestionado por NMS; un reinicio corta el servicio y el cliente aplica
control de cambios; se avisa por web, consola, trap y objetos SNMP, y `security`/`all` siguen
disponibles. Tomadas por defecto al implementar (a confirmar): servidor = el de `remote`
(sin servidor propio) y la hora del navegador (`webSYNCed`) **no** cuenta para `expires`.

**Índice firmado**: texto clave=valor (`[index]`: `format=1`, `compatible`, `serial`, `issued`,
`expires`; `[release]`: `version`, `file` relativo a la ruta del índice, `size`, `sha256`,
`security`, `cves`, `min-version`), firmado en CMS con el contenido dentro
(`openssl cms -sign -nodetach -binary -outform DER`). Certificado hijo de la misma CA de RAUC con
**extendedKeyUsage propio `1.3.6.1.4.1.27937.50.100.1`** (sin `codeSigning`): `upgradefw` lo exige
al índice, y RAUC (`check-purpose=codesign`) rechaza bundles firmados con él ("unsuitable
certificate purpose", comprobado con rauc-native). Sin RTC, `serial` creciente guardado en
`/data/upgrade/check` (no se acepta uno menor); `expires` solo con hora fiable. `min-version` solo
avisa (marca la actualización como de seguridad); el suelo de anti-rollback (fase 5) lo subirá un
bundle firmado, nunca el índice. Herramienta: `fotas/index/mkindex.sh` (`-n` serial, `-e` días,
defecto 45: se vuelve a firmar en la revisión mensual de CVE). Certificado de desarrollo en luna
`/home/noxium/rauc-claves-dev/dev-index-1.*` (ECDSA P-256, 10 años; `ext-index.cnf`, LEEME).

**Apps, rama `upgrade-check`** (`26b272c`, sale de `main` `ea91ac4`, compilada sin avisos con el
SDK en la VM; **sin probar en placa**, PR por abrir:
https://github.com/froca2/routex-rz-apps/pull/new/upgrade-check):
- `upgradefw check | install-available | auto | status` (`upgradefw/source/check.c`: verificación
  CMS con libcrypto, parser, sha256 y estado). Estado en `/data/upgrade/check` (root) y copia
  pública `/run/upgradefw/check` (0644, con versiones de las ranuras y última línea del historial)
  que leen zcrond, consola, web y SNMP (`file_kv_get` nuevo en zlib). `upgradefw boot` y `marked`
  la rehacen y olvidan lo disponible que ya no es más nuevo. Historial: `check` una vez por versión
  ("release X available (security) CVE…"), al tercer fallo seguido y al recuperarse.
  `install-available` comprueba tamaño y `sha256` del bundle frente al índice antes de `rauc info`.
- `zcrond` (`sched_task_upgrade.c`): primera comprobación 5-60 min tras arrancar (el reinicio
  diario por defecto no la deja sin hacer), luego cada 24 h ± 30 min; 1 h tras un fallo y 6 h tras
  tres; en segundo plano (`proc_delayed_work`). Con `auto_install` ≠ off lanza `upgradefw auto`
  cada 10 min (ventana local, hora fiable, `defer` en comprobaciones, salvo las de seguridad).
- UCI: sección `check` del package `remote`: `auto_check` (on), `index` (`routex-w5.index.p7`),
  `auto_install` (off/security/all, off), `window` (02:00-05:00), `defer` (0-30, 0). Sin cambiar
  los XML (tolerancia del §14).
- Consola: aviso al entrar; `upgrade check|status|install` y las opciones con `upgrade <opción>`.
- Web: aviso en todas las páginas (`header()` de `webif.sh`) y bloque "Automatic Update Check" en
  System > Upgrade (estado, opciones, "Check now", "Install update").
- SNMP: `routexFirmware` `{ routex 10 }` (1 versión, 2 ranura, 3-4 versión y estado de la otra,
  5-6 disponible y seguridad, 7-8 última comprobación y resultado, 9 última línea del historial);
  `routexCmdFota` 2 = comprobar, 3 = instalar la disponible; trap `routexTrapFirmwareAvailable`
  `{ routexTrap 4 }` (opción `firmware` de la sección `trap` de snmp, activa salvo `off`). MIB
  actualizado (sin validar con smilint: no hay herramientas MIB en luna ni en la VM).

**Probado fuera de placa**: verificación del índice en luna (x86) con un arnés: bueno OK; firmado
con el certificado de release ("not signed with an index certificate"), de otra CA y alterado
("bad signature"), `file=../…` y no-CMS: rechazados; índice sin `[release]` válido.

**Falta**: PR de apps; meta-noxium (solo `SRCREV` en `routex-apps` tras fusionar; DEPENDS ya tiene
net-snmp); prueba en placa: índice en la VM SFTP (`boxserver`), `upgrade check` (bueno, alterado,
otro firmante, serial menor, caducado con hora), aviso en consola/web, objetos y trap SNMP,
`install-available` (y con `sha256` cambiado), `auto` con ventana, y `RAUC_SLOT_STATUS_BUNDLE_VERSION`
de `rauc status --detailed` (no comprobado que salga así). Ayuda de la web (`help/system-upgrade.md`)
sin hacer.

**Prueba en placa (2026-11-30, a medias)**. Plan e índices en las notas compartidas
(`side-session-notes/local_7032bf6a-…/fase4-prueba-en-placa.md`); índices y bundle en luna
`/home/noxium/rauc-pruebas/fase4` y en FOX-PC-05 `Downloads\w5-apps\fase4`, subidos a la VM SFTP en
`/fase4/`. Bundle de prueba `20261130153153`: meta-noxium rama `upgrade-check` (`782fa5a`, solo en
luna; apunta a la rama `prueba-fase4` de apps = `upgrade-check` + `ntp-sin-wan`, `1d2c0cc`; **antes de
la PR, `branch=main` y el SRCREV del merge**). Resultados:
- OK: comprobación automática de `zcrond` tras arrancar (falló sin historial, índice por defecto
  ausente); `upgrade check` con el índice 1 ("update available: 0.1.1 (security)", historial `check`
  con CVE, sin "time not synced"); `upgrade status` con la versión y estado de la otra ranura
  (`RAUC_SLOT_STATUS_BUNDLE_VERSION` sí sale); aviso al entrar en la consola y en la web.
- OK, rechazos: firmado con el certificado de release, alterado, serial menor ("update check failing
  (3 attempts)" en el historial, una vez), caducado (con NTP); lo disponible no se pierde.
- OK: índice 6, `upgrade install` → "downloaded bundle does not match the index" sin llegar a rauc;
  índice 7, `upgrade install` → lectura entera, instalación en A, reinicio, "Other slot B, release
  0.1.0, good". El aviso sigue (0.1.3 anunciada, corre 0.1.0): correcto.
- Visto de paso: `remote` reintenta también con "File not found" (detalle del §17); con `exec` sin
  guardar, al reiniciar vuelve el índice guardado (normal en la consola).
- OK (2026-12-01, tanda 4): `snmpwalk` de `routexFirmware` (los 9 objetos); web con los valores en
  los campos, Save settings + Apply y Check now con el índice 8 → "up to date (0.1.0)" y sin aviso en
  web ni consola; `snmpset ...50.30.3.0 i 2` → comprobación (`routexFirmwareLastCheck` nueva).
- **Arreglo antes de la tanda 5** (apps `5f49f49`): con `auto_install`, si tras instalar la release
  anunciada seguía siendo más nueva (índice mal hecho, vuelta atrás), zcrond la reinstalaba y reiniciaba
  en cada vuelta de la ventana: ahora `auto_tried` y una sola vez por versión. Y `stdout` por líneas (en
  la web la salida salía desordenada). Bundle de prueba `20261201101152` (prueba-fase4 `012cc78`,
  meta-noxium `3c5ab0c`).
- OK (2026-12-01, tanda 5): índice 9 (0.1.4, seguridad) → trap `routexTrapFirmwareAvailable` en el
  MIB browser; `zcrond` lanzó `auto` 3 min después: descarga, lectura entera, `install OK origin=auto`,
  reinicio, `boot`, `complete`; más de 20 min en la ventana sin reinstalar. Comprobación automática de
  zcrond 20 min tras arrancar. Prueba manual del receptor con `snmptrap` desde la placa (la imagen dev
  lleva `net-snmp-client`).
- MIB validado en la placa con `snmptranslate -M +/tmp -m +NOXIUM-ROUTEX-MIB` (resuelve
  `routexTrapFirmwareAvailable` y `routexFirmwareLastCheck`).
- **Prueba en placa de la fase 4 completa.** Detalles: las líneas `boot` llevan "(time not synced)"
  (aún sin NTP al arrancar); `remote` reintenta con "File not found".
- **Para cerrar**: PR de apps `upgrade-check` (→ `main`) y `ntp-sin-wan` (→ `main`); tras fusionar,
  meta-noxium: la rama local `upgrade-check` (solo en luna, `3c5ab0c`) se rehace con `branch=main` y el
  SRCREV del merge, y PR contra `routex-apps`; borrar la rama `prueba-fase4` de apps; deshacer en el PC
  el servidor NTP de W32Time y las reglas de cortafuegos de NTP y traps.

**NTP sin WAN** (visto en la prueba): `zcrond` solo hacía NTP con alguna WAN con IP válida (`sfp0`
tenía IP pero sin enlace) y sin autenticación el fallo no dejaba rastro. Rama `ntp-sin-wan` de apps
(`763b03b`, desde `main`, PR por abrir): NTP siempre que haya servidores (busybox `ntpd -q` se rinde a
los 10 s) y "NTP sync failed" una vez; probado en placa ("NTP sync" con solo `lan3`). Servidor NTP de
pruebas: W32Time del PC (192.168.3.33) con `NtpServer\Enabled=1`, `AnnounceFlags=5`,
`LocalClockDispersion=0` (con 10 s busybox lo descarta) y regla de cortafuegos "NTP Routex W5
(pruebas)"; **deshacer al acabar**. La regla NAT `ntp-server` de `boxserver` no funciona nunca (W32Time
tiene el 123 en exclusiva).

**PR (2026-12-01)**: apps #40 (`upgrade-check`) y #41 (`ntp-sin-wan`) fusionadas en `main`
(`d4bfd96`, árbol idéntico al de `prueba-fase4`, el probado en placa; `prueba-fase4` ya borrada).
meta-noxium: rama `upgrade-check` rehecha sobre `routex-apps` con solo el `SRCREV` a `d4bfd96`
(`0f51eed`, `branch=main`), compilada sin avisos (bundle dev `20261201123905`) y subida; PR #14 fusionada en
`routex-apps` (`812ebd6`, 2026-12-01): **fase 4 cerrada**. PC restaurado a los valores de antes de las
pruebas (W32Time, cortafuegos).

**Encaje con la fase 5**: tercera clave en el token (índice, además de release y correcciones);
`openssl cms` firma con PKCS#11 como `rauc bundle`; pasar las correcciones al EKU propio en vez de
`corrections` en el Subject.

## 19. Fase 5: anti-rollback, EKU de release y correcciones, firma con token (2026-12-02, CERRADA)

Anexo I parte I c y f; R.192 (gestión de claves, firmas, hora fiable en lo firmado), R.193
(certificados con protocolos estándar). Propuesta y plan de prueba en las notas compartidas
(`side-session-notes/local_1cb4ad34-…/fase5-propuesta.md`, `fase5-prueba-en-placa.md`).

**Decisiones (usuario, 2026-12-02)**:
1. Número de seguridad (**svn**) entero por release, aparte de la versión SemVer; solo sube cuando
   no se debe poder volver a la anterior (KEV, o CVSS ≥ 7 explotable en el W5: procedimiento de CVE).
2. Suelo en `mmcblk0boot1` más copia en `/data`; vale el máximo.
3. El suelo sube cuando la ranura se marca buena (`upgradefw marked`, a los 10 min sano), no al instalar.
4. La ranura vieja por debajo del suelo se deja arrancar como **último recurso, con aviso** (la
   vuelta atrás automática sigue funcionando).
5. YubiKey **sin decidir** (recomendada la 5 FIPS, o la 5 NFC si ENEL no pide certificación); se
   implementó y probó con SoftHSM2.
6. EKU positivos (release `.2`, corrección `.3`, además de `codeSigning`) en lugar de la marca en el
   CN; el keyring de `routex-image` solo lleva la(s) CA de release.
7. **Dos CA raíz** (principal y reserva) en el keyring, cada una como PEM cifrado en una memoria USB
   con PIN más copia en papel, en sitios distintos y con la frase aparte; solo para ceremonias. Si se
   pierden las YubiKey, se emiten claves nuevas con la CA y los equipos siguen actualizando; si se
   pierde la CA principal, la de reserva.

**Suelo**: registro de 4 KiB en los últimos 8 KiB de `mmcblk0boot1` (2 MiB; copias en `0x1fe000` y
`0x1ff000`, alternas): magic `RXFL`, versión 1, `seq`, `svn`, `index_serial` (u64), CRC32; se
escribe con `force_ro` a 0 y vuelta a 1. Copia en `/data/upgrade/floor` (`svn=`, `index_serial=`).
Al arrancar (`upgradefw boot`, `floor_sync`) se igualan los dos al máximo: sobrevive a una vuelta
a fábrica (borrado de `/data`) y a borrar boot1. `svn` de cada ranura en `/data/upgrade/svn-<A|B>`.

**Apps** (PR #43, fusionada: `main` `52316d4`; commits `d9bcbd5`, `ca9d49e`, `5e77080`, `8ecfb4a`):
- `upgradefw/source/floor.[ch]` nuevos; `bundle_signer_info()` en `check.c` lee la firma CMS del
  final del bundle (Subject y EKU `.2`/`.3`).
- `upgradefw`: rechaza una release con svn por debajo del suelo; mismo svn y versión menor =
  "(downgrade)" permitido; `marked` sube el suelo ("floor ... raised from X to Y" en el historial);
  `boot` con la ranura por debajo: `boot FAILED ... below the security floor`. Motivo de cada rechazo
  también en el historial (`install FAILED ... rejected bundle: <motivo>`). Modos nuevos `pre-install`
  (manejador de RAUC: también `rauc install` a mano o desde la SD) y `floor-reset` (solo si existe
  `/usr/libexec/routex/floor-reset-allowed`, que pone `routex-image-dev`).
- Índice: clave `svn=`; una release anunciada por debajo del suelo se ignora; es de seguridad si
  `security=yes`, versión propia < `min-version`, equipo bajo el suelo o svn anunciado > propio. El
  serial también va en el registro de boot1 (no se pierde con `/data`).
- `upgrade status`: "Security level N (floor M)" y "Other slot level"; aviso en consola (WARNING) y
  en la web (rojo) si el equipo va bajo el suelo; SNMP `routexFirmware` .10 nivel, .11 suelo, .12
  bajo el suelo, .13 nivel de la otra ranura (MIB REVISION 202612021200Z).
- `fotas/release/mkrelease.sh` (nuevo): `rauc resign` con la clave del token, comprobación contra el
  keyring de producción y el EKU `.2`, índice con `mkindex.sh` y todo en
  `/nox/releases/routex-w5/<versión>/` con `SHA256SUMS`. `mkfix.sh` exige el EKU `.3`; `mkfix.sh` y
  `mkindex.sh` admiten `pkcs11:` (engine pkcs11 de libp11, módulo en `RAUC_PKCS11_MODULE`, PIN en
  `RAUC_PKCS11_PIN` por `-passin env:`). `fotas/pki/`: `mkcert.sh` (ca/release/fix/index),
  extensiones y `LEEME` (jerarquía, ceremonia, `ykman piv` en los slots 9c/82/83, SoftHSM2).

**meta-noxium** (rama `anti-rollback`, base `routex-apps`): `ROUTEX_SVN = "0"` en `routex.conf`;
`RAUC_META_routex[svn]` y firma de desarrollo con `dev-firma-2` en `routex-bundle.inc`;
`/etc/routex-svn` en `routex-apps.bb`; `[handlers] pre-install` en `system.conf`;
`routex-image-dev` con `floor-reset-allowed` y la CA de desarrollo añadida al keyring
(`rauc/files/ca-dev.cert.pem`). SRCREV a `52316d4` (`1585167`). PR #16 fusionada en `routex-apps` (`c4d4763`).

**Claves de desarrollo** (luna `/home/noxium/rauc-claves-dev`): `dev-firma-2` (release) y
`dev-corr-2` (correcciones) nuevas; `dev-firma-1`/`dev-corr-1` ya no valen. Token SoftHSM2 de
pruebas `routex-dev` en `/home/noxium/rauc-pruebas/fase5/softhsm/` (PIN en `softhsm.pin`).
Bundles de prueba en `/home/noxium/rauc-pruebas/fase5/` (`mkvariant.sh` cambia versión y svn en el
manifiesto y en `/etc/routex-svn`; no toca `os-release`, por eso el historial dice 0.1.0 al arrancar).

**Probado en placa (2026-12-02)**, pasos 0-10: suelo 0 → 1 → 2 al marcar buena (registro alterno
en boot1); `b0` rechazado por `upgradefw` y por el `pre-install` de `rauc install` (ranuras
intactas); downgrade con igual svn; suelo recuperado sin `/data/upgrade/floor` y con boot1 a ceros;
SNMP .10-.13; ranura forzada bajo el suelo (aviso en consola, web, historial y SNMP); índice con
release de seguridad y con release bajo el suelo (ignorada, `index_serial` guardado); los cuatro
rechazos por EKU con su motivo y una corrección buena; `floor-reset`; release e índice firmados por
PKCS#11 (SoftHSM2) con `mkrelease.sh` e instalados.

**Falta**: comprobar en `routex-image` que
`floor-reset` contesta "Not available in this image"; decidir el modelo de las YubiKey de
producción y hacer la ceremonia real (CA principal y de reserva, claves de release, correcciones
e índice; la YubiKey de desarrollo, 5C NFC, ya firma por PKCS#11 y probada en placa:
[[project-yubikey-dev]], 2026-12-09); **antes de la primera release, `ca.cert.pem` (keyring de
`routex-image`) por las dos CA de la ceremonia: hoy es la CA de desarrollo**; ayuda de la
web (`help/system-upgrade.md`) con el nivel de seguridad.
