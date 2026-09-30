---
name: feedback-webif-secret-fields
description: Patrón correcto para campos secretos en las páginas haserl de webif (cifrado con cry y detección de cambios con _old)
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-22T14:49:38.496Z
---

Al escribir o revisar un campo secreto en `webif/files/www/cgi-bin/*.sh`:

1. **Argumento de `cry` siempre entre comillas**: `$(/usr/bin/cry pwd cipher "$var")`, y lo
   mismo con `$CRY`. `pwd_cipher` y `b64_cipher` exigen un único argumento (`cry.c`); sin
   comillas, un secreto con espacio se parte, `cry` falla por stderr y se guarda **vacío**
   sin error visible.
2. **El campo oculto `_old` se toma de lo guardado, no del formulario**: asignar
   `FORM_x_old="$FORM_x"` al final de `load_configuration` y pintar
   `value="$FORM_x_old"`. Si se pinta desde `$FORM_x`, un guardado que falla por otro campo
   repinta la página con el secreto nuevo en claro como referencia, y en el siguiente envío
   parece "sin cambios" y se descarta.

**Why:** los dos fallos estaban copiados en casi todas las páginas con secretos (DDNS, APN,
WAN, SNMP, IKEv2, DMVPN, RADIUS/TACACS+, servidor remoto). Se corrigieron el 2026-09-22
tras reproducirlos en placa; ninguno daba error visible.

**How to apply:** en cualquier página nueva con secretos, partir de `protocols-ntp.sh` o de
`protocols-dynamicdns.sh` ya corregidas, no de una página antigua. Al buscar llamadas a
`cry`, buscar también `$CRY`: una búsqueda de `cry pwd cipher` en minúsculas no las ve.
