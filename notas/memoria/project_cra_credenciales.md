---
name: project-cra-credenciales
description: CRA hilo 1 (Anexo I parte I b, d, j) — sin credenciales comunes ni accesos de depuración: imagen de producción sin debug-tweaks (Yocto aplicado), cuentas en UCI con shadow generado y acceso de producción (repair, provision, pam_noxrepair) en la rama usuarios-uci; todo probado en placa; PR #27 abierta, falta fusionarla
metadata:
  type: project
---

**Estado (2026-10-27): en cierre.** Yocto aplicado y probado. Apps completas en la rama
`usuarios-uci` (7 commits sobre `main`: `c12368b`, `9af4a68`, `91750ac`, `852f344`,
`4e12889`, `d5ffbdd`, `868cb2f`, `8cd7b8c`), **PR #27** (https://github.com/froca2/routex-rz-apps/pull/27, abierta 2026-10-27, sin fusionar); **todo probado en placa**
(2026-10-26/27).
Lo que se ramificó tiene nota propia: fases 2 a 6 del modelo de cuentas en
[[project-cra-roles]]; hora sin RTC en [[project-cra-hora]]; hilo 5 (u-boot, JTAG, SCIF) en
[[project-cra-arranque]]; hilo 6 (web con sesiones, `remote`, XML, `cry`, R.190) en
[[project-cra-servicios]]; hilo 7 (botón y vuelta a fábrica) en [[project-cra-fabrica]].
Hilo madre: [[project-cra]].

Requisitos: letras b (sin contraseñas por defecto), d (acceso no autorizado) y j (superficie
de ataque); en el pliego, R.79, R.82, R.86, R.156 (en parte), R.183-185 y R.192.

## Para cerrar

Ni la B4J ni la herramienta de firma condicionan el cierre (usuario, 2026-10-27): mientras la
B4J no esté, producción aprovisiona a mano (SSH como `repair`, `uci` sobre el `registry`,
`provision done`); la herramienta de firma del desafío-respuesta, y dónde se guarda la privada
de reparación (YubiKey/HSM o máquina sin red, con registro de quién pide), van a otro hilo.

1. **Fusión de la PR #27** (https://github.com/froca2/routex-rz-apps/pull/27).
2. Detalles: ayuda Markdown de la página de usuarios; opciones
   `no-port-forwarding,no-agent-forwarding,no-X11-forwarding` delante de la clave de
   `repair` (hoy se copia tal cual; `from=` descartado: la red de producción no es fija,
   usuario 2026-10-26); comprobar si `wuci_get` admite `ssh@ssh[0].port` y
   `ssh@ssh[0].password_disable` sin el punto, como los lee `init_sshd.c` (si no, el puerto y
   `password_disable` se ignoran); `routex-image-minimal.bb` usa `packagegroup-msrz-*`, que ya
   no existen.

## Decisiones

- **Ninguna credencial común.** root `*` siempre (lo deja poky; el `su` desde `support` es de
  la fase 5). Fuera `usrn.sh` (ponía un hash SHA-512 fijo, el mismo en todos los equipos y en
  el repo, a root, `routex`, `guest` y `at`) y la clave común de root
  (`files/source/root-ssh`).
