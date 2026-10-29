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
  (`git push luna main` desde `sdk 7`). Sin decidir si se retira.

**Antes de subir se revisó** árbol e historial: sin claves privadas, hashes de contraseña ni
binarios; `ROUTEX_DEV_ROOT_HASH` solo vacío y comentado en `local.conf.sample` (el valor real
está en `build/conf/local.conf`, fuera de la capa). Mantenerlo así: nada de secretos en la capa.

**Push hecho por Claude** como en [[feedback-read-only-suggestions]] (solo con visto bueno):
`sudo -n -u noxium git -C /nox/yocto-routex-rz6/meta-noxium push origin main`.

**Pendiente de decidir:** si Yocto pasa de "proponer el diff y lo aplica el usuario" a rama +
PR como las apps; si se invita a Nacho; si el correo `francisco.caceres@noxium.es` se añade a
la cuenta `froca2` para que GitHub asocie los commits.
