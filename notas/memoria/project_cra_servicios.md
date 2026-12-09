---
name: project-cra-servicios
description: CRA hilo 6, endurecimiento de servicios (d, h, e) — propuesta en 6 fases aprobada el 2026-12-03 (D1-D12); fase 1 (dropbear, TLS y cabeceras, SNMP, hashlimit, idle SSH) y fase 2 (sesiones web, CSRF, faillock) y fase 3 (certificado por equipo, huellas, mTLS) probadas en placa y fusionadas en apps (#44, #45, #46); siguiente fase 4, canales de gestión
metadata:
  type: project
---

Hilo 6 de [[project-cra]] (letras d, h, e). Requisitos: R.77, R.83-84, R.87, R.157-160,
R.184, R.188-195. Cuentas y roles en [[project-cra-roles]]; la hora en [[project-cra-hora]].

## Estado (2026-12-09)

Propuesta aprobada el 2026-12-03 (con D9 cambiada y `MAX_AUTH_TRIES 6`). **Fase 1 hecha**:
probada en placa y fusionada en apps (#44, `main` `1caeb57`); meta-noxium rama
`endurecer-fase1` (SRCREV `22cd335`) con PR a `routex-apps` pendiente de fusionar.
**Fase 2 hecha** (2026-12-04): probada en placa y fusionada en apps (#45, `main`
`2884be5`); meta-noxium rama `endurecer-fase2` (SRCREV `932f5dc`, lleva también la fase 1)
con PR a `routex-apps` pendiente. **Fase 3 hecha** (2026-12-09): probada en placa y
fusionada en apps (#46, `main` `a3d7ccd`); meta-noxium rama `endurecer-fase3` (SRCREV
`a3d7ccd`, `1b30188`) con PR a `routex-apps` pendiente. **Siguiente: fase 4** (canales de
gestión).

## Fase 3: certificado por equipo y mTLS (hecha, 2026-12-09)

Diseño aprobado el 2026-12-04 (P1-P8 con las recomendaciones; P5 con el guardado de la hora).
- **`webcert`** (`misc`): clave ECDSA P-256 por equipo y autofirmado de 10 años, CN = número
  de serie (el hostname si es `LB2-XXX`), SAN = hostname, en `/etc/ssl/private` (bind de
  `/data/ssl-private`: sobrevive a actualizaciones y a la vuelta a fábrica, no va en UCI ni
  en el `.nox`). Sustituye al `lighttpd.pem` RSA común (se borra al actualizar). `init
  [reissue]` (lo llama el init de lighttpd; `provision done` con `reissue` rehace el
  autofirmado con la serie), `status`, `csr [dns|ip]...` (hasta 4), `import` (clave del
  equipo, cadena en orden, v3, uso de servidor), `selfsigned`, `rekey`, `fingerprints
  [web|ssh]` (SHA-256; SSH con `/usr/sbin/dropbearkey -y`), `ca-check`, `crl-check`,
  `mtls-check` (guarda de la web), `b64-encode/decode`.
- **Huellas** (R.189): consola `web info`/`fingerprints`, `ssh info`; web System >
  Certificates y Access > SSH; `provision status`/`done` las sacan **detrás de la línea de
  siempre (B4J tiene que tolerarlo)**.
- **mTLS** (R.190, D4): UCI `uhttpd.main.mtls`, `mtls_identity` (`cn` o `upn`, la parte
  antes de `@` del UPN de Microsoft), `client_ca` y `client_crl` (PEM en base64, máx. 8 KB
  por la línea del XML). zinit los escribe en `/etc/lighttpd` y activa
  `ssl.verifyclient` con `enforce disable` (el login decide). Con CA cargada el navegador
  pide certificado aunque mTLS esté off. Login: certificado válido + contraseña; el usuario
  sale del certificado (campo fijo); un certificado de otra cuenta se rechaza antes de PAM
  (no cuenta para faillock); la sesión guarda la huella del certificado y cae si llega con
  otro o sin él (también las abiertas antes de activar). Guarda: solo se activa desde una
  conexión con un certificado válido de la cuenta en uso. Vuelta atrás: consola/SSH `web` →
  `mtls off`.
- **CRL: una por cada CA** de `client_ca` (raíz e intermedias) en el mismo PEM: lighttpd
  1.4.74 usa `X509_V_FLAG_CRL_CHECK | CRL_CHECK_ALL` y sin la CRL de una CA **rechaza todos
  los certificados** (la web queda cerrada). `webcert` lo exige, rechaza las caducadas y la
  vuelve a comprobar si cambia la CA (web y consola).
- **Hora** (P5): `time_save_timestamp()` escribe `/etc/timestamp` en cada sincronización
  (siempre) y en el powerfail (solo hacia delante si la hora no es fiable). Sin RTC y sin
  NTP, el equipo arranca con la hora guardada, así que un certificado emitido después de la
  última sincronización falla: mantener NTP.
- Consola `web`: `mtls`, `mtls-identity`, `zmodem ca|crl`, `del ca|crl`, `show ca|crl|cert`,
  `cert csr|import|selfsigned|rekey`, `fingerprints`. Web System > Certificates con ayuda.
- **Fallos de la prueba** (ya en #46): el autofirmado salía como importado
  (`X509_check_issued` exige keyCertSign; rompía P3 y `init reissue`); sin huellas SSH
  (`dropbearkey` en `/usr/sbin`); zinit avisaba de CA no válida sin CA (`malloc` sin
  inicializar); la página guardaba siempre `mtls off` (`load_configuration` pisaba el
  formulario); motivo ilegible de lighttpd con otra CA (`reason(21)` → texto X.509); CRL por
  CA (arriba); `zmodem crl` borraba el fichero recibido (`zmod_zmodem_tmp_dir_prepare()`
  vacía el directorio de ZMODEM: los temporales de la consola van en `/tmp/.console-web`).
- Probado en placa (W5, 2026-12-04/09, bundle dev 0.1.12): pasos 1-8 (certificado y
  reinicio, huellas, CSR firmada por una PKI de prueba e importada, rechazos, mTLS completo,
  CRL, UPN, vuelta atrás, persistencia en `startup.xml` sin clave privada, corte de
  alimentación sin NTP, `init reissue`). Sin probar: `zmodem crl` con terminal ZMODEM y
  `provision done` completo (la placa de prueba no tiene las MAC del registry válidas).
- Recordatorios: la configuración aplicada en la web o por UCI no persiste sin `save running
  startup`; zcrond lee la configuración de NTP al arrancar. Pendiente del diseño (P4): aviso
  cuando la CRL esté cerca de caducar (hoy solo se ve `Next update`). EST cuando haya PKI.

## Fase 2: sesiones web, CSRF y faillock (hecha, 2026-12-04)

- Librería `zlib/websess` (independiente de haserl, para la web nueva en C): sesión en
  `/run/websess` con el SHA-256 del id, `CLOCK_BOOTTIME`, cookie `__Host-sid`
  (Secure/HttpOnly/SameSite=Strict), inactividad = `users policy idle`, tope de 8 h, atada a
  la IP de origen (P3), 16 como máximo; CSRF con token + `Origin`; login por PAM `web` con
  registro en syslog. Cada CGI nuevo tiene que llamar a `websess_cgi_guard()` antes de leer
  stdin. Revisar cuando se rehaga la web: comprobación en lighttpd (`mod_magnet`) frente a
  la llamada en cada CGI.
- `websess` es además intérprete de los CGI de haserl (`#!/usr/bin/websess`, P1): comprueba
  la sesión antes de que haserl lea el cuerpo (si no, una subida sin sesión llegaba a
  `/data/upgrade/in`). `login.cgi` y `logout.cgi`; lighttpd sin Basic.
- La exportación de configuración ya no se escribe en `/www` (sería un estático público).
- `pam_faillock` (5 fallos/15 min, 10 min) en las pilas locales de `web` y `sshd`, no en
  `login` ni con AAA (P2, P4; con AAA tampoco las locales en respaldo). `users user <n>
  unlock` borra `/var/run/faillock/<n>`. Las claves SSH no pasan por faillock.
- `netmng users` cierra las sesiones web de las cuentas borradas, deshabilitadas o con
  contraseña nueva (salvo la propia en uso).
- **Fallo encontrado** (de la fase 1): `netmng <servicio> restart` solo para el daemon y
  zinit lo contaba como caída: 10 cambios de configuración en una hora reiniciaban el equipo
  (cada `exec` de `users` relanza dropbear). Ahora netmng deja `/run/zinit-restart/<daemon>`
  y zinit no lo cuenta (`restarting X (requested)`).
- **Fallo encontrado** (anterior al hilo): el dropbear de poky usa el servicio PAM
  **`dropbear`** (`0005-dropbear-enable-pam.patch`), no `sshd`: `/etc/pam.d/sshd` no lo leía
  nadie y SSH iba por `common-auth`, así que **el AAA configurado para SSH nunca se aplicó** en
  el W5. Ahora netmng escribe `/etc/pam.d/dropbear`. Un equipo con `auth ssh radius/tacacsp`
  autenticará SSH contra el servidor tras actualizar: sin probar con AAA real.
- Probado en placa (W5, 2026-12-03/04, bundle dev 0.1.10): login, cookie, inactividad,
  logout, CGI sin sesión, subida sin sesión rechazada sin escribir, CSRF y origen, cierre de
  sesiones por cuenta, bloqueo web y SSH y `unlock`, relanzamientos pedidos, subida de bundle.

## Fases (una rama y una PR por fase)

1. **Ajustes de configuración** (h, d; R.188, R.158, R.70): hecha, ver abajo.
2. **Web con sesiones y CSRF** (d; R.158, R.157, R.159-160): login por formulario con helper
   en C (`websess`) que autentica por PAM `web`; id de 256 bits con su hash en `/run/websess/`;
   cookie `__Host-sid; Secure; HttpOnly; SameSite=Strict`; comprobación en el punto común de
   los CGI (sale Basic de lighttpd); token CSRF + `Origin`; inactividad y tope absoluto,
   logout, borrar sesiones al cambiar la cuenta; eventos de login en syslog; `pam_faillock`.
3. **Certificados y mTLS** (e; R.189-190, R.193-195): hecha, ver arriba. Certificado ECDSA P-256 por equipo,
   CSR e importación desde consola y web, mTLS opcional en la web (certificado + contraseña),
   huellas visibles y recogidas por `repair`. EST cuando haya PKI y U15.
4. **Control de los canales de gestión** (R.77, R.184): `web.enable` real, guarda contra
   apagar el último canal, interfaces y orígenes por canal (cadena `MGMT`), gestión cerrada
   en la WAN de fábrica (D7), `console_at` y ZMODEM desactivables.
5. **Clave SFTP por equipo y XML 0.1.0 sin secretos** (b, e; R.189, R.192): ver abajo.
6. **`cry` con clave por equipo** (e; R.192): plan propio antes de tocar código.

Fuera: NETCONF/RESTCONF y aprovisionamiento automático (hilo propio, tras el hilo 5);
separar privilegios de lighttpd y los CGI (análisis de riesgos, hilo 8).

## Decisiones (usuario, 2026-12-03)

- D1: **dropbear** (la clave por cuenta ya es autenticación mutua); OpenSSH solo si un cliente
  exige certificados SSH.
- D2: la sesión web se comprueba en los CGI. D3: inactividad 15 min (1-60) y tope de 8 h.
- D4: mTLS web = certificado + contraseña, desactivado de fábrica. D5: ECDSA P-256.
- D6: `pam_faillock` en la fase 2 (SSH y web a la vez).
- D7: gestión **cerrada en la WAN** de fábrica; el `oem.xml` abre los orígenes del NMS.
- D8: clixon fuera de `routex-image` hasta R.87.
- D9: `openssh-sftp-server`, `openssh-scp` y `sshpass` **se quedan** (no escuchan; solo los usa
  `repair` sin aprovisionar; justificarlo en el análisis de riesgos). FileZilla sigue sirviendo
  en desarrollo con la cuenta `dev`.
- D10: SNMP v1/v2c solo de lectura y con aviso; escritura solo v3 `authPriv`.
- D11: SNMPv3 sin MD5 ni DES; SHA-1 con aviso. D12: orden 1 → 6 (la 4 antes si urge la WAN).

## Fase 1: ajustes de configuración (hecha, 2026-12-03)

Apps #44 (`endurecer-fase1`, merge `1caeb57`); meta-noxium `endurecer-fase1` → `routex-apps`.
- **dropbear** (`localoptions.h` de meta-noxium): sin `hmac-sha1`, `group14-sha1` ni firmas
  `ssh-rsa`; `MAX_AUTH_TRIES 6` (FileZilla con Pageant prueba varias claves),
  `MAX_UNAUTH_PER_IP 5`, `MAX_UNAUTH_CLIENTS 30`, `AUTH_TIMEOUT 120`. **Ese fichero nunca se
  había aplicado**: la receta de poky reescribe `${B}/localoptions.h` en `do_configure`; el
  `.bbappend` ahora lo añade detrás (`do_configure:append`). Comprobar con `strings` o nmap.
- **Inactividad SSH** (R.158): `users policy idle <min>` (1-60, 15 por defecto; consola y web,
  Access > Users) → dropbear `-I`. La consola relanza dropbear al guardar.
- **lighttpd**: TLS 1.2/1.3 solo ECDHE + AES-GCM/ChaCha20 (`ssl.openssl.ssl-conf-cmd`);
  cabeceras CSP `frame-ancestors 'none'`, `X-Frame-Options DENY`, `nosniff`,
  `Referrer-Policy same-origin`; sin listado de directorios; `max-connections 64`, petición
  hasta 128 MB (bundles), tiempos de lectura/escritura. `zinit` escribe ahora el fichero que
  `lighttpd.conf` incluye de verdad (antes el puerto configurado se ignoraba).
  **Con `nosniff`, todo CGI tiene que mandar `Content-Type`** (si no, el navegador enseña el
  HTML como texto): `content_type()` en `webif.sh`, llamada desde `header()`; los CGI que no
  usan `header()` lo mandan a mano. Tenerlo en cuenta en CGI nuevos.
- **SNMP** (D10, D11): comunidades `rw` heredadas servidas `ro` con aviso en el log; usuarios
  MD5 no se crean; `rw` sin `authPriv` pasa a `ro` con aviso; aviso para SHA-1; consola y web
  lo rechazan al configurar; `snmpd.conf` 0600; **SMUX (TCP 199) solo en 127.0.0.1** (antes
  en 0.0.0.0). En la consola el cifrado 3 es AES192 (2 = AES).
- **Cortafuegos** (h): `hashlimit` 60 conexiones nuevas/min por IP de origen a los puertos de
  gestión, antes del ACCEPT.
- **Imagen**: fuera `cligen` y `clixon` (D8).
- **Fallos anteriores encontrados en la prueba**:
  - `zinit` relanzaba un daemon caído con `/etc/init.d/<x> restart`; el de dropbear (poky)
    lleva `set -e` y sale en el stop si no hay nada que parar → 10 fallos → reinicio del
    equipo. Ahora stop (sin mirar el resultado) + start.
  - Una instalación lanzada por SSH se cortaba al cerrarse la sesión (inactividad o red):
    `upgradefw` ignora SIGHUP y SIGPIPE.
- Probado en placa (W5, 2026-12-03, bundle dev 0.1.7 svn 2): nmap antes/después, 6 intentos,
  idle, FileZilla/Tera Term, puerto web 8443, subida de bundle, SNMP v2c/v3 (`snmpset` v3
  authPriv OK), ráfaga cortada hacia la 60.ª, clixon fuera. Plan y resultados en las notas
  compartidas de la sesión (`fase1-prueba-en-placa.md`).
- Para probar en placa: **`routex-bundle-dev`** (el de producción deja root sin consola serie)
  con variante svn = suelo (`mkvariant.sh` de `/home/noxium/rauc-pruebas/fase5/`).

## Entradas de 2026-10 (origen de las fases)

## Web con sesiones (R.158, letra d)

HTTP Basic no tiene sesión ni logout. Pasar a login con formulario y sesión en el servidor
(cookie, caducidad por inactividad, logout). Es el cambio grande de la webif. Decidido que va
aquí (usuario, 2026-10-21).

## Autenticación mutua (R.190)

Además de la contraseña, credenciales de cliente por cuenta: claves SSH (ya en UCI) y, en la
web, certificado de cliente (lighttpd con `ssl.verifyclient`, que pone el sujeto en
`REMOTE_USER`) de una PKI del cliente (R.189, R.193-195). Una opción por canal: exigir
certificado o clave a las cuentas `admin`. **Dropbear no admite certificados** (ni X.509 ni
los de OpenSSH): valorar OpenSSH.

## `remote` (SFTP) y su clave

- Hoy `zlib/source/remote/remote.c` usa `sshpass -p <pass>` (contraseña en `argv`) y
  `UserKnownHostsFile=/dev/null` (sin comprobar el servidor: MITM).
- `0.1.0_factory.xml` trae contraseña y **clave SSH privada de SFTP comunes** (servidor de
  pruebas 192.168.0.100, usuario `user`); SNMP lee y escribe esa contraseña (`utnoxiumRoot.c`).
  En los proyectos el servidor es del cliente y Noxium le da la clave pública.
- **Con el CRA, una clave por equipo** (respuesta del 2026-10-22): par Ed25519 generado en el
  equipo en el primer arranque (`getrandom()`; con el U15, TRNG), guardado junto al `registry`
  en 0600 (no lo cambia la vuelta a fábrica); pública visible en consola y web y recogida por
  la B4J por `repair` antes de imprimir la etiqueta (lista por número de serie al cliente y
  **QR en la etiqueta** con la clave completa y la huella `SHA256:` en texto). Si se rota, la
  buena es la del equipo. El equipo verifica la clave de host o la CA del servidor (R.189).
  Valorar CA de SSH del cliente si el cliente SFTP lo admite.

## XML 0.1.0 (factory, oem y startup)

Por decidir (usuario, 2026-10-22): lo que hay son restos de otros proyectos y de laboratorio,
sin compatibilidad hacia atrás. Tarea propia con criterios de seguridad: fuera las
credenciales de `remote`, la clave VRRP y la comunidad SNMP `puiblic`; ningún usuario SNMPv3
de fábrica. El hilo 1 solo añadió el paquete `users`.

## Otros

- **Clave por equipo de `cry`**: hoy común; con ella, un hash cifrado de un `.nox` filtrado se
  descifra y se ataca por fuerza bruta. El `.nox` lleva el paquete `users` con los hashes
  cifrados (fase 1 del hilo 1): valorar la opción de exportar sin cuentas.
- **Un mismo fichero de configuración para toda la flota sin clave común** (pregunta del
  usuario, 2026-11-09, desde [[project-cra-actualizacion]]). Hoy la clave común hace tres
  cosas que se separan:
  1. *Autenticidad* del fichero: **firma** del NMS/operador; el equipo solo lleva la pública.
     Un fichero firmado vale para todos sin compartir secretos.
  2. *Secretos dentro del equipo*: **clave por equipo** (lo de arriba); al importar, el equipo
     descifra y vuelve a cifrar con la suya; nunca se exportan en claro.
  3. *Secretos dentro del fichero de flota* (PSK de IPsec, SNMPv3, RADIUS, NTP):
     - a) **Contraseña de exportación** elegida por el operador (scrypt/Argon2 + sal en la
       cabecera, AES-256-GCM): cabe en el `.nox` con un tipo de clave nuevo. Para
       importaciones automáticas (SNMP, `remote`) el cliente la fija al aprovisionar y el
       equipo la guarda cifrada con su clave: clave de grupo **del cliente**, no secreto de
       fábrica común (letra b).
     - b) **Cifrado para cada equipo** (CMS con varios destinatarios: clave aleatoria envuelta
       con la pública de cada uno; un fichero, unos cientos de bytes por equipo). Necesita par
       de claves por equipo e inventario en el NMS (R.189-195); un equipo robado se quita de
       la lista. Encaja con U15, R.83-84 y la PKI.
     - c) **Fichero en claro y firmado por canal autenticado** (HTTPS/SFTP con mTLS); no
       sirve para la exportación manual por la web.
  Propuesta: 1 y 2 siempre; para la flota, a) ahora y b) con U15 y PKI. Sin decidir.
