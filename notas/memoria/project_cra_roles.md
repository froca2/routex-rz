---
name: project-cra-roles
description: CRA, fases 2 a 6 del modelo de cuentas (salen del hilo 1) — roles en consola y web, política de contraseñas, caducidad, bloqueo e inactividad, rol del AAA por PAM, cuenta support y SNMPv3 por rol; decisiones del 2026-10-21 y plan, sin empezar
metadata:
  type: project
---

**Estado (2026-10-26): sin empezar.** Sale del hilo 1 ([[project-cra-credenciales]]), que
cierra con la fase 1 (cuentas en UCI) y el acceso de producción. Una rama y una PR por fase.
Requisitos: R.79 (perfiles y ámbito de comandos), R.85 (SNMPv3), R.86 (login local si cae el
AAA), R.156 (política), R.157 (bloqueo), R.158 (inactividad), R.160 y R.162 (logs), R.185
(cuentas predefinidas desactivables). Hilo madre: [[project-cra]].

**Abierto, lo prepara el usuario**: la lista exacta de comandos de `operator` y de
diagnósticos (también la integración de `tcpdump` e `iperf3`, que son función de producto,
como diagnósticos de consola y web).

## Lo que ya hay (fase 1, rama `usuarios-uci`)

Paquete UCI `users` y `netmng users`, que genera `passwd`/`group`/`shadow`/`gshadow` solo si
cambian. Grupos de rol con gid fijos: `admin` 2000, `monitor` 2001, `at` 2002, `operator`
2003, `support` 2004 (este aún sin asignar). Cuentas en 2000-2999. La consola ya decide
escritura y `exec` por el gid `admin`; el resto de roles no se distingue todavía. Provisional:
en la web, un usuario del AAA entra como `admin` (igual que en la consola, donde
`libnss-ato` le da el uid de `routex`).

## Roles (decidido 2026-10-21)

- `admin`: todo. **Sin modo de solo lectura** ni "entrar como consulta y promocionar" (sería
  un segundo secreto por equipo y HTTP Basic no puede cambiar de nivel en la sesión).
- `operator`: como `monitor`, más reboot, reset, halt, conmutación de SIM y cualquier
  diagnóstico. No configura.
- `monitor`: pura consulta, de estado y de configuración; navega por todos los menús y
  páginas. Para `monitor` y `operator`, **secretos ocultos** (contraseñas, PSK, claves), como
  ya hace la consola con `obfuscate()`.
- `at`: solo `console_at`.
- `support`: shell y `su` a root (ver abajo).
- Canales: `admin`, `operator` y `monitor`, web y SSH; `at` y `support`, solo SSH.
- **Canales por cuenta y por red de origen: abandonado por ahora** (posible revisión: otro
  proyecto pidió distinguir local y remoto y poder inhabilitar los accesos locales tras la
  instalación). Mientras tanto, roles más el filtro de acceso de gestión (R.77).
- **Último `admin` (R.157)**: mitigaciones aceptadas (bloqueo temporal, filtro de acceso de
  gestión, cuentas del AAA y vuelta a fábrica). Sin consola serie de usuario no hay otra salida.

## Fase 2: roles en consola y web

- Permiso por grupo; `usrn_get()` implementada con una tabla de rol a `USRN_CAP_*` (hoy
  definidas en `usrn.h` y sin usar).
- **El permiso se comprueba en el servidor**: hoy la web solo oculta el botón de guardar
  (`webif.sh`) y un POST a mano guarda igual. Un único punto antes de cada CGI rechaza lo que
  guarde o ejecute según el rol; nombre o grupo desconocido = sin acceso, no `admin`.
- Sesiones abiertas: un cambio de rol vale desde el siguiente login; deshabilitar o borrar una
  cuenta corta sus sesiones de consola y SSH y vacía la caché de la web (`auth.cache` de
  600 s, reiniciando lighttpd).

## Fase 3: política, caducidad, bloqueo e inactividad

- **R.156**: `admin` y `support` ≥ 14, el resto ≥ 12, cuatro clases. El `admin` puede subir
  los mínimos, nunca bajarlos (ya en la fase 1: `users.@policy[0]`). Falta:
  - **Historial**: últimos N hashes cifrados en UCI, comparados con `crypt()` y la sal de cada
    uno (`pam_pwhistory` no encaja: `shadow` es generado).
  - **Caducidad en la consola y la web, no en `shadow`**: con la contraseña caducada
    `pam_unix` pide cambiarla y ni dropbear ni la web saben hacerlo. Fecha del último cambio en
    UCI (`changed`, solo con hora fiable: [[project-cra-hora]]); se pide cambiar al entrar,
    nunca se deniega.
  - **Cambio en el primer acceso**: opción de proyecto, en el `oem.xml` del cliente.
  - `pam_passwdqc` (`/etc/pam.d/passwd`, mínimo 8) configurado desde la política o fuera.
  - Al subir de rol con una contraseña más corta que el nuevo mínimo, hoy solo se avisa.
