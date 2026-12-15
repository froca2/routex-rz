---
name: project-cra-servicios
description: CRA hilo 6, endurecimiento de servicios (d, h, e) — propuesta en 6 fases aprobada el 2026-12-03 (D1-D12); fase 1 (dropbear, TLS y cabeceras, SNMP, hashlimit, idle SSH) y fase 2 (sesiones web, CSRF, faillock) y fase 3 (certificado por equipo, huellas, mTLS) y fase 4 (canales de gestión: paquete mgmt, cadena MGMT, guarda, WAN cerrada de fábrica, SMS sin puerta trasera) probadas en placa y fusionadas en apps (#44, #45, #46, #48); fase 5 (clave SFTP por equipo, CA de host, %serial, XML sin secretos que siguen a la imagen) probada y apps #49 fusionada; fase 6 (cry con clave por equipo, .nox con frase, provision oem, %serial/%unesa en APN) probada y apps #50 fusionada: hilo cerrado
metadata:
  type: project
---

Hilo 6 de [[project-cra]] (letras d, h, e). Requisitos: R.77, R.83-84, R.87, R.157-160,
R.184, R.188-195. Cuentas y roles en [[project-cra-roles]]; la hora en [[project-cra-hora]].

## Estado (2026-12-15)

Propuesta aprobada el 2026-12-03 (con D9 cambiada y `MAX_AUTH_TRIES 6`). **Fase 1 hecha**:
probada en placa y fusionada en apps (#44, `main` `1caeb57`); meta-noxium rama
`endurecer-fase1` (SRCREV `22cd335`) con PR a `routex-apps` pendiente de fusionar.
**Fase 2 hecha** (2026-12-04): probada en placa y fusionada en apps (#45, `main`
`2884be5`); meta-noxium rama `endurecer-fase2` (SRCREV `932f5dc`, lleva también la fase 1)
con PR a `routex-apps` pendiente. **Fase 3 hecha** (2026-12-09): probada en placa y
fusionada en apps (#46, `main` `a3d7ccd`) y en meta-noxium (#18, SRCREV `a3d7ccd`,
`routex-apps` `f001bf8`): **cerrada**. **Fase 4 hecha** (2026-12-11): probada en placa
y fusionada en apps (#48, `main` `7366b97`); meta-noxium PR #19 (`endurecer-fase4`, SRCREV
`7366b97`, `branch=main`) fusionada en `routex-apps` (`8a1aeb4`): **cerrada**. **Fase 5
hecha** (2026-12-14): probada en placa y fusionada en apps (#49, `main` `79405d1`);
meta-noxium PR #20 y #21 (`endurecer-fase5`, SRCREV `79405d1`, `branch=main`) fusionadas
en `routex-apps` (`bb4c84a`): **cerrada**. **Fase 6 hecha** (2026-12-15): probada en placa
y fusionada en apps (#50, `main` `59b18b6`); meta-noxium `endurecer-fase6` (SRCREV
`59b18b6`, `branch=main`) PR #22 fusionada en `routex-apps` (`0a4aa55`): **cerrada. Las 6 fases
hechas.**

## Fase 6: `cry` con clave por equipo y `.nox` con frase (hecha, 2026-12-15)

Letra e; R.192 (y R.191). Diseño aprobado el 2026-12-15 (P1-P16 con las recomendaciones).
Apps #50 (`main` `59b18b6`); meta-noxium PR #22 (`endurecer-fase6`, SRCREV `59b18b6`,
`branch=main`) fusionada en `routex-apps` (`0a4aa55`).

- **Clave del equipo**: 32 bytes aleatorios en `/etc/ssl/private/cry.key` (0600, en
  `/data/ssl-private`, que ya montaba `routex-data` desde la fase 5), índice `0x40`. La crea
  la librería la primera vez que hace falta y solo si el directorio está montado (otro
  `st_dev` que `/etc`). Todo lo que se cifra en el equipo la usa (contraseñas, hashes, APN,
  `remote`, syslog guardado). `cry key status` da su id (SHA-256 truncado, no la clave).
- **Clave común**: de las 10 de `cry_key_get.c` queda solo la 0, **solo para leer** lo
  anterior (aviso en el log una vez por proceso); nunca se cifra con ella. **Quitarla antes
  de la primera release** (P3). Si la clave del equipo no descifra algo (placa sustituida,
  clave borrada, datos alterados), error en el log una vez por proceso.
- **`.nox` con frase**: tipo `CONF_KDF` (4), índice `0x41`; scrypt N=2^15 r=8 p=1 y sal de
  16 bytes en el AAD; frase de 12 a 127 caracteres. Al exportar, los secretos del XML pasan
  de la clave del equipo a la de la frase (sustitución textual de los valores `"vxFok...`);
  al importar, a la del equipo que importa (también los heredados con la clave común, y
  `xml_import` hace lo mismo opción a opción). **Sin frase no se exporta.** Los `.nox`
  heredados se importan con aviso. Aviso si el XML es de otro número de serie.
- **Frase**: `parameters -k` la lee por stdin (vacía = la guardada); sin `-k`, la guardada
  (SNMP). Guardada en `remote.@server[0].nox_passphrase` cifrada con la clave del equipo
  (consola `remote` → `nox-passphrase`, web System > Remote, solo escritura); viaja dentro
  del `.nox` (cifrada con la propia frase), así una placa de sustitución la recupera.
  Consola: `save` con `remote` o `zmodem` pide la frase sin eco (dos veces al exportar,
  Enter = la guardada). Web: campos en System > Configuration.
- **`provision oem <fichero.nox>`** (frase por stdin, P15): oem del cliente con los secretos
  con la clave del equipo, a `startup` y `running`; `provision status` imprime
  `oem-source sha256:<huella del .nox>` (o `image`). La B4J ya no usa `cry` (P10).
- **Marcadores** (P16): `%serial` y `%unesa`, con prefijo y sufijo, en usuario y contraseña
  de las APN (`wanvisor`) y en el usuario de `remote`; sin aprovisionar, error en el log y
  el valor sin resolver. Para clientes con APN por equipo sin `oem.xml` por equipo.
- Otros: SNMP ya no devuelve la contraseña de APN en claro (GET vacío); `config` falla si
  un XML de la imagen lleva valores cifrados; `cry say` enseña la cabecera de un `.nox`
  con frase; fuera `autopass` y `fautopass`.
- **Probado en placa** (2026-12-15, bundle dev svn 2, plan `fase6-prueba-en-placa.md` en
  las notas compartidas): migración al instalar, exportar e importar por web, consola y
  SFTP, rechazos, placa sustituida recuperada con el `.nox`, `.nox` heredado, frase
  guardada con las órdenes de SNMP, `provision oem`, marcadores en QMI. Sin probar en placa:
  el GET SNMP de la contraseña de APN (revisado en el código) y el error de los marcadores
  con el UNESA de relleno.
- **Vuelta a fábrica real** (borrar secretos de usuario, logs, etc., hasta `factory.xml`,
  con una pulsación más larga del botón): al hilo 7 ([[project-cra-fabrica]]).

## Fase 5: clave SFTP por equipo y XML sin secretos (hecha, 2026-12-14)

Letras b y e; R.189, R.192. Diseño aprobado el 2026-12-14 (P1-P11 con las recomendaciones;
`sshpass` se queda en la imagen, D9).
- **Clave del equipo**: `webcert sftp init|pubkey|rekey`, Ed25519 hecha con OpenSSL en
  formato openssh-key-v1, en `/etc/ssl/private/sftp_ed25519` (0600, bind de
  `/data/ssl-private`: sobrevive a actualizaciones y a la vuelta a fábrica; no va en UCI ni
  en el `.nox`). Sin `.pub`: la pública sale de la privada. zinit la crea en el primer
  arranque; `provision status/done` sacan `sftp ssh-ed25519 SHA256:…` y `sftp-pubkey
  ssh-ed25519 AAAA… <serie>` (**B4J debe tolerarlas**). Rotación: consola `remote device-key
  rekey <serie>` y web **New Device Key**, con aviso en el log (vieja y nueva).
- **remote**: SFTP solo con esa clave (`BatchMode`, `IdentitiesOnly`, sin contraseña ni
  `sshpass`); fuera `remote.key` (la clave común; netmng borra `/home/root/.ssh/remote_privkey`
  y `remote.key` desaparece de UCI al guardar). Servidor comprobado por `hostkey` (huella,
  `KnownHostsCommand`) o `hostca` (`@cert-authority`). **Sin `hostca`, solo claves de host
  sin certificado** (`HostKeyAlgorithms`): con certificado de host en el servidor, la huella
  sola fallaba ("REMOTE HOST IDENTIFICATION HAS CHANGED"), fallo de la fase 3 del hilo 4. Con
  las dos y servidor con certificado, **decide la CA** (comportamiento de OpenSSH; lo dice la
  ayuda). `%serial` en el usuario (una cuenta por equipo con el mismo `oem.xml`; sin número
  de serie no conecta); `%%` descartado (un `%` no es usuario válido). Si el servidor rechaza
  la clave, el log da su huella; aviso con ftp/tftp ("cleartext").
- Consola `remote`: `hostca` (con o sin comillas), `device-key rekey`, `info` con la clave y
  el usuario resuelto, `crosscheck` (sftp con dirección necesita `hostkey` o `hostca`). Web
  System > Remote con la clave, Host CA y ayuda; Remote, Upgrade y Configuration sin campos
  de clave privada (**Configuration mandaba la contraseña cifrada al navegador**: ahora
  `dummy`). SNMP: los campos `.encrypt` no se leen (contraseña de `remote` = "").
- **XML 0.1.0** (factory y oem DEF): sin reglas "Prueba" ni ACL de laboratorio, sin
  `com2sec`, sin la reserva DHCP, `remote` solo `protocol sftp`, dos APN sin nombre ni
  credenciales (wanvisor toma las dos primeras secciones como las fijas de cada SIM),
  banner "Routex W5".
- **Los XML por defecto siguen a la imagen** (meta-noxium `routex-parameters.init`): antes
  solo se copiaban en el primer arranque y una actualización no los cambiaba.
  `factory.xml` se iguala siempre; `oem.xml` y `startup.xml` solo si siguen siendo la copia
  de la imagen (huellas `.oem.md5` y `.startup.md5` en `/data/parameters`; en los equipos
  de antes, igual que el factory/oem viejo). Así llegan también a los equipos de almacén;
  lo guardado en el equipo no se toca (`oem.xml` cambiado: aviso en el log). Corre en
  `S05`, antes de la hora: las huellas quedan con fecha de 1970.
- **Prueba en placa** (2026-12-14, contra `boxserver` con usuario `rtxsftp` enjaulado,
  `AuthorizedKeysFile /etc/ssh/authorized_keys/%u` y certificado de host de una CA de
  prueba): pasos 0-8 bien (clave, sin y con la pública, huella buena y mala, CA buena y
  ajena, `%serial` con "Invalid user rtx-<serie>" en el servidor, rotación, SNMP, vuelta a
  fábrica, actualización con XML viejos). `snmpset` v3 sin probar (sin usuario v3).
  Incidencia: un `routex-parameters.init` con CRLF (`sh` no lo ejecuta) dejó la placa sin
  `/data/parameters` montado; `/data` intacto, vuelta a la otra ranura.
- **Pendiente aparte**: con SNMP apagado, `/etc/snmp/snmpd.conf` se queda del último
  arranque con SNMP (comunidades y contraseñas v3 en claro, 0600): zinit solo lo escribe si
  está encendido; debería borrarlo.

### Si el cliente quiere una sola clave para toda la flota (2026-12-14)

Preguntar antes qué quiere de verdad; tres respuestas, de mejor a peor:
1. **Una sola cuenta en el servidor** (ya funciona): todos con el mismo usuario y cada uno
   con su clave; la B4J recoge `sftp-pubkey` de `provision done` y el servidor las acepta
   en `authorized_keys` o, mejor, con `AuthorizedKeysCommand` contra el inventario de la B4J
   (baja = quitarla del inventario).
2. **Una sola línea de confianza: certificados SSH de usuario** (**para más adelante**,
   cuando un cliente lo pida): el cliente firma la pública de cada equipo con su CA
   (`ssh-keygen -s ca-flota -I <serie> -n <usuario> -V +2y equipo.pub`) y el servidor pone
   `TrustedUserCAKeys`; bajas con `RevokedKeys` (KRL) y renovación antes de caducar. Cada
   equipo conserva su clave. **Falta**: `webcert sftp cert import` (el certificado es
   público) y que `remote` lo pase con `CertificateFile`. Poco desarrollo, sin secretos.
3. **Un par compartido** (alternativa de P4, solo si lo exige; decisión y riesgo del
   cliente, en su análisis de riesgos): se pierde la revocación por equipo y la trazabilidad,
   y un equipo comprometido entrega la de toda la flota.
   - **Sin desarrollo, con root** (fábrica o B4J al aprovisionar, nunca el cliente en
     producción, que no tiene shell): copiar la privada de flota en
     `/etc/ssl/private/sftp_ed25519` (root, 0600). `webcert` la acepta si es **Ed25519
     OpenSSH sin contraseña** (otro tipo se descarta y genera una propia sin avisar); no
     queda marcada como importada; sobrevive a actualizaciones y vuelta a fábrica.
   - **Para que la cargue el cliente** (1-2 días con prueba en placa, solo si lo pide):
     `webcert sftp import` (validar, escribir atómico 0600, `LOG_WARNING` con la huella y
     marca "importada" que `rekey` quita), consola `remote device-key import` y web solo
     admin, aviso "fleet key imported" en `remote info`, web y `provision status`. Nunca en
     UCI, `oem.xml` ni `.nox`.

## Fase 4: canales de gestión (hecha, 2026-12-11)

R.77, R.184, D7. Diseño aprobado el 2026-12-09 (P1-P9 con las recomendaciones).
- **Paquete UCI `mgmt`**: `channel` `ssh`, `web` y `snmp` con `lan`, `wan`, `tunnel` (on/off)
  y `src` (hasta 8 orígenes v4/v6 en CIDR, solo para WAN y túneles; la LAN la filtra la ACL);
  `console` con `zmodem`, `at` y `sms`. Fábrica (D7): `lan on`, `wan off`, `tunnel on`,
  `src` vacío; `zmodem on`, `at on`, `sms off`. El `oem.xml` del cliente abre `wan` con su
  NMS. Equipos sin paquete `mgmt` quedan con la WAN cerrada (avisar en la release).
- **Cortafuegos** (netmng `firewall.c`): cadena `MGMT` tras `ACL_WAN`/`ACL_LAN` (se suman),
  con el `hashlimit` de la fase 1 y `LOG` "MGMT drop: " a 6/min. Un `src` no válido en UCI
  **cierra** WAN y túneles (no abre a cualquiera) y `netmng mgmt status` dice "INVALID".
  Cambiar `mgmt`, `ssh`, `uhttpd` o `snmp` relanza el cortafuegos.
- **Guarda**: tiene que quedar web o SSH con alguna interfaz (SNMP no cuenta; la consola serie
  es el último recurso, R.78). Consola y web lo rechazan y avisan si se corta el canal propio;
  netmng, para lo importado o `uci` a mano, abre SSH en la LAN y lo registra.
- `uhttpd.main.enable` real (consola `web enable`, System > Settings); SSH `enable` y `port`
  reales (antes `ssh@ssh[0]` sin punto: dropbear siempre en el 22 y `password_disable` nunca
  aplicado; **nota de release: ahora se aplica**). `ssh password_disable` en la consola;
  consola y web lo rechazan sin ninguna clave de usuario.
- **ZMODEM** y **`console_at`** desactivables. **SMS**: fuera `AT*secret` (shell de root con la
  clave común de `cry`) y los teléfonos fijos de Noxium; con `sms on`, lista de teléfonos
  obligatoria; remitente validado (inyección en `proc_shell`); por SMS solo lecturas y
  `AT*ZSIM`, sin órdenes encadenadas.
- Consola: módulo `mgmt`; web: **Access > Management** con ayuda.
- De paso: syslog con `imklog` (kernel warning o peor; antes los `LOG` del cortafuegos solo
  salían en `dmesg`); consola con tope de `MOD_MAX_ARGS` de 32 (cada módulo fija el suyo) y
  aviso de demasiados argumentos o comillas sin cerrar (antes la línea se perdía en
  silencio); wanvisor crea `/etc/qmi` y `/etc/ppp/chatscripts` (la receta `routex-apps`
  borra los directorios vacíos y la WAN móvil no arrancaba con la imagen de bitbake);
  `AT*ZSIM=` no funcionaba nunca (`argc == 5` con 7 campos).
- **Prueba en placa** (2026-12-10/11, pasos 0-10 y comprobación final con el bundle de
  `0d6db5b`): todo bien. WAN por SFP a otro W5 (con NAT) y por el módem con SIM.
- **Pendiente aparte** (ajeno a la fase): syslog `peers` admite solo 3 (`MOD_MAX_ARGS 4`,
  `argc < 6`; la ayuda dice 5); QoS podría dejar las listas entre comillas con el tope de 32;
  SMS: `mdm_send_sms()` y `mdm_send_sms_segment_quectel()` esperan 10 s tras el Ctrl+Z
  (Quectel hasta 120 s), por qué quedaban SMS sin borrar, y órdenes por SMS con Fibocom
  (`mdm_send_sms_segment` solo sabe Quectel); zserial (TCP 40000/50000) sin filtro de origen
  (R.77); sin comprobar la vuelta a `/etc/network/iptables.up.run`; `system-settings.sh`
  vacía `ssh.authorizedKeys`. El ACL de laboratorio (`10.37.44.0/24`) sigue en el XML de
  fábrica: lo quita la fase 5.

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
4. **Control de los canales de gestión** (R.77, R.184): hecha, ver arriba. `web.enable` real, guarda contra
   apagar el último canal, interfaces y orígenes por canal (cadena `MGMT`), gestión cerrada
   en la WAN de fábrica (D7), `console_at` y ZMODEM desactivables.
5. **Clave SFTP por equipo y XML 0.1.0 sin secretos** (b, e; R.189, R.192): ver abajo.
6. **`cry` con clave por equipo** (e; R.192): hecha, ver arriba.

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

- **Clave por equipo de `cry`** (hecho en la fase 6): era común; con ella, un hash cifrado de un `.nox` filtrado se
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
  Propuesta: 1 y 2 siempre; para la flota, a) ahora y b) con U15 y PKI. **Hechos 2 y a)
  en la fase 6**; 1 (firma) y b) quedan para U15 y la PKI.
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
