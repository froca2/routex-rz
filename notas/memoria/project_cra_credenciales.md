---
name: project-cra-credenciales
description: CRA hilo 1 (Anexo I parte I b, d, j) — credenciales por defecto y accesos de depuración del W5; hallazgos del 2026-10-19 (hashes comunes en usrn.sh, debug-tweaks, u-boot interrumpible), diseño propuesto y diffs de Yocto sin aplicar
metadata:
  type: project
---

**Estado (2026-10-20): diseño propuesto con las respuestas del usuario, nada aplicado.** Los diffs de Yocto de abajo
esperan el visto bueno del usuario, cambio a cambio; los de las apps irán en una rama con PR
cuando se cierre el diseño. Hilo madre: [[project-cra]]. Requisitos: Anexo I parte I letras
b (seguro por defecto, sin contraseñas por defecto), d (acceso no autorizado) y j
(superficie de ataque); en el pliego, R.79 (perfiles y login), R.82 (estado del arte) y
R.86 (login local si cae el AAA).

**Respuestas del usuario (2026-10-20)**, ya incorporadas abajo:
- Producción **sí** puede grabar una contraseña por equipo (cómo generarla: diseño, punto 3).
- `tcpdump` e `iperf3` son **función de producto**: se quedan en producción, pendientes de
  integrar como herramientas de diagnóstico de la consola y la web.
- ZMODEM (`rz`/`sz`) **se mantiene** en la consola: sirve para pasar configuración o
  firmware por la serie sin servidor SFTP (se hizo para equipos sin Ethernet). No es
  imprescindible.
- La shell de root ha sido hasta ahora **imprescindible para el diagnóstico**. Se quiere
  conservar una cuenta con shell de Linux, aunque no sea root (diseño, punto 2). Si no se
  pudiera, habría que ampliar mucho el diagnóstico por web y consola.

Fuentes: imagen `routex-image-routex-w5.rootfs-20261019092005` de luna, recetas de poky,
meta-renesas y meta-noxium (`8054985`), y las apps en `main` de GitHub (`eda7ab6`, PR #22;
el clon de luna se puso al día con `--ff-only`).

## Lo que hay hoy

### Contraseñas: comunes a todos los equipos (lo más grave)

- **`zinit/source/scripts/usrn.sh`** (lo llama `usrn_init()` en cada arranque) crea
  `routex` (uid 2000, shell `console`), `guest` (2001, `console`) y `at` (2002,
  `console_at`) y, si una cuenta no tiene hash `$6$`, le pone **un hash SHA-512 fijo escrito
  en el script**. También a **root**. Es decir: las cuatro cuentas tienen la misma contraseña
  en todos los equipos y está en el repo. `test.sh` deja ver la de `routex` (`admin`).
  Esto es justo lo que prohíbe la letra b (y la EN 18031-1, ACM/AUM).
- **root nunca se puede cambiar**: `console` (`mod_device.c`, `password <user>`) y la web
  (`noxpass`) solo admiten `guest`, `routex` y `at`.
- Con `debug-tweaks` la imagen sale con `root::` (vacía); `usrn.sh` la "normaliza" al hash
  común en el primer arranque (por eso se mantuvo, `pendiente.md` §2). Sin `debug-tweaks`,
  poky deja `root:*:` (bloqueada) y `usrn.sh` le pondría igualmente el hash común.

### Por dónde se entra con esas contraseñas

- **Web**: lighttpd con Basic + PAM, servicio `web`, `require valid-user`: vale **cualquier**
  cuenta con contraseña, root y `at` incluidos.
- **SSH**: dropbear con PAM (servicio `sshd`). zinit (`init_sshd.c`) reescribe
  `/etc/default/dropbear` con `-g` (sin contraseña para root), lo que de paso quita el `-B`
  de `debug-tweaks`. Ojo: lee `ssh@ssh[0].port` y `ssh@ssh[0].password_disable` sin el punto
  (`ssh.@ssh[0]…`); comprobar si `wuci_get` admite esa forma (también la usa `ddns@ddns`) o si
  el puerto y `password_disable` se ignoran. Falta comprobar en placa que `-g` actúa con
  la autenticación por PAM.