- **De fábrica solo `routex` (`admin`)**, con contraseña única por equipo en la etiqueta: la
  genera producción (B4J) con un DRBG (`SecureRandom` `DRBG`, NIST SP 800-90A, R.192), 16
  caracteres con las cuatro clases (R.156: `routex` es `admin`), ASCII imprimible sin espacios;
  mejor sin ambiguos (`O0`, `l1I`) ni incómodos (`` ` ' " \ ``). Al equipo solo va el hash
  SHA-512 crypt (`$6$`, por ejemplo `Sha2Crypt.sha512Crypt` de Apache Commons Codec), en
  `registry.@device[0].admin_hash`. Aleatoria, nunca derivada del número de serie ni de un
  secreto común. La lista al cliente es opción de proyecto (grandes clientes: a su responsable
  de seguridad; venta ocasional: solo la etiqueta).
- **Cuentas en UCI** (paquete `users`) y `passwd`/`group`/`shadow` generados solo si cambian
  (sin desgaste de la eMMC, sin fechas tocadas, log solo de cambios reales). `routex` sin hash
  en UCI usa el del `registry`. Roles y reglas: [[project-cra-roles]].
- **`registry`** solo para root (0600) y el hash fuera de exportaciones, SNMP y web.
  Comprobado (2026-10-26): todo lo que lo lee corre como root (`snmpd`, `zmibs`, lighttpd y
  los demonios) o es setuid root (`console`, `console_at`); SNMP solo publica fabricante,
  número de serie, UNESA y versión. Las actualizaciones no lo pisan (`fotas/*/Makefile`
  excluyen `usr/local/parameters`).
- **`ttySC0` es un puerto de depuración interno**, no del usuario: login siempre habilitado,
  también en producción, con el conector **sin montar** (solo pads; R.183). Mismas cuentas y
  política que por SSH; documentarlo en R.182 y en el análisis de riesgos (hilo 8), con sello
  de manipulación. Diff 7 descartado. En el W5 la consola de usuario es siempre SSH.
- **Reparación en Noxium: cuenta `repair` por `ttySC0` con desafío-respuesta** firmado por
  Noxium (Ed25519). No es puerta trasera común: sin la privada no sirve y solo con el equipo
  abierto. Opción `repair` de la `policy` de `users` por R.185 (`on` por defecto; ENEL puede
  fijar `off`).
- **`provision reopen` no borra el `admin_hash`** (usuario, 2026-10-27): borrarlo es opcional
  (queda el TODO comentado en `provision_reopen`).
- **Las actualizaciones no tocan `/usr/local/parameters`** (usuario, 2026-10-27): se respeta
  lo que había. Solo en casos especiales y a propósito se incluye algún fichero de ahí; la
  documentación de producción dirá que si se toca el `registry` debe conservar el 0600.
- **Acceso de producción**: mientras el equipo no está aprovisionado, `repair` entra por SSH
  con una clave pública de producción que trae la imagen; la B4J escribe el `registry` y el
  OEM y termina con `provision done`. Desde ahí la clave deja de valer; la vuelta a fábrica no
  lo reabre. Un equipo sin aprovisionar lleva el número de serie de relleno (`LB2-XXX`) y no
  debe pasar el control de calidad.
- Se quedan en producción `tcpdump` e `iperf3` (función de producto; falta integrarlos como
  diagnósticos) y ZMODEM (`rz`/`sz`, para pasar ficheros por la consola SSH).
- **Sin USB accesible** en el W5 (usuario, 2026-10-21).

## Yocto (meta-noxium; aplicado con visto bueno)

- **`30a4f2c` (2026-10-20, diffs 1 a 5), probado en placa por el usuario**:
  - `local.conf` y su plantilla sin `debug-tweaks`; `ROUTEX_DEV_ROOT_HASH` (hash de
    `openssl passwd -6`, fuera de git; el `$` se escapa como `\$`).
  - `routex-image` de producción: se niega a construirse con `debug-tweaks`,
    `empty-root-password`, `allow-empty-password`, `allow-root-login` o
    `serial-autologin-root`; quita `nullok` de `common-auth` en un postproceso.
  - `routex-image-dev` (`require routex-image.bb`): `allow-root-login`,
    `post-install-logging`, `packagegroup-nox-debug` y root con `ROUTEX_DEV_ROOT_HASH`
    (`extrausers`). Nunca sale a cliente; aún no se ha construido.
  - `packagegroup-nox-bringup` → `packagegroup-nox-debug` (`stress-ng curl ncurses devmem2
    minicom i2c-tools`); `ethtool` a `-core`; en `-apps` se quedan `iperf3`, `tcpdump` y
    `lrzsz`.
  - `routex-w5.conf`: `USE_VT = "0"` (sin getty en `tty1`).
- **`9c2b808` (2026-10-21, diff 8)**: fuera `openssl-ossl-module-legacy`
  (`BAD_RECOMMENDATIONS`), tras quitar DES de SNMPv3 (PR #24) y DMVPN entero (PR #25), ambas
  fusionadas y probadas. `pppd` 2.5.0 y strongSwan 5.9.14 siguen con el proveedor por defecto;
  la prueba de PPP con CHAP e IPsec la hacía Nacho.
- **`6548876` y `47f0f4a` (2026-10-26, con push)**: `dropbear.default`
  propio con `-g` y sin `-w`, porque dropbear aplica `-w` y `-g` por **uid** y `repair` es uid
  0. Efecto pequeño: `zinit` (`init_sshd.c`) ya reescribe `/etc/default/dropbear` con `-g` (y
  `-s` si `ssh.password_disable=on`); solo alinea la imagen antes de que arranque zinit.
- **Cuenta `dev` de SFTP para desarrollo (`701d1c4`, 2026-10-27; revisada, probada y con
  push del usuario)**: en `routex-image-dev.bb`, si `local.conf` define `ROUTEX_DEV_SSH_KEY` (clave
  pública; comentada en la plantilla), `extrausers` crea `dev` (`useradd -o -u 0 -g 0 -d
  /home/dev -m -s /bin/sh -p '*'`) y un postproceso `routex_dev_ssh_key` escribe su
  `authorized_keys`; sin la clave la imagen no cambia. `bitbake -p` limpio y expansión vista
  con `bitbake -e`, con y sin clave. Hace falta
  porque dropbear lanza el subsistema SFTP (`/usr/libexec/sftp-server`, de
  `openssh-sftp-server`) con la shell de la cuenta y `console` no admite `-c`: solo una cuenta
  con `/bin/sh` puede usar SFTP. `netmng users` no la toca (fuera de 2000-2999). El
  `useradd -m` solo avisa de que `/home/dev` ya existe (el postproceso va antes de
  `set_user_group`). Mientras tanto: una clave en `/home/root/.ssh` desde `ttySC0` (la borra
  el siguiente `netmng users`). Que `sftp-server` siga en producción va al hilo 6
  ([[project-cra-servicios]]).
- Kernel (`DEBUG_FS`, `KEXEC`, `MAGIC_SYSRQ`, `IKCONFIG_PROC`, `DEVMEM`): al hilo 3.
- Para fases posteriores ([[project-cra-roles]]): `pam-plugin-faillock` y `pam_wheel`.

## Apps: rama `usuarios-uci`

**Fase 1, cuentas en UCI (`c12368b`, Claude)**:
- `zlib/source/usrn/`: `usrn_role.c` (roles, `usrn_name_ok()` con `fgetpwent`, rechaza `root`
  y `repair`), `usrn_pwd.c` (política R.156 y hash `$6$`, `-lcrypt`), `usrn_init.c` (llama a
  `netmng users start`).
- `netmng/source/users.c`: genera passwd/group/shadow/gshadow (0644/0644/0400/0400, como la
  imagen) con `lckpwdf` y `rename`, solo si cambian; conserva las líneas ajenas; sin cuentas,
  `routex` como admin; al quitar una cuenta borra su `/home` y su uid queda libre.
- Consola: escritura y `exec` por el gid `admin` (`cli.groupid`, guardado antes del
  `setuid(0)`; `console` y `console_at` son 06755). Menú `users` (`mod_users.c`): `user <n>
  <rol>`, `user <n> password` (sin eco, con `exec`), `user <n> enable`, `user delete`,
  `policy minadmin|minuser` y `password` (la propia, al momento). Siempre un `admin`
  habilitado con contraseña (vale la del `registry` para `routex`); la cuenta en uso no se
  borra, deshabilita ni cambia de rol.
- `noxpass [-c] <cuenta>` (contraseñas por stdin, nunca en `argv`; con `-c` comprueba la
  actual; hash cifrado con `cry` en UCI; fecha solo con hora fiable) y `noxpass -H <rol>`
  (hash cifrado y fecha para la web). Quién cambia qué lo decide quien llama: un `admin`,
  cualquiera; las demás cuentas, solo la suya y con la actual.
- Web: `access-users.sh` sustituye a `access-password.sh` (que tenía el fallo de
  `$FORM_admin_pass`); `access-ssh.sh` con la lista real de cuentas y la clave validada (el
  `["$key_old"` sin espacio lo impedía); `apply.sh` con el caso `users` (`netmng users` y
  después `sshd`).
- Paquete `users` (`routex` admin, política 14/12) en `0.1.0_factory.xml` y `0.1.0_oem_DEF.xml`.
- `init_sshd.c` toma las cuentas de UCI. `users.c` borra el `/home/root/.ssh/authorized_keys`
  que quedara.

**`pam_noxrepair` (`9af4a68`, usuario)**: paquete `pam` (`pam/source/pam_noxrepair.c`). Reto
`noxrepair-v1 <serie> <nonce hex>` firmado con Ed25519 y comprobado con
`/etc/noxrepair/repair.pem`; solo `repair`, solo en `ttySC0` y con `users.@policy[0].repair`
(`on` por defecto). El nonce vive en la transacción PAM: cada reto vale una vez y no hace
falta hora fiable. Opciones: `user=`, `tty=`, `pubkey=`, `registry=`, `debug`.
`/etc/pam.d/passwd` pasa de `files` a `pam`. `netmng auth`: líneas de `repair` en `other` y en
`login` con TACACS+ y RADIUS; atajo local para uid < 500 en `login`, `ssh` y `web`; el método
local borra su fichero de pila en `method_init` y desaparece `auth_default`.

**Acceso de producción (`4e12889`, usuario; zlib `91750ac` y `852f344`)**:
- **Dos pares de claves distintos**: aprovisionamiento (privada en el servidor de producción;
  pública SSH Ed25519 `noxium-provision`,
  `SHA256:sPPO9yEZf+hkmK7Or2Aud9NDRKUpZtVC7gqOoN9exbE`, en `/etc/noxrepair/provision.pub`, la
  instala `pam/Makefile`; no va en el `registry`) y reparación (privada en el servidor de
  seguridad; pública en `/etc/noxrepair/repair.pem`). Pública desde la privada: `ssh-keygen
  -y -f`; si no lee el `.pem`, `openssl pkey -pubout` y `ssh-keygen -i -m PKCS8`. Huella:
  `ssh-keygen -lf`.
- `netmng users`: `repair:x:0:0:repair:/home/repair:/bin/sh` y `repair:*:1:...`, detrás de root
  (para que `getpwuid(0)` siga siendo root); `repair` en `old_users`. `repair_sync()`: sin
  aprovisionar copia `provision.pub` a `/home/repair/.ssh/authorized_keys` (0700/0600, solo si
  cambia); aprovisionado la borra (y la copia `-`) y deja el `registry` en 0600.
- `misc/source/provision.c`: `status` (`provisioned`, o `not provisioned:` con lo que falta o
  `ready`; sin permiso, `cannot read registry`); `done` (root; número de serie distinto de
  `LB2-XXX`, UNESA distinto de `XAGW99922000000001MO`, tantas MAC como `sys.hw.eths` (0-2)
  válidas, no multicast, no ceros, distintas entre sí y de las de relleno `B4:37:D1:E0:00:00`
  y `:01`, leídas con `wuci_get` porque `registry_mac()`/`registry_unesa()` devuelven el
  relleno si falta la clave (`8cd7b8c`), y `admin_hash` `$…`; escribe primero `provisioned='yes'` y lo relee, `chmod 0600`,
  `netmng users restart`, `fsync`); `reopen <serie>` (RMA: vuelve a `provisioned='no'` y
  `netmng users` repone la clave de producción, común a todos; solo root con el terminal de
  control en `/dev/ttySC0`, mirado con el `tty_nr` de `/proc/self/stat` contra el `st_rdev`
  de `/dev/ttySC0`, y el número de serie como confirmación; `LOG_WARNING`). `SEEK_REG_PROVISIONED` en `registry.h`.
- zlib: `wuci_set` hace que el temporal herede el modo del destino (**antes lo dejaba en 0644
  y cada escritura del `registry`, como la de `upgradefw` tras actualizar, deshacía el 0600**);
  `file_fsync (path, dir)` nuevo; `file_create` con `open` + `fchmod` + `fdopen`, sin instante
  en 0644.

**Fallos de las pruebas en placa (2026-10-26), arreglados**:
- Web, Add User y Add User Key no hacían nada: `<? echo "$X" ?>` metía un salto de línea dentro
  de la cadena JS. Pasa a `<? printf "%s" "$X" ?>` en `access-users.sh` y `access-ssh.sh`
  (`d5ffbdd`, Claude).
- `pam_noxrepair` no leía ninguna opción (no se usaba lo que devolvía `pass_token` para
  `config`): `repair off` se ignoraba. Y si no leía el número de serie usaba `LB2-XXX`; ahora
  registra `cannot read serial number` y falla (`868cb2f`, cambios del usuario).
- `provision reopen` siempre decía `only allowed from the repair console`: `ttyname` sobre
  `/dev/tty` devuelve `/dev/tty`. Pasa a `tty_nr` (`868cb2f`).
- `root:*` fallaba en la imagen `-dev`: normal, allí root lleva `ROUTEX_DEV_ROOT_HASH`. La
  sesión web sigue al cerrar el navegador: es HTTP Basic, al hilo 6.
- **Arranque (2026-10-27)**: `zinit` llamaba a `usrn_init()` (`netmng users start`) en
  `z_init()`, antes de `parameters init`; sin running, `netmng users` dejaba solo `routex` y
  **borraba las demás cuentas y sus `/home`**. Fallo de `c12368b` (antes `usrn.sh` no
  dependía de la configuración). Pasa a `z_init_daemons()` tras `parameters init`; en modo
  test no se llama (`8cd7b8c`, Claude). De paso, `registry_unesa()` leía `SEEK_REG_HWID` en
  vez de `SEEK_REG_UNESA` (los traps llevaban el HWID).
- El hash de `routex` lo genera la B4J; en la prueba se copió del `shadow` de un usuario
  creado con `mod_users`, y entra con la contraseña de ese usuario.

**Flujo de la B4J** (lo cambia el usuario): SSH como `repair` con la privada de producción
(Ed25519 necesita el fork de JSch de mwiede, `com.github.mwiede:jsch`; guardar la huella de
host del equipo en la base de datos); comandos `uci` sobre el `registry`, con `admin_hash`
**entre comillas simples** (lleva `$`); OEM; `provision done` y esperar `OK`; comprobar que la
clave ya no entra y que `routex` entra con la contraseña de la etiqueta; imprimir la etiqueta.
Si falla a mitad, el equipo sigue sin aprovisionar y se repite. Sin `from=`, la protección
depende de que la privada no salga del servidor (mejor HSM o YubiKey; si se puede, una por
estación) y de que nada salga de fábrica sin `provision done`.

## Pruebas en placa

**Hechas (2026-10-26/27, usuario), OK**: `routex` con el hash del `registry`; Add User y Add
User Key en la web; el reto lleva el número de serie real (`1022000001`); con `repair off` no
se ofrece reto y con `on` el reto firmado entra; `provision reopen 1022000001` desde `ttySC0`;
`upgradefw` conserva el 0600 del `registry`; `provision done` con UNESA y MAC; el arranque crea
todas las cuentas de `startup.xml`; cuenta `dev` por SFTP. Lista completa:

- Primer arranque: `root:*`; `routex` entra con el hash del `registry`; sin
  `/home/root/.ssh/authorized_keys`; `repair` detrás de root; `login root` en `ttySC0`, `ssh
  root@` y la web con root fallan; sin getty en `tty1`.
- Cuentas: un `operator` entra por SSH y no puede `exec`; `password` en consola y web; último
  `admin` protegido; `user delete` borra `/home` y la siguiente alta reutiliza el uid; web con
  Apply y el selector de SSH.
- Producción: sin aprovisionar, `repair` entra con la clave y nunca con contraseña (`-g`); tras
  `provision done` no entra y el `registry` queda en 0600, también tras una actualización;
  `provision reopen` desde `ttySC0` sí y por SSH no.
- `pam_noxrepair`: reto firmado entra; el mismo reto no vale dos veces; fuera de `ttySC0` no;
  con `repair off` no se ofrece.
- `routex-image` no se construye con `debug-tweaks` en `local.conf`; `rz`/`sz` siguen en la
  consola.

Fuentes del análisis inicial: imagen `rootfs-20261019092005`, recetas de poky, meta-renesas y
meta-noxium `8054985`, apps `eda7ab6` (PR #22). Documento para colaboradores "Routex W5:
usuarios, roles y credenciales (CRA)": https://claude.ai/artifact/WWsxbUQfXdAsxBimb6spco.
