---
name: feedback-strncpy-macro
description: "En sbox usar la macro STRNCPY(dst, src) en vez de fun_strncpy(dst, sizeof(dst), src) siempre que el destino sea un array"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-18T04:56:05.945Z
---

Al copiar cadenas en sbox, usar `STRNCPY (dst, src)` (`include/macros.h:42`, definida como
`fun_strncpy(d, sizeof(d), o)`) en lugar de llamar a `fun_strncpy()` con el `sizeof`
escrito a mano. Vale siempre que el tamaño del primer parámetro se pueda calcular con
`sizeof`, es decir cuando el destino es un array y no un puntero.

**Why:** el usuario creó la macro precisamente porque el `sizeof` explícito se le había
quedado apuntando al buffer equivocado varias veces al copiar y pegar líneas. Es más corto
y elimina esa clase de error.

**How to apply:** en propuestas y edits, escribir `STRNCPY (p->wan.iface[i].name, src)`.
Reservar `fun_strncpy()` con tamaño explícito para cuando el destino sea un puntero y el
tamaño venga de otro sitio. Al copiar desde `pshmem` sigue haciendo falta el cast, ver
[[feedback-shmem-volatile-cast]].