- **Consola serie `ttySC0`**: getty con login (root incluido) y además getty en `tty1`, que
  no tiene pantalla (`USE_VT ?= "1"` de `sysvinit-inittab`).
- **PAM real** (`netmng/source/auth.c`): con `auth.*=local`, netmng reescribe
  `/etc/pam.d/other` (solo `pam_unix`, **sin** `nullok`) y **borra** `login`, `sshd` y `web`,
  así que login, SSH y web caen en `other`. Con RADIUS/TACACS+ genera esos tres con
  `pam_succeed_if uid < 500` (root y cuentas de sistema siempre en local) y `libnss-ato`
  mapea a `routex` los usuarios que el servidor conoce y el equipo no. Consecuencia: el
  `nullok` de `common-auth` solo afecta a `su`, `chfn`, `chsh`, `runuser` y al
  `pam.d/dropbear` (que no se usa: dropbear pide `sshd`). Sin `debug-tweaks`,
  `common-auth` queda con `nullok_secure`, que `pam_unix` 1.5.3 no reconoce y por tanto no
  aplica (comprobar el aviso en el log).

### Fallos de paso

- **Cambio de contraseña en la web roto**: `access-password.sh` pasa a `noxpass`
  `"$FORM_admin_pass"`, un campo que no existe en el formulario (debería ser
  `$FORM_user_pass`): pide siempre una contraseña vacía y `pam_passwdqc` la rechaza.
- `noxpass` recibe la contraseña nueva en `argv` (visible en `ps` mientras corre).
- `zlib/source/remote/remote.c` usa `sshpass -p <pass>` (contraseña en `argv`) y
  `UserKnownHostsFile=/dev/null` (sin comprobar la clave del servidor: MITM). Para el hilo 6.
- La configuración de fábrica (`config/source/0.1.0_factory.xml`) trae datos de pruebas:
  servidor `remote` con contraseña y clave, clave VRRP, comunidad SNMP `puiblic`. Para los
  hilos 6 y 7.
- `routex-image-minimal.bb` usa `packagegroup-msrz-*`, que ya no existen.

### u-boot

`u-boot-initial-env` desplegado: `bootdelay=2`, `bootcmd=env default -a;run
bootcmd_check;run bootimage` (en `include/configs/smarc-rzg2ul.h` de
renesas-u-boot-cip `4eebfbaa`), entorno en eMMC (`CONFIG_ENV_IS_IN_MMC`), `bootargs ... rw`.
Con 2 s para pulsar una tecla se llega a la consola de u-boot y de ahí a
`init=/bin/sh`: root sin contraseña aunque Linux esté bien cerrado. `bootdelay` se lee del
entorno guardado **antes** de que `bootcmd` haga `env default -a`. Si el arranque falla,
u-boot también cae al prompt. Nada en Linux usa el entorno (no hay `libubootenv` y las apps
no llaman a `fw_setenv`).

### Herramientas de depuración en la imagen

