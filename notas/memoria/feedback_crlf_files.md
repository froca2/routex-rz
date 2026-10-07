---
name: feedback-crlf-files
description: En el árbol sbox puede haber ficheros con finales CRLF; un sed con ancla $ falla en silencio y Python en modo texto los pasa a LF
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-21T16:32:39.579Z
---

En el árbol de apps de sbox puede haber ficheros con finales de línea **CRLF** (lo era
`zcrond/Makefile`, que el usuario pasó a LF el 2026-09-22; puede haber otros). Un `sed 's/...$/.../'` no casa sobre ellos porque
el `\r` queda antes del fin de línea, y **no da error**: el fichero sale igual.

**Why:** pasó el 2026-09-21 añadiendo `-lcrypto` a `zcrond/Makefile`: el sed no hizo nada y
se llegó a subir el fichero sin cambios a la VM antes de darse cuenta.

**How to apply:** antes de editar un fichero con sed o por ancla de línea, comprobar el
final (`od -c` o `file`). Si es CRLF, editar en binario (python con `b'...\r\n'`) para
conservar el CRLF y no convertir el fichero entero; y verificar siempre el resultado con
`grep` en la VM, no solo que el comando termine sin error.

**También con Python en modo texto** (2026-10-07): `open(p).read()` traduce `\r\n` a `\n`
y al escribir con `newline=''` el fichero entero queda en LF, sin error. Pasó con
`include/proc_n.h` (se fusionó así en la PR #12 y se devolvió a CRLF en la PR #13) y con
`netmng/Makefile` (visto en el `git diff --stat`: 177 líneas cambiadas para añadir una).
Leer y escribir con `newline=''` (o en binario) y mirar siempre el `--stat` antes del
commit: un número de líneas desproporcionado delata la conversión.