- **R.157**: `pam_faillock` en las pilas de `netmng auth` (login, sshd, web), parámetros en
  UCI, solo cuentas locales. **Yocto**: añadir `pam-plugin-faillock` (libpam 1.5.3 lo trae;
  diff con visto bueno cuando toque).
- **R.158**: cierre por inactividad (por ejemplo 30 min) en la consola (temporizador propio) y
  `-I` en dropbear. La web con sesiones va al hilo 6 ([[project-cra-servicios]]).
- La hora del navegador endurecida: ver [[project-cra-hora]].

## Fase 4: rol del AAA por PAM

- **TACACS+**: AV propio `nox-role=<rol>`. `pam_tacplus` 1.6.1 (meta-noxium `3253d61`) ya
  exporta cada AV al entorno de PAM en mayúsculas y con `-` → `_` (`NOX_ROLE=admin`), lo que
  esperaba el `USER_ROLE_ENV` a medias de `auth.c`. Alternativa `priv-lvl` 15/7/1.
- **RADIUS (aceptado)**: `Management-Privilege-Level` (RFC 5607, atributo 136) 15/7/2/1 →
  `admin`/`operator`/`at`/`monitor`, con la opción `privilege_level` de `pam_radius` 2.0.0
  (`d802da7`), que lo exporta como `Privilege=N` y **rechaza** sin el atributo. El VSA propio
  `nox-role` (PEN de IANA de Noxium **27937**) queda para más adelante, sin abandonarlo: abre
  un diccionario de atributos de Noxium más amplio.
- **El rol no se fía de una variable de entorno**: lighttpd (`mod_authn_pam`) no pasa el
  entorno de PAM a los CGI. En la fase de cuenta, un módulo propio (o `pam_exec`) valida el rol
  y lo deja en un registro de root en `/run`, por usuario; consola y web lo leen de ahí. Rol
  desconocido = `monitor`; `support` nunca por AAA; R.86 igual que hoy.
- **`libnss-ato` sigue haciendo falta** (login y dropbear necesitan la entrada de `passwd`
  antes de autenticar), pero mapeado a una **cuenta neutra sin privilegios**, no a `routex`.
  `usrn_name_ok()` ya lee `/etc/passwd` directamente para que esto no le afecte.

## Fase 5: `support`

- Bloqueada de fábrica; la habilita un `admin` con contraseña o clave SSH que da él, con
  **caducidad de 24 h** por defecto (también por `CLOCK_BOOTTIME`: caduca con lo primero; tras
  un reinicio sin hora fiable queda bloqueada). Nada común en la imagen.
- `su` a root (decidido 2026-10-20) con `pam_wheel` (no está en la imagen: diff de Yocto) y la
  contraseña de root que se fija al habilitar (de `getrandom()`; con el U15, del TRNG); al
  caducar, root vuelve a `*`.
- **R.185**: opción "permitir soporte = no" que ni el `admin` salta sin cambiarla antes.
- Fuera de lo exportable: una importación de `.nox` u `oem.xml` no habilita `support` ni toca
  root.
- Registro de habilitar, entrar y caducar (R.160).
- El acceso de reparación de Noxium es otra cosa: `repair` por `ttySC0` (hilo 1).

## Fase 6: SNMPv3 por rol (R.85, R.89)

Usuarios SNMPv3 aparte de las cuentas de login (USM necesita su propia frase de paso, cifrada
con `cry`), con un rol: **fuera el campo `rw`/`ro`**, el permiso sale del rol. Vistas VACM:
`monitor`, lectura; `operator`, lectura y escritura solo en los OID de mando (reboot, reset,
conmutación de SIM, diagnósticos); `admin`, todo; `at` y `support`, sin SNMP. Ninguno de
fábrica. DES ya está fuera (PR #24).

## Logs de cuentas (R.160, R.162)

Cada alta, baja, cambio de rol, contraseña, bloqueo o caducidad, con usuario, origen, MSGID y
resultado; nunca la contraseña ni el hash. El resto de R.159-165, hilo 7.
