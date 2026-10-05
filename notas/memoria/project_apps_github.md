---
name: project-apps-github
description: Las apps en GitHub (froca2/routex-rz-apps), clones en VM y luna, flujo de ramas y PR
metadata:
  type: project
---

Desde el 2026-10-03 las aplicaciones propias están en un repo **privado** de GitHub:
`https://github.com/froca2/routex-rz-apps` (`git@github.com:froca2/routex-rz-apps.git`), rama
`main`. Es la fuente de verdad; sustituye a "la VM es la fuente de verdad + espejo rsync".

**Clones**
- VM `sbox-rz`: `/home/noxium/sbox/apps` (era el árbol original; se hizo `git init` encima).
  Push por SSH con la clave `~/.ssh/id_ed25519` (`noxium@sbox-rz`), añadida a la cuenta
  `froca2`. Identidad global `froca <fro.caceres@proton.me>`, `core.autocrlf false`.
- luna: `/home/noxium/sbox-apps` como `noxium`. Clave propia `~/.ssh/id_ed25519_github`
  (`noxium@luna`) con `Host github.com` en `~/.ssh/config` (la `id_ed25519` de siempre se
  queda para entrar en la VM). Clonado el 2026-10-03 con identidad local `froca
  <fro.caceres@proton.me>` y `core.autocrlf false`. El espejo rsync anterior se borró
  ese mismo día.

**Flujo (decidido por el usuario 2026-10-03):** ramas y PR. Claude y el colaborador trabajan
en una rama (`git switch -c <tema>`), commit, push y PR contra `main`; a `main` solo llega con
el visto bueno del usuario. El usuario puede hacer commit directo en `main`. No hay `gh` ni en
la VM ni en FOX-PC-05: la PR se abre con el enlace que imprime `git push` o desde la web.
Antes de citar o parchear código: `git pull` (o `git fetch` + mirar la rama que toque).

**Colaborador:** Nacho (GitHub `NachoNoxium`), invitado al repo en octubre de 2026. Trabaja
en sus propias ramas (la primera, `ipsec-netmng`, ver [[project-ipsec]]). Al revisar sus ramas:
comprobar que el commit incluye los ficheros nuevos y que la rama está al día con `main`.

**`.gitignore`:** `build/`, `output/`, `*.o`. Cada app deja sus binarios en su `output/`;
comprobado con `make all` (RZ/G2UL) y `git status` limpio. **No poner `*.d`**: casa con los
directorios de fuentes `init.d`, `etc-init.d`, `etc-pam.d` (pasó en el primer commit,
arreglado en `e017eeb`).

**Ficheros CRLF**: unos veinte; se guardan tal cual (sin `.gitattributes` ni conversión).
Ver [[feedback-crlf-files]].

`make backup` y los `apps-backup-*.tar.gz` de `/home/noxium/sbox` se mantienen como red de
seguridad (decisión del usuario).

Al entrar en la VM, `~/quenv` pregunta el SDK (1 = i.MX287, 2 = RZ/G2UL, otro = HOSTCC); el
árbol es el mismo para ambos. Por `ssh` no interactivo no sale el menú: exportar
`PHOME`/`SDK_SUBNAME` y cargar el `environment-setup` a mano.
