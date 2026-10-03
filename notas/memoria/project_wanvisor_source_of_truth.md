---
name: project-wanvisor-source-of-truth
description: "Dónde están las fuentes válidas de las apps (GitHub y sus clones) y qué copias están viejas"
metadata:
  type: project
---

Desde el 2026-10-03 la fuente de verdad de las apps (wanvisor, netmng, zlib…) es el repo de
GitHub `froca2/routex-rz-apps`, con clones en la VM (`/home/noxium/sbox/apps`) y en luna
(`/home/noxium/sbox-apps`). Detalle en [[project-apps-github]].

**Copias viejas, no usar:** `/nox/sbox/apps` y `/nox/quec/nox/apps` en luna, y
`~/sbox-apps.rsync-old` (el espejo rsync anterior).

**Why:** el 2026-09-11 se analizó `/nox/sbox/apps` en luna y se propuso un diseño de QMI sobre
código antiguo. El 2026-09-13 se dio una sugerencia sobre `busca_ipv4_ipv6()` de `ifas.c`
basada en una versión **recordada** de la función que ya no existía ("Te estás confundiendo
de fuentes").

**How to apply:** antes de citar o parchear un fichero de las apps, `git pull` en el clon y
**releerlo**, aunque se haya leído antes en la misma sesión. Si se trabaja en una rama, mirar
esa rama. Nunca fiarse del recuerdo de un fichero.

Acceso a la VM desde luna (sigue haciendo falta para compilar):
`ssh -p 22222 noxium@<IP VPN de FOX-PC-05>`. La IP **cambia entre sesiones**: ante "No route
to host", preguntarla y volver a aceptar la clave de host
(`ssh-keyscan -p 22222 -t ed25519 <ip> >> ~/.ssh/known_hosts`).
