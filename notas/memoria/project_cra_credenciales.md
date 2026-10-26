---
name: project-cra-credenciales
description: CRA hilo 1 (Anexo I parte I b, d, j) — credenciales por defecto y accesos de depuración del W5; hallazgos del 2026-10-19 (hashes comunes en usrn.sh, debug-tweaks, u-boot interrumpible), diseño propuesto y diffs de Yocto sin aplicar
metadata:
  type: project
---

**Estado (2026-10-25): fase 1 de las apps en la rama `usuarios-uci` (`c12368b`, PR por abrir, sin probar; ver "Fase 1"); `pam_noxrepair` ya en la rama (`9af4a68`). 2026-10-26: acceso de producción completo en la rama, sin probar (`91750ac`, `852f344`, `4e12889`; ver "Acceso de producción en la rama"); también dropbear con `-g` y sin `-w` en meta-noxium (`6548876`, `47f0f4a`, ver "Aplicado").** Antes (2026-10-21): **Diffs de Yocto 1 a 5 aplicados en meta-noxium** (visto bueno del
usuario), con `bitbake -p` limpio y `routex-image` construida y revisada (ver "Aplicado").
**El 6 (u-boot) pasa al hilo 5.** Los cambios de las apps (usuarios y roles, `usrn.sh`) irán
en una rama con PR cuando se cierre el modelo de usuarios, que el usuario consulta con sus
colaboradores. Mientras tanto, `usrn.sh` sigue poniendo el hash común a root en el primer
arranque: la imagen sola no basta.
 Hilo madre: [[project-cra]]. Requisitos: Anexo I parte I letras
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

