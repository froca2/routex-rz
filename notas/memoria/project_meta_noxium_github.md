---
name: project-meta-noxium-github
description: La capa meta-noxium en GitHub (froca2/meta-noxium-rz), remotos en luna y cómo se hace el push
metadata:
  type: project
---

Desde el 2026-10-29 la capa `meta-noxium` está en un repo **privado** de GitHub:
`https://github.com/froca2/meta-noxium-rz` (`git@github.com:froca2/meta-noxium-rz.git`), rama
`main`. Primer push: `9bca309` (22 commits, todos de `froca <francisco.caceres@noxium.es>`).
Igual que las apps ([[project-apps-github]]).

**Por qué:** copia fuera de luna, trazabilidad para el CRA ([[project-cra-sbom]]) y el mismo
flujo que las apps si se decide trabajar con ramas y PR.

**Remotos en `/nox/yocto-routex-rz6/meta-noxium` (luna):**
- `origin` = GitHub, por SSH con la clave `~/.ssh/id_ed25519_github` de `noxium`
  (`Host github.com` en su `~/.ssh/config`). `main` sigue a `origin/main`.
- `luna` = el antiguo `http://luna.local/git/Noxium/meta-noxium-rz.git`, que pide
  credenciales HTTP. Se conserva como espejo; si se mantiene, lo actualiza el usuario
  (`git push luna main` desde `sdk 7`). Sin decidir si se retira. El 2026-10-29
  `git fetch luna` + `git log main..luna/main` no dio nada: GitHub tiene todo lo de luna.

**Antes de subir se revisó** árbol e historial: sin claves privadas, hashes de contraseña ni
binarios; `ROUTEX_DEV_ROOT_HASH` solo vacío y comentado en `local.conf.sample` (el valor real
está en `build/conf/local.conf`, fuera de la capa). Mantenerlo así: nada de secretos en la capa.

**Flujo (decidido por el usuario 2026-10-29): ramas y PR, como las apps**
([[feedback-read-only-suggestions]]). Claude trabaja en `/nox/yocto-routex-rz6/meta-noxium`
como `noxium`: `git pull` en `main`, `git switch -c <tema>`, editar, `bitbake`, commit con
`-c user.name=froca -c user.email=francisco.caceres@noxium.es`, `git push -u origin <tema>` y
pasar el enlace de la PR (sin `gh`: el que imprime el push o la web). Nunca a `main`.
**Ojo:** ese clon es también el árbol de build; mientras esté en una rama, `bitbake` construye
esa rama. Al acabar, volver a `main` (y `git pull` tras la fusión) y avisar al usuario de en
qué rama queda el árbol. La sesión de Claude de `noxium` en luna usa el mismo clon.

**Colaborador:** Nacho (`NachoNoxium`), lo invita el usuario (anunciado el 2026-10-29).

**Correo:** `francisco.caceres@noxium.es` añadido a la cuenta `froca2` y ahora su correo
principal (2026-10-29), así que GitHub asocia los commits de la capa a la cuenta.
