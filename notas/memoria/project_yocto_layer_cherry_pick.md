---
name: project-yocto-layer-cherry-pick
description: "Estado de las capas Yocto de routex-rz6 — fase A hecha en ramas scarthgap-2026-09 (tmp como rollback); puesta al día del 2026-10-28 en scarthgap-2026-10 (yocto-5.0.21-78); fase B (meta-renesas, kernel) pendiente"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-22T17:01:27.797Z
---

**Estado (2026-09-22): se abandona el cherry-pick y se actualiza la rama estable entera**, en
dos fases por riesgo:

- **Fase A — hecha y validada en placa (2026-09-23)**: poky, meta-openembedded
  y meta-arm están en una rama nueva **`scarthgap-2026-09`** creada desde la punta de
  `origin/scarthgap` (poky cbd62bb2a9 del 2026-09-16, 106 commits por encima de la etiqueta
  `yocto-5.0.20`; meta-oe b5874ea07d; meta-arm 0a4b911d). **La rama local `tmp` se conserva
  intacta como vuelta atrás** (`git switch tmp` en las tres). Trae FRR 9.1.3 (arregla la
  carrera de `zserv.api`, ver [[project-frr-routing]]), OpenSSL 3.2.4 → 3.5.8, glibc,
  ca-certificates de 2021 a 2026, y los commits de net-snmp antes cherry-pickeados.
  Build limpio (1 warning) y rutado correcto en placa. En `local.conf` se quitó
  `tools-profile` (lttng inútil sin CONFIG_TRACEPOINTS) y se añadió `rm_work`.
- **Puesta al día del 2026-10-28 (CRA hilo 2, paso 3; ver [[project-cra-sbom]])**: rama nueva
  **`scarthgap-2026-10`** desde `origin/scarthgap` en las tres (`git switch -c scarthgap-2026-10
  --track origin/scarthgap`): poky `b6ae714a1d` (`yocto-5.0.21-78`, 139 commits), meta-oe
  `2db6aece32` (59), meta-arm sin cambios. Avance rápido: `scarthgap-2026-09` no llevaba nada
  propio. **Vuelta atrás: `git switch scarthgap-2026-09`** (y `tmp` sigue). Trae gcc 13.5
  (recompila todo), openssl 3.5.9, python3 3.12.15, expat 2.8.3 y parches de CVE. De paso se
  quitó de meta-noxium el `pseudo_git.bb` 1.9.3+git de `meta-upgrades-scarthgap` y el
  `PREFERRED_VERSION_pseudo` de `routex-image.bb`: con prioridad 15 tapaba al pseudo de poky
  (1.9.8 en la fase A, ahora 1.9.11). `bitbake -p` y `routex-image` limpios (solo el aviso
  de clixon por TMPDIR, que ya estaba); meta-noxium `4110de9` y `260c267`; **probada en placa** (lo principal, 2026-10-28). Para la próxima: mientras
  las ramas no lleven commits propios, basta `switch -c scarthgap-AAAA-MM --track
  origin/scarthgap`.
- **Fase B — kernel resuelto sin meta-renesas** (2026-11-04): CIP puro 6.12.112-cip33 desde
  el `.bbappend` de meta-noxium, rama `kernel-cip33` probada en placa y fusionada, PR #2 (ver
  [[project-cra-kernel]]). `meta-renesas` sigue en `tmp`; ponerlo al día (fase B2) es opcional.

`meta-noxium` está bajo git desde el 2026-09-22 (remoto en luna.local).

**Why:** los cherry-picks solo tapaban lo que se veía (net-snmp, FRR) y dejaban abierta la
deuda de seguridad de más de un año de la rama estable; R.82 exige seguridad al día. Se
separa el kernel porque es donde una regresión cuesta más de localizar.

**How to apply:** antes de actualizar capas, comprobar los `.bbappend` atados a una versión
concreta contra la receta de la nueva punta (causa típica de "No recipes available for").
Pendiente a medio plazo: un fichero kas o manifiesto que fije las revisiones de cada capa.