| Paquete | Lo mete | ¿Lo usan las apps? | Propuesta |
|---|---|---|---|
| `stress-ng`, `devmem2` | `packagegroup-nox-bringup` | No | Solo imagen dev |
| `iperf3` | `-bringup` y `-apps` | Todavía no | **Función de producto**: se queda en `-apps`, falta integrarlo como diagnóstico |
| `tcpdump` | `-bringup` | Todavía no | **Función de producto**: pasa a `-apps`, falta integrarlo como diagnóstico |
| `curl`, `ncurses` | `-bringup` | No (`ncurses` lo pide `minicom`) | Solo dev |
| `ethtool` | `-bringup` | Solo `ztest` (prueba de fábrica) | Pasar a `-core` |
| `minicom` | `-apps` | No | Solo dev |
| `lrzsz` | `RRECOMMENDS` de `minicom` | **Sí**: `rz`/`sz` de `console` (`z_mod.c`) | Se queda (decidido): explícito en `-apps` |
| `sshpass` | `-apps` | **Sí**: `remote.c` (copias por SFTP con contraseña) | Se queda; arreglar el uso (hilo 6) |
| `i2c-tools` | `-core` | No (zinit usa `/dev/i2c-2` directo) | Solo dev |
| `openssl-ossl-module-legacy` | `RRECOMMENDS:libcrypto` de poky | Indirecto: SNMPv3 con `DES` (web y `chk_is_snmp_encryp`) y DMVPN con `3des` necesitan el proveedor legacy | Quitar DES/3DES de las apps (R.70 pide AES-128 o más) y luego `BAD_RECOMMENDATIONS` |
| `lighttpd-module-dirlisting` | `RDEPENDS` duro de `lighttpd` | No (no está en `server.modules`) | Se queda (lighttpd lo carga por compatibilidad y sin él no arranca); `dir-listing.activate = "disable"` explícito en `lighttpd.conf` |

Kernel (`DEBUG_FS`, `KEXEC`, `MAGIC_SYSRQ`, `IKCONFIG_PROC`, `DEVMEM`): **al hilo 3**, con la
fase B y el fragmento de endurecimiento; aquí solo se anota.

## Diseño propuesto

1. **Dos imágenes**: `routex-image` es la de producción, sin `debug-tweaks` ni herramientas
   de depuración, y se niega a construirse si alguien deja `debug-tweaks` en
   `EXTRA_IMAGE_FEATURES`. `routex-image-dev` = producción + `packagegroup-nox-debug` +
   root con una contraseña de desarrollo (hash en `local.conf` de cada uno, fuera de git)
   + `allow-root-login` + `post-install-logging`. Nunca sale a cliente.
2. **root bloqueado en producción** (`root:*`, lo que deja poky): sin login por contraseña
   en ningún sitio (serie, SSH, web). `usrn.sh` deja de tocar root. `sulogin` (util-linux)
   con root bloqueado no da shell.
   **Cuenta de soporte con shell** (propuesta, 2026-10-20). El CRA no prohíbe una shell. Lo
   que prohíbe es que se entre con una credencial por defecto o común, o sin que lo sepa
   quien administra el equipo. Propuesta:
   - Cuenta `soporte` (uid fuera de `< 500`, shell `/bin/sh`), **bloqueada de fábrica**.
   - La habilita el administrador (`routex`) desde la consola o la web, con su contraseña
     o con una clave SSH pública que da él, y con **caducidad** (p. ej. 24 h, con
     `chage -E` o una tarea de `zcrond` que la vuelve a bloquear). Nada de clave o
     contraseña de soporte común en la imagen: sería una puerta trasera.
   - Se registra cuándo se habilita, cuándo se entra y cuándo caduca (letra l, hilo 7).
   - Privilegios: lo que hoy pide root se le da por grupo (`diag`) y capacidades de
     fichero (p. ej. `tcpdump` con `cap_net_raw,cap_net_admin`, lectura de logs), y no con
     `su` o `sudo` a root. Si en la práctica hace falta root completo, la alternativa es un
     `su` a root limitado a `soporte` (`pam_wheel group=diag`) con la contraseña que fija
     el administrador al habilitarla. Es más simple pero equivale a root: hay que decidirlo.
   - Con RADIUS/TACACS+, `soporte` va siempre en local, igual que root (`uid < 500` no le
     afecta: excluirla aparte en `pam_succeed_if`).
