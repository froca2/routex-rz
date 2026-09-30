---
name: project-yocto-layer-cherry-pick
description: "Estado de las capas Yocto de routex-rz6 — fase A de actualización a la punta de scarthgap hecha en ramas scarthgap-2026-09 (tmp como rollback); fase B (meta-renesas, kernel) pendiente"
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
- **Fase B — pendiente**: meta-renesas (`origin/scarthgap/rz`, 128 commits por detrás) sube el
  kernel 6.12.43-cip7 → 6.12.59-cip14. Hacerla aparte, con revalidación de hardware (GPIO,
  pinctrl, switch DSA, módem USB, SFP).

`meta-noxium` está bajo git desde el 2026-09-22 (remoto en luna.local).

**Why:** los cherry-picks solo tapaban lo que se veía (net-snmp, FRR) y dejaban abierta la
deuda de seguridad de más de un año de la rama estable; R.82 exige seguridad al día. Se
separa el kernel porque es donde una regresión cuesta más de localizar.

**How to apply:** antes de actualizar capas, comprobar los `.bbappend` atados a una versión
concreta contra la receta de la nueva punta (causa típica de "No recipes available for").
Pendiente a medio plazo: un fichero kas o manifiesto que fije las revisiones de cada capa.
