---
name: project-notas-github
description: "Repo de notas (esta carpeta) en GitHub privado froca2/routex-rz desde el 2026-12-14; luna queda como remoto espejo; clave de FOX-PC-05 dada de alta; para dar acceso a Nacho"
metadata:
  type: project
---

**Desde el 2026-12-14 el repo de notas está en GitHub**, privado:
`git@github.com:froca2/routex-rz.git`. Es el `origin` y `main` lo sigue. El repo antiguo de
luna (`froca@luna.local:git/routex-rz.git`, en `/home/froca/git/routex-rz.git`) queda como
remoto `luna`, con el mismo historial hasta `67b41ff`. No se actualiza solo: si se mantiene,
`git push luna main` a mano; está sin decidir si se retira.

**Motivo:** dar acceso a Nacho, que no tiene cuenta en luna (`/home/froca` es `750`). En
GitHub se le añade como colaborador, como con las apps y meta-noxium. Se descartó abrirle una
cuenta en luna y mover el repo a `/srv/git` con un grupo: más mantenimiento (cuenta, VPN,
claves) y le daba una shell en luna.

**Claves SSH en la cuenta `froca2`:** `noxium@sbox-rz` (VM), `noxium@luna` y, desde el
2026-12-14, `froca@FOX-PC-05` (`~/.ssh/id_ed25519` de Windows). Antes nunca se había hecho
push a GitHub desde Windows.

**Pendiente:**
- Añadir a Nacho como colaborador (Settings → Collaborators).
- PC de casa: dar de alta su clave pública en `froca2` (o crear una) y
  `git remote set-url origin git@github.com:froca2/routex-rz.git` (y
  `git remote add luna froca@luna.local:git/routex-rz.git` si se quiere el espejo).

**Fuera de git:** `doc/` (manuales de fabricantes marcados "Confidential", p. ej.
`doc/FN920C04/`). Nada de secretos en las notas: ahora las lee más gente.

Relacionado: [[project-apps-github]], [[project-meta-noxium-github]], [[project-fn920c04]].