3. **Contraseña única por equipo para `routex`** (opción recomendada): se genera aleatoria
   en la línea de producción (≥ 12 caracteres), se graba su hash en el equipo en un fichero
   solo de root (no en el `registry` de UCI, que se exporta) y se imprime en la etiqueta.
   `usrn.sh` aplica ese hash si `routex` no tiene uno, y la vuelta a fábrica (hilo 7) vuelve
   a él. `guest` y `at` salen **bloqueadas** (`!`) hasta que el administrador les pone
   contraseña desde `routex` (consola o web): menos superficie (j).
   - Alternativa B, "cambio obligatorio en el primer acceso" sin contraseña previa: el
     primero que llega fija la contraseña (malo para equipos instalados en remoto) y no
     encaja con HTTP Basic ni con dropbear, que no hacen `pam_chauthtok`.
   - Alternativa C, contraseña derivada del número de serie con un secreto común: si se
     filtra el secreto caen todas. Descartada.
   - Se puede añadir más adelante un aviso en consola y web mientras siga la de fábrica.
   - Producción puede hacerlo (usuario, 2026-10-20). Falta saber cómo se graba hoy el
     `registry` (número de serie, MAC), para hacerlo en el mismo paso. El modo
     `USRN_MODE_TGEL` (admin, user, localad) seguiría el mismo esquema.
   - **Cómo generarla: aleatoria, no derivada.** Un hash del número de serie no sirve: el
     número de serie es público (etiqueta, SNMP, web) y el algoritmo acabaría sabiéndose, así
     que cualquiera calcularía la contraseña de cualquier equipo. Con un secreto
     (HMAC(secreto, serie)) es mejor pero no basta: si el secreto se filtra caen todos los
     equipos, incluidos los vendidos (la EN 303 645 5.1-2 y la EN 18031-1 lo desaconsejan).
     Propuesta:
     - La estación de producción la saca de un generador criptográfico
       (`openssl rand`, `secrets` de Python o `/dev/urandom`).
     - 12 caracteres de un alfabeto sin ambiguos (sin `0/O`, `1/l/I`): unos 70 bits,
       suficiente con el retardo por intentos fallidos del hilo 6.
     - Al equipo solo va el **hash** (`openssl passwd -6`, SHA-512 crypt como el resto), no
       la contraseña.
     - La contraseña se imprime en la etiqueta y en la documentación del equipo.
     - Mejor no guardar en claro la lista de contraseñas: la vuelta a fábrica restaura la de
       la etiqueta y no hace falta recuperarla. Si se guarda para soporte, en la base de
       datos de producción con acceso restringido.
     - Con la OTP del U15 se podría ligar el hash al equipo, pero para la etiqueta sigue
       haciendo falta una contraseña aleatoria.
4. **Sin `nullok`** en `common-auth` (postproceso de la imagen) aunque hoy casi no se use.
5. **Consolas**: `USE_VT = "0"` (fuera el getty de `tty1`). `ttySC0` se queda con login: es
   la gestión fuera de banda (R.78), y con root bloqueado solo entra `routex`.
6. **u-boot de producción**: `CONFIG_BOOTDELAY=-2` (arranca sin pausa ni mirar el teclado),
   entorno no persistente (`CONFIG_ENV_IS_NOWHERE`) y `reset` si `bootimage` falla, para no
   caer al prompt. La recuperación de un equipo se hace con el flash writer (modo de
   descarga por SCIF con los pines de arranque), que no necesita la consola de u-boot. Hasta
   el arranque seguro (hilo 5, R.72), quien tenga el equipo en la mano puede reescribir la
   eMMC: el análisis de riesgos (hilo 8) tiene que decirlo. `upgradefw` no actualiza u-boot,
   así que el cambio solo llega a equipos grabados de nuevo (todavía no hay ninguno vendido).
