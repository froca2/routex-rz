---
name: project-cra-servicios
description: CRA hilo 6, endurecimiento de servicios — entradas que salen del hilo 1: web con sesiones (R.158), autenticación mutua (R.190), clave SFTP por equipo para remote, limpieza de los XML 0.1.0, clave por equipo de cry, aprovisionamiento automático (R.83-84) y NETCONF (R.87); sin empezar
metadata:
  type: project
---

**Estado (2026-10-26): sin empezar; solo entradas.** Hilo 6 de [[project-cra]] (letras d, h,
e). Requisitos: R.83-84, R.87, R.158, R.184, R.188-195. Lo de cuentas y roles está en
[[project-cra-roles]]; la hora, en [[project-cra-hora]].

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