- **Aprovisionamiento automático, nivel 3 (R.83-84)**: interesa (usuario, 2026-10-21). Sin USB
  accesible en el W5; arranque inicial por la SIM y la red móvil con el APN del `oem.xml`;
  descargar `<serie>.nox` del servidor del `oem.xml` comprobando su clave o su CA, mejor con
  identidad del equipo por certificado (producción o EST, R.193). Toca también el hilo 5.
- **NETCONF/RESTCONF (R.87)**: Clixon 7.8 ya está en la imagen; si se activa, las mismas
  cuentas y roles por PAM, traducidos a grupos NACM (RFC 8341).
- **R.184**: poder desactivar `console_at`, ZMODEM y cada canal de gestión (web, SSH, SNMP,
  NETCONF/RESTCONF).
- **`sftp-server` en producción**: `openssh-sftp-server` está en las dos imágenes, pero solo
  sirve a cuentas con `/bin/sh` (dropbear lanza el subsistema con la shell de la cuenta y
  `console` no admite `-c`), así que en producción solo `repair` sin aprovisionar. Decidir si
  se quita de `routex-image` (y ZMODEM queda como única vía) o se limita. En `-dev`, la cuenta
  `dev` de [[project-cra-credenciales]].
- **`openssh-scp`**: solo lo usa `test.sh` (el cliente `sftp` sí hace falta, para
  `remote`). Antes de quitarlo, ver si algo copia al equipo con `scp` (dropbear ejecuta
  `scp -t` en el servidor).
- **Revocación en IPsec (R.193)**: el plugin `curl` de strongSwan se queda para descargar
  CRL/OCSP (hilo 2, paso 4); netmng aún no configura revocación. Si no se usa, fuera curl.
- `lighttpd`: `dir-listing.activate = "disable"` explícito (el módulo lo arrastra lighttpd).