7. **Apps** (rama aparte, cuando se apruebe el diseño): `usrn.sh` sin hashes fijos y con el
   hash por equipo; cambio de contraseña en la web arreglado y sin `argv`; la web solo para
   `routex`/`guest` (`at` y root fuera); quitar DES de SNMPv3 y 3DES de DMVPN;
   `dir-listing.activate = "disable"`.

## Diffs de Yocto propuestos (sin aplicar)

**1. `build/conf/local.conf` y `meta-routex/conf/templates/routex/local.conf.sample`**
```diff
-# solo en desarrollo
-# Se mantiene debug-tweaks: deja la cuenta de root utilizable aunque las apps no lleguen
-# a arrancar (usrn.sh la normaliza en el primer arranque). Fuera tools-profile: instalaba
-# lttng, que no crea modulos porque el kernel no trae CONFIG_TRACEPOINTS.
-EXTRA_IMAGE_FEATURES ?= "debug-tweaks"
+# Sin debug-tweaks (CRA): routex-image es la de produccion. Para desarrollo,
+# bitbake routex-image-dev, con root con la contrasena de abajo (hash de
+# "openssl passwd -6", no se sube a git). Fuera tools-profile: instalaba lttng, que no
+# crea modulos porque el kernel no trae CONFIG_TRACEPOINTS.
+#ROUTEX_DEV_ROOT_HASH = ""
```

**2. `meta-routex/recipes-core/images/routex-image.bb`**
```diff
-#Desactivar login sin contraseña
-#IMAGE_FEATURES:remove = "debug-tweaks"
+# Imagen de produccion (CRA, Anexo I parte I b, d, j): sin accesos de depuracion.
+# Para desarrollo, routex-image-dev.
+ROUTEX_DEBUG_FEATURES = "debug-tweaks empty-root-password allow-empty-password allow-root-login serial-autologin-root"
+python () {
+    if d.getVar('PN') == 'routex-image' and bb.utils.contains_any('IMAGE_FEATURES', d.getVar('ROUTEX_DEBUG_FEATURES').split(), True, False, d):
+        raise bb.parse.SkipRecipe("routex-image es de produccion: quitar debug-tweaks de EXTRA_IMAGE_FEATURES o usar routex-image-dev")
+}
+
+# Sin nullok en PAM: ninguna cuenta entra con la contrasena vacia
+ROOTFS_POSTPROCESS_COMMAND += "routex_no_nullok; "
+routex_no_nullok () {
+	sed -i -e 's/[[:space:]]nullok\(_secure\)\?//' ${IMAGE_ROOTFS}${sysconfdir}/pam.d/common-auth
+}
+
+# Proveedor legacy de OpenSSL (DES, MD4...): fuera cuando las apps dejen DES y 3DES
+#BAD_RECOMMENDATIONS += "openssl-ossl-module-legacy"
@@
 IMAGE_INSTALL += " \
     packagegroup-nox-base \
-    packagegroup-nox-bringup \
     packagegroup-nox-core \
```

**3. Nuevo `meta-routex/recipes-core/images/routex-image-dev.bb`**
```bitbake
require routex-image.bb

SUMMARY = "Routex W5 de desarrollo: herramientas de depuracion y root con contrasena. No sale a cliente"

IMAGE_FEATURES += "allow-root-login post-install-logging"
IMAGE_INSTALL += "packagegroup-nox-debug"

# root con la contrasena de desarrollo de local.conf; sin ella, root sigue bloqueado
inherit extrausers
EXTRA_USERS_PARAMS = "${@'usermod -p \'%s\' root;' % d.getVar('ROUTEX_DEV_ROOT_HASH') if d.getVar('ROUTEX_DEV_ROOT_HASH') else ''}"
```
(El `$` del hash hay que escaparlo como `\$` en `local.conf`; comprobar con `bitbake -e`.)

