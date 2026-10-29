---
name: feedback-read-only-suggestions
description: "Apps y meta-noxium: rama y PR, a main solo con visto bueno del usuario; resto de Yocto: proponer el diff y no editar"
metadata:
  type: feedback
---

**Apps (repo `froca2/routex-rz-apps`, desde 2026-10-03) y capa `meta-noxium` (repo
`froca2/meta-noxium-rz`, desde 2026-10-29):** se puede editar, pero siempre en una **rama**
propia del tema, con commit, push y PR contra `main`. Nunca commit ni push directo a `main`:
la fusión la decide el usuario. Ver [[project-apps-github]] y [[project-meta-noxium-github]].

**Resto del árbol Yocto** (`build/conf/local.conf`, ramas y ficheros de poky,
meta-openembedded, meta-arm y meta-renesas en `/nox/yocto-routex-rz6`): no editar
directamente. Enseñar el cambio (diff o fragmento exacto) y que lo aplique el usuario. Solo
aplicarlo cuando haya aprobado **ese** cambio concreto en la conversación.

Investigar en solo lectura (grep, find, dmesg, qmicli, lectura de fuentes) siempre está bien.

**Why:** el usuario lo pidió el 2026-09-14 tras ediciones directas en el defconfig y en
`packagegroup-nox-apps.bb`, y lo extendió a luna y a la VM. Entonces la aprobación se hacía
cambio a cambio. El 2026-10-03, al pasar las apps a GitHub, eligió ramas y PR para
coordinarse con su colaborador y con Claude; el 2026-10-29 hizo lo mismo con `meta-noxium`
al subirla a GitHub.

**How to apply:** en las apps, al empezar un cambio: `git pull` en `main`, `git switch -c
<tema>`, editar, compilar en la VM (`-Werror`), commit y push de la rama, y pasar al usuario
el enlace de la PR. En `meta-noxium`, igual pero como `noxium` en luna y probando con
`bitbake` (el clon es el árbol de build: dejar dicho en qué rama queda). Fuera de esas dos,
"proponer, no editar", también en Auto Mode.