**Decisiones del usuario (2026-10-21), cierran el modelo de usuarios** (también en el
documento para los colaboradores, "Routex W5: usuarios, roles y credenciales (CRA)",
https://claude.ai/artifact/WWsxbUQfXdAsxBimb6spco):
- **Cinco roles**: `admin` (todo), `operator` (como `monitor` más reset, reboot, halt,
  conmutación de SIM y diagnósticos; no configura), `monitor` (consulta y diagnósticos),
  `at` (solo `console_at`) y `support` (shell y `su` a root; el usuario lo llama `support`,
  no `soporte`).
- `routex` sigue siendo el administrador inicial. **Sin modo de solo lectura** para `admin`.
- **El hash de `routex` va en el `registry`**, con el número de serie y las MAC (sustituye
  a lo de un fichero aparte del punto 3). Condiciones: `registry` solo para root y el hash
  fuera de exportaciones, SNMP (`utnoxiumRoot.c` lee campos del `registry`) y web.
- **Lista de contraseñas: opción de proyecto.** Grandes clientes: forma de entrega acordada
  (normalmente, la lista a su responsable de seguridad). Venta ocasional: solo la etiqueta.
- **El atributo de rol de RADIUS/TACACS+ lo propone Noxium.** Propuesta: TACACS+ con un AV
  propio `nox-role=<rol>` (alternativa `priv-lvl` 15/7/1 → `admin`/`operator`/`monitor`);
  RADIUS con `Class` = `nox-role=<rol>` o un VSA si hay número de empresa de IANA
  (alternativa `Service-Type`). Rol desconocido = `monitor`; `support` nunca por AAA.
- **Interesa el aprovisionamiento automático** (nivel 3).
- **Caducidad de `support`: 24 h** por defecto.
- **Sincronización UCI → `passwd`/`group`/`shadow`: solo se escribe si cambia** (pregunta
  del usuario). Se genera en memoria, se compara y, si es igual, no se toca: sin desgaste
  de la eMMC en cada arranque, sin fechas cambiadas y con un log que solo recoge cambios
  reales. Una diferencia sin cambio de configuración (edición a mano) se corrige con aviso.
- **PEN de IANA de Noxium: 27937.**
- **El rol del AAA llega por PAM (`USER_ROLE_ENV`)**, preferencia del usuario: `libnss-ato`
  fue una solución rápida para un caso concreto. Lo que hay en los módulos (meta-noxium
  `meta-upgrades-scarthgap`):
  - `pam_tacplus` (1.6.1, `3253d61`) ya exporta cada AV de la autorización al entorno de
    PAM, en mayúsculas y con `-` → `_`: un AV `nox-role=admin` llega como `NOX_ROLE=admin`.
    Es lo que esperaba el `USER_ROLE_ENV` a medias de `auth.c`. Sin parches.
  - `pam_radius` (2.0.0, `d802da7`) solo exporta `Management-Privilege-Level` (RFC 5607,
    atributo 136) como `Privilege=N`, con la opción `privilege_level`, y sin el atributo
    **rechaza** el acceso. No exporta `Class` ni VSA.
  - **Propuesta**: TACACS+ con el AV `nox-role`. RADIUS, fase 1 con
    `Management-Privilege-Level` (15 → `admin`, 7 → `operator`, 2 → `at`, 1 → `monitor`),
    sin parches; fase 2 opcional, VSA de Noxium (PEN 27937) `nox-role` con un parche
    pequeño a `pam_radius`.
  - **El rol no se fía de una variable de entorno sola.** lighttpd (`mod_authn_pam`) no
    pasa el entorno de PAM a los CGI, y una variable no prueba nada. En la fase de cuenta,
    un módulo nuestro (o `pam_exec`, que recibe el entorno de PAM) valida el rol y lo deja en
    un registro de root en `/run`, por usuario. La consola y la web leen el rol de ahí.
    Rol desconocido = `monitor`; `support` nunca por AAA.
  - **`libnss-ato` sigue haciendo falta**, porque login y dropbear necesitan la entrada de
    `passwd` antes de autenticar, pero mapeada a una **cuenta neutra sin privilegios**, no
    a `routex` (uid 2000) como hoy: la consola concede escritura por uid.
- Abierto: lista exacta de comandos de `operator` y de diagnósticos (la prepara el usuario).

**Decisiones del usuario (2026-10-21, tercera tanda)**:
- **Cuenta `repair` con desafío-respuesta: sí** (punto 1 de abajo).
- **Caducidad gestionada por la consola y la web: sí.** El cambio obligatorio en el primer
  acceso es opción de proyecto. Propuesta: en el `oem.xml` del cliente, porque es política
  del cliente y no del hardware (el `registry` es la identidad del equipo, y en el código
  fijo no se podría cambiar por proyecto).
- **Política por rol: sí.** El `admin` puede subir la longitud mínima, nunca bajarla de 14
  (`admin`, `support`) ni de 12 (el resto).
- **Usuarios SNMPv3 con rol: sí.** Pregunta del usuario: qué pasa si el rol y el permiso de
  SNMP no coinciden (por ejemplo rol `admin` con `ro`). Propuesta: **quitar el campo `rw`/`ro`
  y derivar el permiso del rol**, para que no haya incoherencias. Los usuarios SNMPv3 siguen
  siendo entradas aparte de las cuentas de login, porque USM necesita su propia frase de
  paso en claro (cifrada con `cry`) y no se puede sacar del hash de la contraseña. Vistas
  VACM: `monitor`, lectura; `operator`, lectura y escritura solo en los OID de mando (reboot,
  reset, conmutación de SIM, diagnósticos); `admin`, todo; `at` y `support`, sin SNMP.
- **La web con sesiones va al hilo 6.**
- **DES fuera de SNMPv3**: rama `snmp-sin-des` (`dd1d695`), **fusionada (PR #24) y probada en
  placa** (2026-10-21; la consola dice que DES no se admite). **3DES de DMVPN**: DMVPN es código muerto (`vpnvisor` no se compila y está
  pendiente quitarlo entero, `pendiente.md`); se propone quitar DMVPN completo en vez de solo
  el 3DES. Sus valores de fábrica (`3des`, `md5`, `sha1`, `modp1024`) también estaban
  obsoletos.
- **`monitor`**: pura consulta, de estado y de configuración; navega libremente por todos
  los menús de la consola y todas las páginas de la web. **`operator`**: lo mismo, más
  reboot, reset, halt, conmutación de SIM y cualquier diagnóstico. Ojo: "ver la
  configuración" no puede incluir secretos (contraseñas, PSK, claves): para `monitor` y
  `operator`, ocultos, como ya hace la consola con `obfuscate()`.
- **Canales por cuenta y red de origen (punto 5): se abandona por ahora**, con posible
  revisión: en otro proyecto exigieron distinguir acceso local y remoto, e incluso un comando
  para inhabilitar los accesos locales una vez instalado y en operación. Mientras tanto,
  roles más el filtro de acceso de gestión (R.77). `pam-plugin-access` no hace falta.
- **Bloqueo del último `admin` (punto 6): mitigaciones aceptadas** (bloqueo temporal,
  filtro de acceso de gestión, cuentas del AAA y vuelta a fábrica).
- **RADIUS: correspondencia aceptada** (`Management-Privilege-Level` 15/7/2/1 →
  `admin`/`operator`/`at`/`monitor`, rechazo sin el atributo). **El VSA propio (PEN 27937)
  queda para más adelante, sin abandonarlo**: abre la puerta a un diccionario de
  atributos de Noxium más amplio que el rol.
- **DMVPN fuera entero** (usuario, 2026-10-21: "si hay que meterlo de nuevo se reharía por
  completo"): rama `quitar-dmvpn` (`00e733d`), **fusionada (PR #25) y probada en placa** (2026-10-21:
  ni rastro de DMVPN en la web ni en la consola). Borra `vpnvisor/`,
  `vpn-dmvpn.sh`, `mod_dmvpn` y sus referencias en la consola, `apply.sh`, `status-vpn.sh`,
  `wan_mob.c` y el paquete `dmvpn` de los XML 0.1.0 (los del i.MX287 no se tocan; la MIB
  antigua `NOXIUM-MIB.txt`, que no se instala, tampoco). Las 23 apps compilan.
- **Diff 8 aplicado (2026-10-21, visto bueno del usuario): fuera `openssl-ossl-module-legacy`**, meta-noxium `9c2b808` (con push), `routex-image` construida (`rootfs-20261021161852`, `/usr/lib/ossl-modules/` vacío); la prueba en placa de PPP con CHAP e IPsec la hace Nacho (previsto el 2026-10-22). Quién intenta
  cargar el proveedor `legacy`:
  - `pppd` 2.5.0 (`PPP_crypto_init()` en `crypto.c`): no comprueba el resultado; sin
    `legacy` sigue el proveedor por defecto (MD5 de CHAP). Solo se perdería MS-CHAP
    (MD4/DES), que no se ofrece.
  - strongSwan 5.9.14 (`openssl_plugin.c`): `load_legacy` vale `yes` por defecto y luego
    carga `default` explícitamente; sin `legacy` siguen AES y SHA-2.
  - Nada más en las apps (DES y 3DES ya fuera). En `routex-image.bb`, descomentar
    `BAD_RECOMMENDATIONS += "openssl-ossl-module-legacy"`. Probar en placa una conexión
    móvil por PPP con CHAP y un túnel IPsec.

**Hora sin RTC (usuario, 2026-10-21)**: el W5 no tiene RTC. Al arrancar, poky
(`bootmisc.sh`) pone la hora de `/etc/timestamp` (último apagado limpio o fecha de la
imagen), y luego llega la buena por NTP (`ntpSYNCed`, `zcrond/sched_task_sync.c`), por la red
móvil (`netSYNCed`, `wan_mob.c`) o por el navegador (`webSYNCed`). Las marcas de "hora
fiable" ya existen en la memoria compartida.
- **Caducidad**: con el reloj atrasado se aplica tarde y con el adelantado obliga a cambiar
  antes de tiempo, pero nunca deja fuera a nadie, porque se pide cambiar y no se deniega.
  La fecha del último cambio solo se guarda con hora fiable; si no la hay, se completa al
  sincronizar.
- **`support` (24 h)**: se cuenta también con el tiempo desde el arranque (`CLOCK_BOOTTIME`)
  y caduca con lo primero que llegue. Tras un reinicio sin hora fiable queda bloqueada.
- **Que el reloj no retroceda entre arranques**: guardar la hora cada hora desde `zcrond`
  (al estilo de `fake-hwclock`), no solo al apagar.
- **Más serio, fuera de este hilo**: validar certificados (R.189, R.193-195), la hora UTC de
  los logs (R.160) y las marcas de tiempo de datos firmados (R.192) necesitan hora fiable.
  Recomendación: RTC con batería o supercondensador en el hardware definitivo (U15), si
  se puede; si no, documentarlo en el análisis de riesgos.
- **Hora del navegador** (`index.html` → `webif/source/cgi-client-date.c`): funciona.
  `fun_strstr()` devuelve el carácter siguiente a la coincidencia, no el principio como
  `strstr()`; no confundirse. Solo actúa si en ese arranque no ha llegado otra hora. Detalle:
  `MIN_DATE_VALUE` está en segundos y se compara con milisegundos, así que no filtra. Es una
  hora que pone el cliente y hoy vale para cualquier usuario autenticado. Propuesta, para la
  fase 3: nunca cuenta como hora fiable (los logs marcan "hora no fiable"); solo un `admin`;
  solo hacia delante respecto a la última hora guardada; queda en el log con usuario, origen
  y salto (R.160); desactivable desde el `oem.xml` (desactivada para ENEL); NTP y la red
  móvil la corrigen al llegar.

**Fase 1 (2026-10-22): rama `usuarios-uci` subida (`c12368b`), PR por abrir**
(https://github.com/froca2/routex-rz-apps/pull/new/usuarios-uci). Compila entera; **sin probar
en placa**. Contenido:
- `usrn.h`, `usrn_role.c` (`usrn_name_ok()` lee `/etc/passwd` con `fgetpwent`), `usrn_pwd.c`
  (`-lcrypt`), `usrn_init.c` (llama a `netmng users start`); fuera `usrn.sh`.
- `netmng/source/users.c`: genera passwd/group/shadow/gshadow solo si cambian; sin cuentas,
  `routex` como admin; borra la clave comun de root antigua; al quitar una cuenta borra su
  `/home` (`nftw`). `init_sshd.c` con las cuentas de UCI.
- Consola: escritura y `exec` por gid `admin` (`cli.groupid`, `z_mod.c`; ya **no** es CRLF);
  menu `users` (`mod_users.c`): `user <n> <rol>`, `user <n> password` (sin eco, con `exec`),
  `user <n> enable`, `user delete`, `policy minadmin|minuser` y `password` (la propia, al
  momento, via `noxpass -c`). Siempre un `admin` habilitado con contrasena (vale la del
  `registry` para `routex`); la cuenta en uso no se borra, deshabilita ni cambia de rol.
- `noxpass [-c] <cuenta>` (stdin, politica, hash cifrado en UCI, fecha solo con hora fiable,
  `netmng users restart`) y `noxpass -H <rol>` (hash cifrado y fecha para la web).
- Web: `access-users.sh` sustituye a `access-password.sh` (contrasena propia para toda cuenta
  local; tabla y politica para `admin`; rol de la sesion leido de UCI, nunca del formulario);
  `access-ssh.sh` con la lista real de cuentas (y arreglado `["$key_old"`, que impedia validar
  la clave). `apply.sh`: caso `users` (`netmng users` y despues `sshd`).
- Paquete `users` (`routex` admin, politica 14/12) en `0.1.0_factory.xml` y `0.1.0_oem_DEF.xml`;
  fuera `files/source/root-ssh`.
- Provisional: usuarios del AAA = `admin` en la web, como en la consola (fase 4). Al subir de
  rol con contrasena corta solo se avisa. Falta la ayuda Markdown de la pagina de usuarios.
- Probar en placa: primer arranque con `routex` y el hash del `registry` y sin
  `/home/root/.ssh/authorized_keys`; alta de un `operator` con contrasena (entra por SSH, no
  puede `exec`, `password` le funciona); ultimo `admin` protegido; web con Apply y selector
  de SSH; `user delete` borra `/home` y el uid se reutiliza.
El acceso de produccion (`repair`, su clave SSH, `provision done` y el desafio-respuesta por `ttySC0`) lo
programa el usuario; Claude ayuda con el diseño y revisa su codigo. Contrasena y clave
comunes de root: se quitan (usuario, 2026-10-21; la herramienta B4J aun no las usa).

**`pam_noxrepair` (usuario, `9af4a68` en `usuarios-uci`, 2026-10-25, sin probar)**: paquete
`pam` nuevo (`pam/source/pam_noxrepair.c`). Reto `noxrepair-v1 <serie> <nonce hex>` firmado
con Ed25519 por Noxium y comprobado con la clave pública `/etc/noxrepair/repair.pem`; solo
para `repair` en `ttySC0` y con la opción `repair` de la `policy` de `users` (`on` por
defecto, R.185). El nonce vive en la transacción PAM: cada reto vale una vez y no hace falta
hora fiable. Opciones del módulo: `user=`, `tty=`, `pubkey=`, `registry=`, `debug`.
`/etc/pam.d/passwd` pasa de `files` a `pam`. `netmng auth`: líneas de `repair` en `other` y
en `login` con TACACS+ y RADIUS, y atajo local para uid < 500 en `login`, `ssh` y `web`.
`repair.pem` ya es la clave de producción (`4e12889`, 2026-10-26). Falta la herramienta de
firma de Noxium y decidir dónde se guarda la privada.

**Acceso de producción en la rama (2026-10-26, `usuarios-uci`, sin probar en placa)**:
- **Dos pares de claves de `repair`, distintos (comprobado)**:
  - **Aprovisionamiento**: la privada en el servidor de producción (B4J). La pública, SSH
    Ed25519 `noxium-provision`, `SHA256:sPPO9yEZf+hkmK7Or2Aud9NDRKUpZtVC7gqOoN9exbE`, va en
    la imagen, en `/etc/noxrepair/provision.pub` (`pam/source/etc-noxrepair/`, la instala
    el `pam/Makefile`). **No va en el `registry`**: tiene que estar antes de que entre la
    B4J, que es quien lo rellena; las actualizaciones no tocan el `registry` (no se podría
    rotar) y no es identidad del equipo.
  - **Reparación**: la privada en el servidor de seguridad (herramienta de firma). La
    pública Ed25519 en `/etc/noxrepair/repair.pem`, para `pam_noxrepair`.
  - Pública desde la privada: `ssh-keygen -y -f <privada>`; si no lee el `.pem`, `openssl
    pkey -pubout` y después `ssh-keygen -i -m PKCS8`. Huella: `ssh-keygen -lf`. En la B4J,
    Ed25519 necesita el fork de JSch de mwiede (`com.github.mwiede:jsch`), no el original.
- **`netmng users` (`4e12889`)**: genera `repair:x:0:0:repair:/home/repair:/bin/sh` y en
  `shadow` `repair:*:1:...`, detrás de root para que `getpwuid(0)` siga siendo root;
  `repair` está en `old_users`, así que nunca se copia como línea ajena. `repair_sync()`:
  sin aprovisionar crea `/home/repair` y `.ssh` (uid 0, 0700) y copia `provision.pub` a
  `authorized_keys` (0600, `file_update`: solo si cambia); aprovisionado lo borra (y la
  copia `authorized_keys-`) y deja el `registry` en 0600 si no lo estaba. `usrn_name_ok()`
  rechaza `repair` como cuenta local. Dropbear con `-g` niega la contraseña a uid 0 y
  acepta la clave (falta probarlo). Opcional: opciones `no-port-forwarding`, `from="<red de
  fábrica>"`… delante de la clave; hoy se copia tal cual.
- **`provision` (`4e12889`, del usuario sobre el template)**: como el diseño de abajo, con
  `fsync` tras escribir en `done` y `reopen`; `reopen` mira el terminal de control
  (`open ("/dev/tty")` + `ttyname`), no stdin, que desde SSH se redirige con
  `< /dev/ttySC0`; `status` sin permiso para leer el `registry` dice `cannot read
  registry`. `SEEK_REG_PROVISIONED` en `registry.h`.
- **zlib**:
  - `wuci_set` (`91750ac`): el temporal hereda el modo del destino. **Antes lo creaba en
    0644 y el `rename` lo dejaba así: cada escritura del `registry` (`upgradefw` tras cada
    actualización) deshacía el 0600 y dejaba legible el `admin_hash`.**
  - `file_fsync (path, dir)` (`91750ac`): `fsync` del fichero y de su directorio. Hace falta
    porque `wuci_set` no hace `fsync` y escribe por `rename`.
  - `file_create` (`852f344`): `open` con el modo + `fchmod` + `fdopen`, en vez de `fopen` y
    `chmod`, para que no haya un instante en 0644.
- `netmng auth` (usuario): el método local borra su fichero de pila en `method_init` y
  desaparece `auth_default`.
- **Probar en placa**: la B4J entra como `repair` con la clave sin aprovisionar; tras
  `provision done` deja de entrar y el `registry` queda en 0600 (también tras una
  actualización); `provision reopen` desde `ttySC0` la repone y por SSH se rechaza; qué
  devuelve `ttyname` en `ttySC0` (puede ser `/dev/console`).

**Comando `provision` (diseño del 2026-10-25, template de Claude; programado por el usuario,
ver arriba)** en `misc/source/provision.c`, al estilo de `noxpass.c`:
- `provision status`: `provisioned`, o `not provisioned:` con lo que falta o `ready`.
- `provision done` (root): exige número de serie distinto de `LB2-XXX` y hash `$…` en
  `registry.@device[0].admin_hash`; escribe primero `registry.@device[0].provisioned='yes'`
  (y lo relee: si falla algo después, `netmng users` ya no repone la clave al arrancar),
  `chmod 0600` del `registry` y `netmng users restart`, que quita la clave de `repair` (un
  solo dueño del `authorized_keys`).
- `provision reopen <serie>` (decidido con el usuario, 2026-10-25), para RMA y reparación en
  Noxium: vuelve a sin aprovisionar y `netmng users` repone la clave de producción, **común a
  todos los equipos**. Por eso solo como root, con el terminal de control en `/dev/ttySC0` (es
  decir, tras el desafío-respuesta; por SSH se rechaza) y con el número de serie del
  `registry` como confirmación. Escribe `provisioned='no'` (queda constancia), registro con
  `LOG_WARNING`. No frena a root, que puede editar el `registry` a mano: es el procedimiento
  y deja rastro. Alternativa descartada por ahora: reaprovisionar las RMA desde la B4J por
  `ttySC0`, sin reabrir la clave (más limpio, más trabajo en la herramienta).
- Por decidir: si `reopen` borra también el `admin_hash` (recomendado si un equipo de RMA
  puede ir a otro cliente; hoy comentado como TODO); si `done` comprueba también la MAC de
  relleno y el UNESA (por ahora no: basta número de serie y hash).

**Decisiones de la fase 1 (usuario, 2026-10-22)**:
- **Quién cambia contraseñas**: un `admin`, la de cualquier cuenta; las demás, solo la suya y
  dando la actual. `console` es 06755 y hace `setuid(0)` tras guardar el uid real
  (`console/source/main.c`), y los CGI corren como root: `noxpass` no lleva setuid y la
  comprobación la hace quien lo llama.
- **La línea uid 0 de `repair` la genera `netmng users`** (`users.c` la trata como suya, no
  como ajena; hoy `passwd_line_ours()` la copiaría tal cual).
- **Al borrar una cuenta** se borra `/home/<nombre>` y el uid nuevo es el primero libre de
  2000-2999.
- `usrn_name_ok()` pasa a leer `/etc/passwd` (`fgetpwent`) en vez de `getpwnam()`, que con
  `libnss-ato` resuelve cualquier nombre (en la fase 4 rechazaría todos los nuevos).
- `shadow` y `gshadow` en 0400, `passwd` 0644: igual que la imagen (`rootfs-20261021161852`).
- **Los XML 0.1.0 (factory, oem, startup) están por decidir**: lo que hay son restos de otros
  proyectos y de laboratorio, sin compatibilidad hacia atrás. En esta rama solo se añade
  `users`; su limpieza es otra tarea con criterios de seguridad. Ejemplo: el paquete
  `remote` trae contraseña y **clave SSH privada de SFTP comunes** (servidor de pruebas
  192.168.0.100); SNMP lee y escribe esa contraseña (`utnoxiumRoot.c`). En los proyectos el
  servidor es del cliente y Noxium le da la clave pública: con el CRA, **una por equipo**
  (hilo 6, [[project-cra]]).
- **Clave pública en la etiqueta** (pregunta del usuario, 2026-10-22): se puede, no es secreta.
  El par se genera en el equipo, así que la B4J entra con `repair`, lee la pública, la guarda
  en la base de datos y después imprime. Formato: QR con la clave completa y la huella
  `SHA256:` en texto. No es la única vía: lista por número de serie al cliente, y consola y
  web la muestran. Es la de fábrica: si se rota, la buena es la del equipo.

**Plan de implementación en las apps (propuesta del 2026-10-21), una rama y una PR por fase**:
1. **Cuentas en UCI** (`usuarios-uci`): paquete `users` (secciones `user`: `name`, `role`,
   `enable`, `expire`, `uid`, `hash` cifrado con `cry`, fecha del último cambio e historial;
   sección `policy`: mínimos, historial, caducidad, cambio en el primer acceso) y servicio
   `netmng users` que genera `passwd`/`group`/`shadow` solo si cambian y sustituye a
   `usrn.sh` (fuera los hashes fijos). `routex` sin hash en UCI usa el del `registry`.
   Comandos `user ...` en la consola y página web de usuarios, que sustituye a *Password* (y
   arregla el fallo de `$FORM_admin_pass`). El `factory.xml` 0.1.0 trae solo `routex`.
   **Incluye el acceso de producción** (decidido el 2026-10-21): cuenta `repair` con la clave
   SSH pública de producción de Noxium, válida solo mientras el equipo no está aprovisionado,
   y el comando que lo marca como aprovisionado. Tiene que llegar a la vez que se quita la
   contraseña común de root, para que la herramienta B4J no se quede sin acceso.
   **Esquema propuesto para la fase 1 (2026-10-21, sin aprobar)**:
   - La configuración en marcha vive en `/etc/config` (`NXSET_RUNNING_DIR`) y la exportación
     lleva todos sus paquetes, así que `users` viaja solo en `.nox` y `oem.xml`.
   - Paquete `users`:
     ```
     config policy
     	option min_admin '14'
     	option min_user '12'
     config user
     	option name 'routex'
     	option role 'admin'          # admin, operator, monitor, at
     	option enable 'on'
     	option uid '2000'
     	option hash ''               # vacio en routex: el del registry
     	option changed '2026-10-21'  # ultimo cambio de contrasena
     ```
     El historial, la caducidad y el cambio en el primer acceso se añaden en la fase 3.
     `changed` solo se escribe con hora fiable (`ntpSYNCed` o `netSYNCed`).
   - Grupos de rol con gid fijos: `admin` 2000 (ya existe), `monitor` 2001 (hoy `guest`),
     `at` 2002, `operator` 2003, `support` 2004. uid de las cuentas en 2000-2999.
   - **En la fase 1 la consola pasa ya a decidir la escritura por grupo** (`gid` `admin`),
     no por uid 2000 (`z_mod.c`). Si no, un segundo `admin` no podría configurar nada. El
     resto de roles se aplica en la fase 2.
   - `repair`: entrada uid 0 con contraseña `*` (como un `toor`), shell `/bin/sh`. La clave
     pública de producción va en el paquete de apps. `netmng users` pone el
     `authorized_keys` de `repair` solo si el `registry` no tiene `provisioned='yes'`.
   - Comando de producción `provision done`: comprueba que el número de serie no es el de
     relleno y que hay hash de `routex` en el `registry`, escribe `provisioned='yes'`, pone
     el `registry` en 0600 y quita la clave de `repair`.
   - root queda `*` siempre (lo de `support` es de la fase 5). `usrn.sh` desaparece.
   - Las cuentas `guest` y `at` actuales desaparecen al sincronizar si no están en UCI. Solo
     afecta a los prototipos.
2. **Roles en consola y web**: permiso por grupo (no por uid), `usrn_get()` con la tabla de
   capacidades, comprobación en el servidor de la web, secretos ocultos para `monitor` y
   `operator`.
3. **Política, caducidad e inactividad**: longitudes por rol, historial, caducidad y cambio
   en el primer acceso (consola y web); `pam_faillock` (diff de Yocto) en las pilas de
   `netmng auth`; cierre por inactividad en la consola y `-I` en dropbear.
4. **Rol del AAA por PAM**: registro de root en `/run` desde la fase de cuenta,
   `libnss-ato` a una cuenta neutra, `privilege_level` en `pam_radius`.
5. **`support` y `repair`**: habilitar con caducidad, `su` con `pam_wheel`, y el
   desafío-respuesta por `ttySC0` (módulo PAM propio y herramienta de firma).
6. **SNMPv3 por rol**: fuera el `rw`/`ro`, vistas VACM por rol.

**`registry`**: lo crea el paquete de apps (`config/Makefile`, objetivo `registry`) con
valores de relleno (`LB2-XXX`, MAC `B4:37:D1:E0:00:00`) y modo 0644. Las actualizaciones no lo
pisan: los `fotas/*/Makefile` excluyen `usr/local/parameters`. Con el hash dentro hay que
pasarlo a 0600 (lighttpd y los demás leen como root). SNMP solo publica campos concretos
(`utnoxiumRoot.c`, sin escritura), y el hash no se publicará. **Pregunta al usuario: cómo
escribe hoy producción el número de serie y las MAC reales en el `registry`** (herramienta,
script, a mano), para añadir el hash en el mismo paso.

**Producción (usuario, 2026-10-21)**: el `registry` lo escribe una **herramienta de
producción en B4J** que trabaja con la base de datos de producción: asigna número de serie,
código UNESA y MAC y, si el equipo sale con perfil OEM, lo aplica. Habrá un paso nuevo para
el hash de `routex`, y el usuario cuenta con una refactorización amplia de esa herramienta
por el CRA. Lo que le toca:
- **Generar la contraseña** con un generador aprobado (R.192): en Java, `SecureRandom` con
  el algoritmo `DRBG` (NIST SP 800-90A, Java 9 o posterior). 16 caracteres, cuatro clases.
- **Calcular el hash SHA-512 crypt** (`$6$`) en la herramienta (Java no lo trae; por
  ejemplo `Sha2Crypt.sha512Crypt` de Apache Commons Codec) y mandar al equipo solo el hash.
  La contraseña va a la etiqueta y, si el proyecto lo pide, a la lista del cliente.
- **Escribirlo en el `registry`** por la misma vía que el número de serie: hoy la herramienta
  **entra por SSH como root** (con la contraseña común que pone `usrn.sh`) y ejecuta comandos
  `uci` (el `registry` tiene esa sintaxis). Al quitar esa contraseña (fase 1) la herramienta
  dejaría de entrar, así que el acceso de producción tiene que llegar en la misma fase.
- **Propuesta de acceso de producción**: mientras el equipo está **sin aprovisionar**, la
  cuenta `repair` admite por SSH una **clave pública de producción de Noxium** que viene en la
  imagen; la privada está solo en el servidor de producción. La herramienta entra con esa
  clave (JSch, de Java, lo admite), escribe el `registry` y la configuración OEM, y termina con
  un comando que marca el equipo como **aprovisionado**. Desde entonces la clave deja de
  valer por SSH y `repair` solo entra por `ttySC0` con desafío-respuesta. La vuelta a fábrica
  no vuelve a abrirlo: el `registry` no se borra. No hay ninguna contraseña común. Un equipo
  que saliera sin aprovisionar llevaría el número de serie de relleno (`LB2-XXX`), y la
  herramienta debe impedir que pase el control de calidad. **Aceptado por el usuario
  (2026-10-21), va en la fase 1.** La herramienta B4J cambia de contraseña a clave y añade el
  paso final de "aprovisionado".
- En la serie, también grabará la OTP (JTAG bloqueado, claves del arranque seguro).

**Pendiente de decidir (2026-10-21)**. Para empezar la rama de las apps:
1. **Cuenta `repair` por `ttySC0` con desafío-respuesta** (propuesta del 2026-10-21): viene
   en la imagen y no en UCI, así que el cliente no puede romperla; `pam_access` la limita a
   la tty `ttySC0` y queda fuera de las pilas `sshd` y `web`; da shell y root, con registro.
   La credencial es un reto (número aleatorio y número de serie) que Noxium firma con una
   clave privada Ed25519 guardada fuera de los equipos; el equipo lo comprueba con la clave
   pública de la imagen y cada reto vale una vez. Alternativa: una contraseña por equipo
   que solo conoce Noxium, con una base de datos que habría que proteger. Opción
   "acceso de reparación: sí/no" por R.185 (sí por defecto; ENEL puede fijar "no" en su
   `oem.xml`).
2. Lista de comandos de `operator` y de diagnósticos de `monitor` (la prepara el usuario).
3. Caducidad gestionada por la consola y la web (no por `shadow`), y si "cambio en el
   primer acceso" es opción por proyecto.
4. Política por rol (R.156): `admin` y `support` ≥ 14, `operator`, `monitor` y `at` ≥ 12;
   etiqueta de 16.
5. Canales por cuenta (web, SSH o consola de depuración) y, si se quiere, también por red
   de origen con `pam_access` y redes en CIDR. Falta comprobar que dropbear pasa
   `PAM_RHOST`.
6. Bloqueo del último `admin` (R.157): bloqueo temporal, filtro de acceso de gestión (R.77),
   AAA y vuelta a fábrica como mitigación.
7. RADIUS: `Management-Privilege-Level` 15/7/2/1 → `admin`/`operator`/`at`/`monitor`,
   rechazo sin el atributo, y si se hace la fase 2 (VSA con el PEN 27937).
8. Usuarios SNMPv3 con rol (R.85): ninguno de fábrica; lectura para `monitor` y
   `operator`, escritura para `admin`.

Dónde se hace: 9. **la web con sesiones** en vez de HTTP Basic (R.158), en este hilo o en el
6.

Cambios de Yocto, con visto bueno uno a uno cuando toque: 10. `pam-plugin-faillock` (y
`pam-plugin-access` si sale el punto 5); 11. fuera `openssl-ossl-module-legacy`, después de
quitar DES de SNMPv3 y 3DES de DMVPN en las apps (R.70, R.188).

En otros hilos: dropbear u OpenSSH para certificados (R.190) y NETCONF/RESTCONF (R.87) y la
clave por equipo de `cry`, hilo 6; botón y vuelta a fábrica, hilo 7; u-boot propio,
hilo 5.

**La consola serie no es del usuario (usuario, 2026-10-21).** En el W5 la consola es
siempre SSH. `ttySC0` es un puerto de depuración interno: para usarlo hay que abrir la
carcasa y poner un convertidor TTL/USB en unos pads de agujero pasante. El uso compartido
de la serie entre consola y equipo externo (y la pulsación corta del botón que libera el
puerto) viene de los módems sin Ethernet de otros productos. Consecuencias:
- **Decidido: login por `ttySC0` siempre habilitado, también en producción.** En
  producción el conector **no se monta** (solo quedan los pads), así que para R.183 el
  puerto está quitado físicamente. Sirve para reparaciones: en el laboratorio se monta el
  conector y se ve qué le pasa al equipo. El diff 7 se descarta.
- Condiciones: mismas cuentas y política que por SSH (root bloqueado, `pam_faillock`,
  cierre por inactividad), login registrado como acceso local físico, y documentado en los
  procedimientos de endurecimiento (R.182) y en el análisis de riesgos (hilo 8), con sello
  de manipulación en la carcasa como medida adicional.
- **Pregunta abierta: con qué cuenta se entra en una reparación.** El cliente puede haber
  cambiado o borrado `routex`, y `support` está bloqueada. Opciones:
  1. El cliente habilita `support` o entrega credenciales al enviar el equipo (lo simple).
  2. **Desafío-respuesta solo por `ttySC0`**: el equipo muestra un reto (número aleatorio y
     número de serie) que Noxium firma con una clave privada que nunca está en el equipo;
     el equipo comprueba la firma con la clave pública de la imagen y da una sesión de
     `support` registrada. No es una puerta trasera común: sin la clave privada no sirve, y
     solo funciona con el equipo abierto.
  3. Vuelta a fábrica, como último recurso: se pierde la configuración, que a veces es lo
     que hay que diagnosticar.
- Las salidas de u-boot y del kernel por ese puerto, al hilo 5. La consola de u-boot sí hay
  que cerrarla: desde ella se arranca con `init=/bin/sh` sin contraseña.
- Las alternativas que se apoyaban en la serie desaparecen: ni salida del bloqueo por la
  serie (R.157) ni "gestión fuera de banda" por `ttySC0` (R.78 se cubre por la red).
- Canales de usuario: SSH (consola, `console_at`, ZMODEM a través del terminal SSH,
  `support`) y web. La caducidad gestionada por la consola y la web cubre todos.
- La pulsación corta del botón que libera la serie no tiene sentido en el W5: quitarla en
  este producto (hilo 7).

**Requisitos de ENEL del 2026-10-21: impacto en este hilo** (lista completa en
[[project-functional-requirements]]). Cambian o amplían el diseño:
- **R.156, política de contraseñas** configurable: longitud mínima ≥ 12 en cuentas
  personales y ≥ 14 en las de administración, cuatro clases de caracteres, historial y
  caducidad.
  - Política por rol en UCI: `admin` y `support` cuentan como administración (≥ 14);
    `operator`, `monitor` y `at`, como personales (≥ 12).
  - Consecuencia: **la contraseña de la etiqueta pasa a 16 caracteres con las cuatro
    clases**, porque `routex` es `admin`.
  - El historial lo comprueba nuestro código (consola y web ya calculan el hash): se guardan
    en UCI los últimos N hashes de cada cuenta, cifrados, y se compara con `crypt()` y la sal
    de cada uno. `pam_pwhistory` no encaja porque `shadow` es generado.
  - **La caducidad no va en el campo de `shadow`**: con la contraseña caducada, `pam_unix`
    pide cambiarla, y ni dropbear ni la web saben hacerlo, así que el usuario quedaría
    fuera. La fecha del último cambio va en UCI, y la consola y la web obligan a cambiarla
    al entrar. Con eso también se puede obligar al cambio en el primer acceso, como opción
    por proyecto.
  - `pam_passwdqc` (en `files/source/etc-pam.d/passwd`, mínimo 8) se configura desde la
    política, o se valida en nuestro código.
- **R.157, bloqueo por intentos fallidos** (umbral, ventana, duración): `pam_faillock`, que
  está en libpam 1.5.3 pero no en la imagen (**Yocto**: añadir `pam-plugin-faillock`), en
  las pilas que genera `netmng auth` (login, sshd, web), con los parámetros en UCI. Solo
  cuentas locales: los usuarios del AAA los bloquea su servidor. Riesgo: un atacante puede
  bloquear al último `admin` probando contraseñas. Sin consola serie de usuario no hay
  salida aparte: el bloqueo es temporal (R.157), y lo limitan el filtro de acceso de
  gestión (R.77), las cuentas del AAA y, como último recurso, la vuelta a fábrica.
- **R.158, cierre de sesión por inactividad** (por ejemplo 30 min), configurable: en la
  consola (temporizador propio, para SSH) y en dropbear (`-I`). **La web, con
  HTTP Basic, no tiene sesión**: hay que pasar a login con formulario y sesión en el
  servidor (cookie, caducidad por inactividad, logout), lo que también cierra el hueco de
  "Basic no tiene logout" (letra d). Es el cambio grande de la webif; se hace aquí o en el
  hilo 6.
- **R.185, desactivar o borrar todas las cuentas predefinidas**:
  - `routex` deja de ser especial: se puede deshabilitar o borrar en cuanto exista otra
    cuenta `admin` local. La regla de "nunca sin `admin` local" se mantiene por R.86.
  - Se quita lo de "reconstruir `routex` si no hay `admin`": `routex` con el hash del
    `registry` solo vuelve con la vuelta a fábrica.
  - `support` se puede desactivar del todo (opción "permitir soporte = no"): ni el `admin`
    puede habilitarla sin cambiar antes esa opción.
- **R.183 y R.184, puertos de depuración e interfaces no usadas**: JTAG bloqueado en OTP
  (decidido), u-boot sin consola (hilo 5) y `ttySC0` sin conector montado en producción, con
  login habilitado para reparaciones (decidido). Hay que poder desactivar `console_at`, ZMODEM y cada
  canal de gestión (web, SSH, SNMP, NETCONF/RESTCONF).
- **R.190, autenticación mutua en el acceso remoto de administración**: además de la
  contraseña, cada cuenta puede tener credenciales de cliente: claves SSH (ya están en UCI)
  y, en la web, **certificado de cliente** (lighttpd con `ssl.verifyclient`, que convierte el
  sujeto del certificado en `REMOTE_USER`), con el certificado de una PKI de ENEL (R.189 y
  R.193-195). Una opción por canal: exigir certificado o clave a las cuentas `admin`.
  Dropbear no admite certificados (ni X.509 ni los de OpenSSH): a valorar en el hilo 6.
- **R.192, generador aleatorio aprobado**: la contraseña de la etiqueta se genera en la
  estación de producción con el DRBG de OpenSSL 3 (CTR-DRBG, NIST SP 800-90A); la que se
  genere en el equipo (contraseña de root para `support`) sale de `getrandom()`, y con el
  U15, del TRNG del motor criptográfico. Las contraseñas en memoria se borran tras usarlas
  (como ya hace `noxpass`).
- **R.83 y R.84, casi sin intervención con SIM**: amplía la instalación en campo.
  - **Sin USB**: el W5 no tiene interfaz USB accesible (usuario, 2026-10-21), así que el paso
    "insertar una memoria USB" de R.83 no aplica. El arranque inicial va por la SIM y la
    red móvil (nivel 3).
  - **Nivel 3 por la red móvil**: APN por defecto del `oem.xml`, servidor autenticado con
    la CA del cliente (R.189) y, mejor, identidad del equipo con certificado propio emitido
    en producción o por EST (R.193). Toca los hilos 5 y 6.
- **R.85 y R.89, SNMP**: los usuarios SNMPv3 también son credenciales. Ninguno de fábrica
  (y fuera la comunidad `puiblic` del `factory.xml`); cada usuario SNMPv3 con un rol: vista
  de lectura para `monitor` y `operator`, y escritura para `admin` (VACM).
- **R.87, NETCONF/RESTCONF**: Clixon 7.8 ya está en la imagen. Si se activa, tiene que
  usar las mismas cuentas y roles (PAM) y traducir los roles a grupos NACM (RFC 8341).
- **R.160 y R.162, logs**: cada alta, baja, cambio de rol, contraseña, bloqueo o
  caducidad, con usuario, dirección de origen, MSGID y resultado; nunca la contraseña ni el
  hash. El resto (R.159-165) va al hilo 7.
- R.92 (docker) no toca este hilo; aumenta mucho la superficie de ataque (letra j) y la
  distro lo quita hoy (`DISTRO_FEATURES:remove ... docker`).

**Decisiones del usuario (2026-10-20, segunda tanda)**: `support` **sí** puede pasar a root
con `su`. El JTAG de la serie, **bloqueado** (`OTPJAM` = 11b). Antes de aprobar los diffs de
Yocto quiere cerrar la gestión de usuarios y roles: propuesta más abajo, sin decidir.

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

**Aplazado al hilo 5 (usuario, 2026-10-20).** Hoy los W5 arrancan desde la SD con el u-boot
de Aries que viene pregrabado en el SOM (MSRZG2UL); el u-boot de meta-renesas no se usa. El
firmware definitivo arrancará desde la eMMC con u-boot propio y "todas las seguridades":
eso se hace con el arranque seguro (U15). Lo de abajo (y el diff 6) queda como entrada
para ese hilo.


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
   - Cuenta `support` (uid fuera de `< 500`, shell `/bin/sh`), **bloqueada de fábrica**.
   - La habilita el administrador (`routex`) desde la consola o la web, con su contraseña
     o con una clave SSH pública que da él, y con **caducidad** (p. ej. 24 h, con
     `chage -E` o una tarea de `zcrond` que la vuelve a bloquear). Nada de clave o
     contraseña de soporte común en la imagen: sería una puerta trasera.
   - Se registra cuándo se habilita, cuándo se entra y cuándo caduca (letra l, hilo 7).
   - Privilegios: **`su` a root** (decidido, 2026-10-20), limitado a los miembros del
     grupo de `support` (`pam_wheel`) y con la contraseña de root que fija el
     administrador al habilitar la cuenta; al caducar, root vuelve a quedar bloqueado.
   - Con RADIUS/TACACS+, `support` va siempre en local, igual que root (`uid < 500` no le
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
5. **Consolas**: `USE_VT = "0"` (fuera el getty de `tty1`). `ttySC0` es de depuración y no
   la usa el cliente: login siempre habilitado, con el conector sin montar en producción
   (decidido el 2026-10-21).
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

## Usuarios y roles (propuesta del 2026-10-20, sin decidir)

### Cómo es hoy

| Cuenta | Qué es | Cómo se decide el permiso |
|---|---|---|
| root | En la práctica, soporte | Todo |
| `routex` (uid 2000) | Rol de administración | Consola: escribe si el uid es 2000 o 0 (`z_mod.c`). Web: `USER_ROLE=admin` |
| `guest` (2001) | Rol de consulta | Consola: no escribe. Web: **solo se oculta el botón de guardar** (`webif.sh`); el servidor no comprueba nada, así que un POST hecho a mano guarda igual |
| `at` (2002, grupo de `routex`) | Comandos AT (`console_at`) | Web: cualquier nombre que no sea `guest` sale `admin`, también `at`, root y los usuarios de RADIUS/TACACS+ |
| Usuarios de RADIUS/TACACS+ | `libnss-ato` los mapea todos a `routex` | Todos administradores. No se mira ni `priv-lvl` ni ningún atributo. `USER_ROLE_ENV` (con `NOX_ROLE`) está a medias y desactivado |

`USRN_CAP_*` (`usrn.h`) define capacidades finas, pero `usrn_get()` no está implementada.
R.79 pide perfiles de usuario y ámbito de comandos.

### Propuesta

1. **Cuentas con nombre y roles aparte.** Cada persona tiene su propia cuenta, para que el
   registro (letra l) diga quién hizo qué. El rol es una propiedad de la cuenta, no su
   nombre. Roles fijos al empezar:
   - `admin` (el `routex` de hoy): toda la configuración y todos los comandos.
   - `monitor` (el `guest` de hoy): solo lectura.
   - `at`: solo `console_at`, sin web ni consola general.
   - `support`: shell de Linux y `su` a root.

   Más adelante se pueden añadir otros, como un operador que reinicia y diagnostica pero no
   configura. En Linux, el rol es el **grupo primario** (por ejemplo `nox-admin`,
   `nox-monitor`, `nox-at`, `nox-support`). La consola y la web miran el grupo, no el uid ni
   el nombre, y cada rol se traduce a las `USRN_CAP_*` de una tabla, que es lo que pide R.79.
2. **Una sola cuenta para web y consola**, con la misma contraseña y el mismo rol por los
   dos caminos (todo pasa por PAM). Qué canales admite cada rol: `admin`, `operator` y
   `monitor`, web y SSH; `at` y `support`, solo SSH.
3. **De fábrica, solo `routex`** (rol `admin`) con la contraseña única de la etiqueta. Se
   conserva el nombre porque lo usan los manuales, los clientes y el mapeo de AAA. `guest` y
   `at` dejan de existir de fábrica: si hacen falta, el administrador crea cuentas con esos
   roles (y con los nombres `guest` o `at`, si quiere). `support`, bloqueada hasta que la
   habilite el administrador. root, bloqueado siempre salvo el `su` desde `support`.
4. **Sin "entrar como consulta y promocionar"** al estilo del `enable` de Cisco. Necesitaría
   un segundo secreto por equipo (otra credencial que gestionar y otro posible valor por
   defecto), con HTTP Basic no hay forma limpia de cambiar de nivel a mitad de sesión, y el
   CRA no lo pide. Quien quiera trabajar normalmente en lectura se crea una cuenta
   `monitor`. La única promoción es `support` → root con `su`, que ya está decidida.
   Opcional y sin secreto: que en la consola `admin` entre en lectura y pase a escritura con
   un comando (`configure`), solo para evitar cambios por descuido.
5. **El permiso se comprueba en el servidor.** En la web, `webif.sh` saca el rol del grupo
   de `$REMOTE_USER` y rechaza cualquier POST que guarde o ejecute si el rol no es `admin`,
   en un único punto antes de cada CGI. Un nombre o grupo desconocido da **sin acceso**, no
   `admin`. Lo mismo en la consola.
6. **AAA (RADIUS/TACACS+) con rol.** Por defecto, quien no traiga rol entra como
   **`monitor`**, no como `admin` (mínimo privilegio). El rol sale de un atributo:
   - TACACS+: `priv-lvl` (15 → `admin`, 1 → `monitor`) o un AV propio `nox-role=`.
   - RADIUS: `Service-Type` (`Administrative-User` → `admin`, `NAS-Prompt-User` →
     `monitor`) o `Class`/`Filter-Id` con el nombre del rol.

   Cómo se implementa queda **por decidir**. `libnss-ato` solo sabe mapear a una cuenta, así
   que habría que tener una cuenta de mapeo por rol y elegir la del atributo en la sesión de
   PAM, o terminar `USER_ROLE_ENV`. El rol tiene que venir de algo que el cliente SSH no
   pueda tocar (grupo o NSS, nunca una variable de entorno que mande el cliente). `support`
   y root van siempre en local, y R.86 (local si el servidor no responde) sigue igual.
7. **Límites**: un máximo de cuentas locales (por ejemplo 16); nombres validados;
   contraseña con `pam_passwdqc` (hoy mínimo 8, se puede subir) en todas las cuentas;
   bloqueo o retardo por intentos fallidos (hilo 6); caducidad opcional por cuenta
   (obligatoria en `support`).
8. **Dónde se guardan las cuentas**: propuesta, en UCI con `shadow` generado (más abajo).
   Las dos opciones eran:
   - Solo en `/etc/passwd` y `/etc/shadow`, como hoy: el `.nox` no las pisa (comprobarlo) y
     las copias de la configuración no llevan contraseñas.
   - O también en UCI (paquete `users`, con nombre, rol, habilitada, caducidad y el hash
     cifrado con `cry`), para que una configuración clonada en varios equipos los deje
     iguales. A cambio, el hash viaja con cada copia de la configuración, y con la clave
     común de `cry` eso pide la clave por equipo del hilo 6.

**Cuentas en UCI y `shadow` generado (propuesta del 2026-10-20).** Mismo criterio que
`frr.conf`: UCI es la única fuente y `/etc/passwd`, `/etc/group` y `/etc/shadow` se
**generan** a partir de ella, en un solo sentido.
- **Paquete `users`**: una sección `user` por cuenta, con `name`, `role`, `enable`,
  `expire` y `hash` (SHA-512 crypt, cifrado con `cry` como los demás secretos). El uid se
  asigna en el rango propio 2000-2999 y se guarda para que no cambie.
- **`routex` sin `hash` en UCI usa el de la etiqueta** (el que graba producción). Si la
  configuración se queda sin ningún `admin` utilizable, se reconstruye `routex` con ese hash,
  para no dejar nunca el equipo sin administrador.
- **Quién sincroniza**: un servicio nuevo `netmng users` (junto a `netmng auth`, que ya
  genera PAM y NSS). Hace lo que hoy hace `usrn.sh` y lo sustituye.
- **Cuándo**: al arrancar (zinit, donde hoy se llama a `usrn_init()`, antes de lanzar
  servicios), después de cada cambio de cuentas por consola o web, al importar un `.nox`,
  al cargar `oem.xml` o `factory.xml` y en la vuelta a fábrica (todos llaman a
  `netmng users restart`, como hacen ya los demás paquetes), y en `zcrond` para las
  caducidades por horas (`support`). Para la caducidad por días basta el campo de caducidad
  de `shadow`.
- **Cómo**:
  - Lee UCI y conserva las cuentas de sistema (uid < 1000) tal cual.
  - Reescribe solo las del rango 2000-2999: crea, actualiza y borra las que ya no están, y
    crea los grupos de rol, los `home` y los `authorized_keys`.
  - Escribe los ficheros nuevos con `lckpwdf()` y `rename()` atómico, dejando la copia `-`
    que ya usa `usrn.sh` para recuperarse.
- **Cambiar una contraseña** ya no llama a `passwd`: la consola y la web calculan el hash
  (`crypt()` con sal aleatoria de `getrandom()`; la contraseña nunca va en `argv`), lo
  guardan en UCI y lanzan la sincronización. `pam_passwdqc` se aplica antes, desde el mismo
  código.
- **root y `support`, fuera de lo exportable.** Su estado va en un fichero local que no
  viaja en los `.nox` ni en `oem.xml`, para que ninguna importación pueda habilitarlos.
  root queda `*` salvo mientras `support` está habilitada.
- **Sesiones abiertas**: un cambio de rol vale desde el siguiente login. Deshabilitar o
  borrar una cuenta corta sus sesiones de consola y SSH y vacía la caché de la web
  (`auth.cache` de 600 s, reiniciando lighttpd).
- **Ventaja de paso**: si `upgradefw` o lo que sea pisa `/etc/shadow`, el siguiente
  arranque lo deja como dice UCI.
- **Exportar**: el `.nox` lleva las cuentas con el hash cifrado. Opción de exportar sin
  cuentas. Mientras `cry` use clave común, el hash cifrado de un `.nox` filtrado se puede
  descifrar y atacar por fuerza bruta: otro motivo para la clave por equipo (hilo 6) y
  para contraseñas largas.

**Para la consola** (cambios en las apps cuando se apruebe): comandos `user add | del | role
| password | enable | disable | expire` (solo `admin`) y una página web equivalente, que
sustituye a la de *Password*. `usrn_get()` implementada con la tabla de roles a capacidades.

### Producción e instalación en campo (propuesta del 2026-10-20, sin decidir)

Objetivo: que un despliegue masivo **no obligue a una sesión interactiva** por equipo. El
CRA no exige que el instalador cambie nada: la contraseña de la etiqueta, que es única,
ya cumple. Mecanismos que existen en las apps: perfiles `factory.xml` y `oem.xml` (perfil
por cliente, `parameters setmanufacturer`), importar y exportar `.nox` por web, consola o
SFTP (`remote`), ZMODEM por la consola SSH, y claves SSH públicas en UCI (`ssh.@pubkey`).

**En producción, igual para todos:** grabar la imagen; aprovisionar el número de serie, las
MAC y el hash de la contraseña de `routex` (imprimir la etiqueta). En la serie también la OTP:
JTAG bloqueado y, más adelante, las claves del arranque seguro.

**En producción, por cliente (opcional, para despliegues grandes):** cargar su `oem.xml`
con lo común a su flota: servidores RADIUS/TACACS+ con roles, SNMPv3, NTP, syslog, sus
claves SSH públicas, sus cuentas si las quiere locales y, si la usa, la dirección del
servidor de aprovisionamiento. El equipo sale de fábrica listo y la vuelta a fábrica vuelve a
ese perfil. Si el cliente quiere las contraseñas de etiqueta de su lote, producción le
entrega una lista (serie → contraseña) por un canal seguro y no se queda copia.

**En la instalación, de menos a más automático:**
1. **Nada por equipo**: con el `oem.xml` del cliente y AAA central, el instalador solo
   conecta. Los usuarios viven en el RADIUS/TACACS+ y `routex` con la contraseña de etiqueta
   queda como acceso local de reserva (R.86).
2. **Un fichero por equipo**: el instalador importa el `.nox` de ese equipo (web, consola,
   ZMODEM por la consola SSH o SFTP). Con una sola acción quedan direcciones, nombre y usuarios.
3. **Aprovisionamiento automático (nuevo, propuesto)**: si el equipo arranca con la
   configuración de fábrica o del OEM, descarga `<serie>.nox` del servidor que diga el
   `oem.xml` y lo aplica. Hace falta comprobar la clave del servidor, fijada en el
   `oem.xml`: hoy `remote.c` usa `UserKnownHostsFile=/dev/null` (hilo 6).

**Consecuencias para el diseño de cuentas**:
- La pregunta 8 se inclina por **cuentas en UCI** (nombre, rol, habilitada, caducidad, hash
  cifrado): así viajan en el `oem.xml` y en los `.nox`, y se automatizan.
- Una importación **no puede** habilitar `support` ni tocar root.
- Para flotas, mejor AAA o claves SSH que contraseñas locales comunes. Una contraseña que
  el cliente elige para toda su flota la decide él, no es un valor por defecto del
  fabricante; se le advierte en la documentación.
- El aviso de "sigue la contraseña de la etiqueta" es solo informativo, no bloquea.

## Aplicado (2026-10-20)

meta-noxium **`30a4f2c`** ("CRA: production image without debug access", con push del
usuario), más `build/conf/local.conf` de luna (fuera de git), con los diffs 1
a 5 tal como están abajo. Comprobado:
- `bitbake -p` sin errores. `routex-image`: `IMAGE_FEATURES = ssh-server-dropbear`; con
  `EXTRA_IMAGE_FEATURES=debug-tweaks` se salta con su mensaje. `routex-image-dev`: añade
  `allow-root-login` y `post-install-logging`.
- `bitbake routex-image` correcto (`rootfs-20261020144030`). En el rootfs: `root:*`,
  `common-auth` sin `nullok`, solo el getty de `ttySC0` (sin `tty1`) y
  `/etc/default/dropbear` con `-w` (zinit lo reescribe con `-g`). Fuera stress-ng, devmem2,
  curl, minicom, i2c-tools y ncurses; dentro iperf3, tcpdump, lrzsz, ethtool y sshpass.
- **Probado en placa por el usuario (2026-10-20): funciona.** `routex-image-dev` no se ha
  construido todavía.
- Acceso por la consola de debug mientras no cambien las apps: root está bloqueado hasta
  que zinit ejecuta `usrn.sh`, que le pone el hash común. Si las apps no arrancan, no hay
  login: usar `routex-image-dev`.

**dropbear sin `-w` (meta-noxium `6548876` y `47f0f4a`, 2026-10-26, push del usuario
pendiente)**: nuevo `meta-routex/recipes-core/dropbear/files/dropbear.default`, que sustituye
al de poky (`-w`); primero con `DROPBEAR_EXTRA_ARGS=""` y en `47f0f4a` con `"-g"`, lo mismo
que escribe zinit. Motivo: dropbear aplica `-w` (y `-g`) por **uid**, no por
nombre, y `repair` es uid 0. `bitbake -p` limpio y `do_unpack` de dropbear coge el fichero
nuevo; la imagen no se ha reconstruido. **Efecto real pequeño**: `zinit` (`init_sshd.c`,
`sshd_conf_file()`) reescribe `/etc/default/dropbear` al arrancar con `-g` (sin contraseña
para uid 0 por SSH) y `-s` si `ssh.password_disable=on`, así que en placa `-w` ya
desaparecía; el cambio solo alinea la imagen con eso antes de que arranque zinit o si no
arranca. Seguridad de uid 0 por SSH: `root` con `*` y sin `authorized_keys`; `repair` solo con
clave mientras no esté aprovisionado, **lo que depende de que `users.c` la ponga y la
quite** (ver "Comando provision").

## Diffs de Yocto (1 a 5 aplicados el 2026-10-20; el 6, al hilo 5)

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
  **Decidido (2026-10-20): bloqueado en la serie** (`OTPJAM` = 11b), grabado en producción.
  Es OTP y no tiene vuelta atrás: probar antes el procedimiento en muestras.
- **Descarga por SCIF** (flash writer): es la vía de recuperación que propone el punto 6, y
  también una forma de grabar otra cosa en el equipo. Con el arranque seguro activo, la
  imagen grabada tiene que estar firmada igualmente; `SECBTOPTION1` permite desactivar la
  descarga por SCIF y el arranque de emergencia. Decidirlo en el hilo 5 (dejarla con la
  firma obligatoria parece suficiente y conserva la recuperación).
- Detalle en el manual de usuario R11AN1002, §3.3 (Secure Debug) y §3.5 (Provisioning), y
  en la guía R11AN1000 (tabla de ajustes OTP).

## Botón de vuelta a fábrica (2026-10-20, para el hilo 7)

`zcrond/source/button.c`: una pulsación de 0,3 a 2,5 s libera el puerto serie para la
consola (herencia de los módems sin Ethernet; en el W5 sobra); de 5 a 10 s carga `oem.xml` (`parameters manufacturer`) y reinicia. Es aceptable, y
el CRA lo espera (letra b, volver al estado original), si:
- Lleva a la contraseña de la etiqueta y nunca a una común; `support` y root quedan
  bloqueados.
- Borra secretos, claves, cuentas creadas y logs (letra m).
- El riesgo que queda es de disponibilidad, con acceso físico. Para limitarlo, propuesta:
  pulsación de 10 s o más con aviso por LED; mandar el evento al syslog remoto antes de
  borrar; y, opcional, botón configurable por el administrador (habilitado, solo reinicio o
  deshabilitado).

## Pruebas en placa (cuando se aplique)

`grep root /etc/shadow` da `root:*`; `login root` en `ttySC0`, `ssh root@` y la web con root
fallan; `routex` entra con la contraseña de su etiqueta; `guest` y `at` bloqueadas hasta
darles contraseña; no hay getty en `tty1`; u-boot no para con teclas; `rz`/`sz` siguen en
la consola; `routex-image` no se construye con `debug-tweaks` en `local.conf`.