**4. Packagegroups**: `packagegroup-nox-bringup.bb` se renombra a `packagegroup-nox-debug.bb`
con `stress-ng curl ncurses devmem2 minicom i2c-tools`; `ethtool` pasa a `-core` e
`i2c-tools` sale de él; en `-apps` sale `minicom`, se queda `iperf3` y entran `tcpdump` y
`lrzsz` (las tres, función de producto, decidido el 2026-10-20).

**5. `meta-routex/conf/machine/routex-w5.conf`**
```diff
 SERIAL_CONSOLES ?= "115200;ttySC0"
+# Sin getty en tty1: el equipo no tiene pantalla
+USE_VT = "0"
```

**6. u-boot**: nuevo `meta-routex/recipes-bsp/u-boot/u-boot_2024.07.bbappend` (la
`u-boot-renesas.inc` usa `u-boot.inc` de poky, que funde los `*.cfg` de `SRC_URI` en cada
`UBOOT_CONFIG`)
```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
# Produccion: sin pausa ni consola de u-boot y sin entorno guardado. Para depurar un
# equipo concreto: ROUTEX_UBOOT_DEBUG = "1" en local.conf
SRC_URI += "${@'' if d.getVar('ROUTEX_UBOOT_DEBUG') == '1' else 'file://routex-prod.cfg file://0001-routex-reset-si-falla-el-arranque.patch'}"
```
`files/routex-prod.cfg`:
```
CONFIG_BOOTDELAY=-2
# CONFIG_ENV_IS_IN_MMC is not set
CONFIG_ENV_IS_NOWHERE=y
```
`files/0001-routex-reset-si-falla-el-arranque.patch`, en `include/configs/smarc-rzg2ul.h`:
```diff
-#define CONFIG_BOOTCOMMAND	"env default -a;run bootcmd_check;run bootimage"
+#define CONFIG_BOOTCOMMAND	"env default -a;run bootcmd_check;run bootimage;reset"
```
Falta ver que `merge_config.sh` no se queja de los `CONFIG_SYS_MMC_ENV_*` huérfanos y probar
en placa que no hay prompt ni con el teclado pulsado ni con la eMMC sin kernel.

## JTAG y descarga por SCIF (pack de seguridad de Renesas, 2026-10-20)

Accesos de depuración por hardware, que este hilo no había visto:
- **JTAG**: en el U11 de los prototipos siempre está abierto, porque esa variante no
  tiene las funciones de seguridad. En el U15, `OTPJAM` elige entre JTAG sin autenticación
  (lo de fábrica), con un ID de 128 bits del que la OTP guarda solo el hash, o bloqueado.
  Propuesta para la serie: **con ID único por equipo** (generado en producción como la
  contraseña de `routex` y guardado de forma segura) si hace falta depurar devoluciones; si
  no, bloqueado. Además, `OTPWPAUTHID` para que no se pueda reescribir. Es OTP: no tiene
  vuelta atrás, hay que probarlo antes en muestras.
- **Descarga por SCIF** (flash writer): es la vía de recuperación que propone el punto 6, y
  también una forma de grabar otra cosa en el equipo. Con el arranque seguro activo, la
  imagen grabada tiene que estar firmada igualmente; `SECBTOPTION1` permite desactivar la
  descarga por SCIF y el arranque de emergencia. Decidirlo en el hilo 5 (dejarla con la
  firma obligatoria parece suficiente y conserva la recuperación).
- Detalle en el manual de usuario R11AN1002, §3.3 (Secure Debug) y §3.5 (Provisioning), y
  en la guía R11AN1000 (tabla de ajustes OTP).

## Pruebas en placa (cuando se aplique)

`grep root /etc/shadow` da `root:*`; `login root` en `ttySC0`, `ssh root@` y la web con root
fallan; `routex` entra con la contraseña de su etiqueta; `guest` y `at` bloqueadas hasta
darles contraseña; no hay getty en `tty1`; u-boot no para con teclas; `rz`/`sz` siguen en
la consola; `routex-image` no se construye con `debug-tweaks` en `local.conf`.
