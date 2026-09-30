---
name: project-ntp-auth
description: "Requisito de cliente NTPv4 con autenticación en sbox — zcrond y consola hechos y probados en placa con claves simétricas del ntpd de busybox; webif hecha; pendiente probarla y parche de busybox"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-21T16:32:46.043Z
---

Requisito del cliente (2026-09-21): el equipo debe tener un **cliente NTPv4 con
autenticación**. Solo el cliente; el `ntpd -l` que sirve hora a la LAN (lanzado por zinit)
se queda **sin** autenticación, por decisión del usuario.

**Hecho y probado en placa (2026-09-22)** contra un chrony con la misma clave: sincroniza autenticado, y con la clave cambiada falla como debe. Se usa el `ntpd` de busybox 1.36.1, que ya traía
`CONFIG_FEATURE_NTP_AUTH` activado desde `meta-noxium/.../busybox/configs/ntpd.cfg`. Solo
soporta claves simétricas **MD5 y SHA1**. `zcrond/sched_task_sync.c` escribe
`/var/run/ntp-client.keys` (0600) y lanza `ntpd -n -q -k ... -p keyno:N:server`; con auth
activa pero mal configurada no sincroniza (nunca cae a NTP sin autenticar). Consola
`mod_ntp.c` con `auth/keyid/keytype/key` (clave cifrada con `cry_pwd_cipher`) y un
`mod_crosscheck`. Validadores compartidos `chk_is_ntp_*` en `include/chk_n.h`.
`zcrond/Makefile` necesitó `-lcrypto`.

**Webif hecha (2026-09-22, sin probar en placa):** `protocols-ntp.sh` con los cuatro campos y
tipos `ntpkey-sha1`/`ntpkey-md5` nuevos en `webif/source/revalidate.c`. El campo oculto
`_old` se toma de lo guardado (no del formulario), a diferencia del patrón de DDNS que se
copió, que pierde la clave nueva si un guardado falla por otro campo.

**Pendiente:** parche opcional de busybox para rechazar explícitamente respuestas sin
MAC (hoy se rechazan comparando contra memoria de pila sin inicializar, `ntpd.c:1811`);
decidir si con auth activa se quita el respaldo a la hora de red móvil (NITZ,
`SOURCE_NETWORK`), que no es NTP pero tampoco está autenticado.

**Why:** si el requisito exigiera AES-CMAC (RFC 8573, que prohíbe MD5) o NTS, busybox no
vale y habría que pasar a chrony (`chrony_4.5.bb` en meta-networking). No se ha confirmado
el texto literal del requisito.
