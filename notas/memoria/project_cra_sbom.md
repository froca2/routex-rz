---
name: project-cra-sbom
description: CRA hilo 2, SBOM y CVE (letra a; R.182, R.188) — punto de partida del 2026-10-27 (cve-check sin activar, 2839 CVE sin parchear, 2742 del kernel por falta de exclusiones; SPDX 2.2 ya en cada imagen, apps fuera del SBOM) y plan en 6 pasos; paso 1 (cve-check en cada build) hecho en meta-noxium c3c7fe9
metadata:
  type: project
---

**Estado (2026-10-28): punto de partida medido; paso 1 hecho (`c3c7fe9`).** Hilo 2
de [[project-cra]] (letra a del Anexo I: sin vulnerabilidades explotables conocidas).
Requisitos: R.182 (procedimientos de endurecimiento entregables) y R.188 (nada obsoleto al
suministrar).

## Lo que hay

- poky `yocto-5.0.20-106` (rama `scarthgap-2026-09`), **139 commits por detrás de
  `origin/scarthgap`** (`yocto-5.0.20-245`, mirado el 2026-10-27). Trae `cve-check.bbclass`,
  `vex.bbclass`, `create-spdx-2.2`/`3.0` y `scripts/contrib/improve_kernel_cve_report.py`.
- **SBOM**: `poky.conf` ya hereda `create-spdx` (SPDX 2.2): cada imagen deja
  `*.spdx.tar.zst` en `deploy/images/routex-w5/` (1543 documentos en `routex-image`).
  `SPDX_INCLUDE_SOURCES = 0`.
- **CVE**: `cve-check` sin activar. Solo hay fuente NVD (`cve-update-nvd2-native`, API 2.0),
  accesible desde luna; sin `NVDCVE_API_KEY` la primera descarga tardó menos de lo temido
  (la base queda en `tmp/` y se actualiza cada 24 h).
- **Las apps propias no están en el SBOM**: `routex-image` no las lleva
  (`packagegroup-nox-apps` son paquetes de terceros); van en el `.nox`. Llevan código de
  terceros: `libnss-ato` 1.0 (tarball y parche en `libnss-ato/input`),
  `gpio/source/lsgpio*.c`, `gpio-event-mon.c` y `gpio-utils.*` (herramientas del kernel,
  GPL-2.0-only) y `include/uci.h` (OpenWrt, LGPL-2.1).

## Medición (2026-10-27)

`bitbake -R /tmp/claude-cve.conf routex-image --runall=cve_check -k`, con el `.conf` solo
con `INHERIT += "cve-check"` (sin tocar `local.conf` ni reconstruir la imagen). Resultado en
`build/tmp/log/cve/cve-summary.json` (copia `cve-summary-20261027203900.json`).

178 recetas de la placa: 2839 Unpatched, 15392 Patched, 48 Ignored, en 17 recetas. Las del
producto:

| Receta | Sin parchear | CVSS ≥ 7 | Notas |
|---|---|---|---|
| linux-renesas 6.12.43-cip7 | 2742 | 1388 | Casi todo falso positivo: la NVD compara por versión y `linux-renesas` no tiene el `cve-exclusion` de `linux-yocto` |
| curl 8.7.1 (`libcurl4`) | 16 | 13 | 2026-11856 y 2026-19931 (9.8) |
| openssh 9.6p1 | 15 | 0 | En la imagen solo `openssh-sftp-server`, `-sftp` y `-scp` |
| openssl 3.5.8 | 13 | 4 | 2026-84782 (8.2) |
| u-boot 2024.07 | 11 | 9 | Cargador de arranque (no sale en el manifest) |
| strongswan 5.9.14 | 10 | 3 | |
| libxml2 2.12.10 | 8 | 1 | |
| libpcre2 10.43 | 5 | 1 | |
| glibc 2.39 | 4 | 2 | 2026-5450 (9.8) |
| tar 1.35, rsyslog 8.2402.0, busybox 1.36.1, python3 3.12.14, TF-A 2.10 | 1-2 | — | busybox CVE-2022-48174 (9.8, ash) |

binutils, gnutls y expat también salen, pero solo se usan para compilar.

## Plan (propuesto 2026-10-27)

1. **`cve-check` en cada build — hecho (meta-noxium `c3c7fe9`, 2026-10-28)**: en
   `routex.conf`, `INHERIT += "cve-check"`, `CVE_CHECK_SHOW_WARNINGS = "0"` (si no, miles de
   avisos del kernel) y `CVE_CHECK_FORMAT_TEXT = "0"`; `NVDCVE_API_KEY` comentada en la
   plantilla y puesta por el usuario en el `local.conf` de luna. Cada imagen deja
   `<imagen>.rootfs-<fecha>.json` (unos 22 MB) junto al `.spdx.tar.zst`, comprobado con
   `routex-image-dev`. De paso, fuera los espacios duros (U+00A0) del sangrado de
   `LICENSE_FLAGS_ACCEPTED`. Falta: archivar el `.json` y el SBOM de cada release (paso 6);
   `vex` no hace falta por ahora.
2. **Kernel aparte**: `SPDX_INCLUDE_COMPILED_SOURCES:pn-linux-renesas = "1"` (en scarthgap
   también vale para SPDX 2.2), clon de `vulns.git` de kernel.org e
   `improve_kernel_cve_report.py` para la cifra real. El arreglo de fondo es la fase B
   (hilo 3), al último CIP 6.12.
3. **poky al día** con `origin/scarthgap` (los 139 commits; ver
   [[project-yocto-layer-cherry-pick]]) y volver a medir.
4. **Triaje** de lo que quede, por este orden: curl, openssl, strongswan, u-boot, glibc,
   libxml2, busybox, rsyslog. Para cada CVE, una de tres: subir o parchear en
   `meta-upgrades-scarthgap`; `CVE_STATUS` con motivo (sale como VEX); o quitar el paquete
   (`openssh-scp` y `openssh-sftp` sobran; `sftp-server`, en [[project-cra-servicios]]).
5. **SBOM de las apps**: documento SPDX del `.nox` con `libnss-ato`, las herramientas gpio,
   `uci.h` y las dependencias de ejecución.
6. **Procedimiento** (lo que se entrega por R.182): informe por release, revisión periódica de
   CVE nuevos sobre equipos ya entregados y criterio de triaje.

Los pasos 1 a 3 tocan Yocto: diff y lo aplica el usuario.
