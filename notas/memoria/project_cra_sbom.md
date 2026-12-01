---
name: project-cra-sbom
description: CRA hilo 2, SBOM y CVE (letra a; R.182, R.188) — punto de partida del 2026-10-27 (cve-check sin activar, 2839 CVE sin parchear, 2742 del kernel por falta de exclusiones; SPDX 2.2 ya en cada imagen, apps fuera del SBOM) y plan en 6 pasos; paso 1 (cve-check en cada build) hecho en meta-noxium c3c7fe9; paso 2 medido: el kernel tiene 1917 CVE reales sin parchear (412 con CVSS ≥ 7), unos 415 tras subir a CIP 6.12.112-cip33; paso 3 hecho (capas en scarthgap-2026-10): fuera del kernel de 76 a 40 sin parchear (openssl, libxml2 y rsyslog a 0); paso 4 (triaje) hecho: fuera del kernel 0 sin parchear, con parches y CVE_STATUS en meta-upgrades-scarthgap/recipes-cve (9bca309), probado en placa con IPsec (PSK, RSA, DPD y, el 2026-12-01, CA) salvo u-boot
metadata:
  type: project
---

**Estado (2026-10-28): punto de partida medido; paso 1 hecho (`c3c7fe9`); paso 2 medido
(1917 CVE reales en el kernel) y `SPDX_INCLUDE_COMPILED_SOURCES` aplicado en `routex.conf`;
paso 3 hecho (capas en `scarthgap-2026-10`, fuera del kernel de 76 a 40); paso 4 hecho
(triaje: fuera del kernel 0 sin parchear, en `recipes-cve`, meta-noxium `9bca309`); paso 5
hecho (`make sbom`, PR #28 fusionado); paso 6 decidido (2026-10-29, ver
[[project-cra-cve-procedimiento]]), con `cve-report.py` (meta-noxium PR #1) y `fotas` (apps PR #29) fusionados. meta-noxium
`f92274c` (`routex.conf`, paso 2) y `4110de9`/`260c267` (pseudo, paso 3); imagen probada
en placa, IPsec incluido (2026-10-29; CA el 2026-12-01; falta u-boot).** Hilo 2
de [[project-cra]] (letra a del Anexo I: sin vulnerabilidades explotables conocidas).
Requisitos: R.182 (procedimientos de endurecimiento entregables) y R.188 (nada obsoleto al
suministrar).

## Lo que hay

- poky `yocto-5.0.20-106` (rama `scarthgap-2026-09`), 139 commits por detrás de
  `origin/scarthgap` el 2026-10-27; **al día desde el 2026-10-28** (`yocto-5.0.21-78`, rama
  `scarthgap-2026-10`, ver "Paso 3"). Trae `cve-check.bbclass`,
  `vex.bbclass`, `create-spdx-2.2`/`3.0` y `scripts/contrib/improve_kernel_cve_report.py`.
- **SBOM**: `poky.conf` ya hereda `create-spdx` (SPDX 2.2): cada imagen deja
  `*.spdx.tar.zst` en `deploy/images/routex-w5/` (1543 documentos en `routex-image`).
  `SPDX_INCLUDE_SOURCES = 0`.
- **CVE**: `cve-check` sin activar. Solo hay fuente NVD (`cve-update-nvd2-native`, API 2.0),
  accesible desde luna; sin `NVDCVE_API_KEY` la primera descarga tardó menos de lo temido
  (la base queda en `tmp/` y se actualiza cada 24 h).
- **Las apps propias no están en el SBOM de la imagen**: `routex-image` no las lleva
  (`packagegroup-nox-apps` son paquetes de terceros); van en el `.nox`. SBOM propio desde el
  paso 5 (`make sbom`, PR #28).

## Medición (2026-10-27)

`bitbake -R /tmp/claude-cve.conf routex-image --runall=cve_check -k`, con el `.conf` solo
con `INHERIT += "cve-check"` (sin tocar `local.conf` ni reconstruir la imagen). Resultado en
`build/tmp/log/cve/cve-summary.json` (copia `cve-summary-20261027203900.json`).

178 recetas de la placa: 2839 Unpatched, 15392 Patched, 48 Ignored, en 17 recetas. Las del
producto:

| Receta | Sin parchear | CVSS ≥ 7 | Notas |
|---|---|---|---|
| linux-renesas 6.12.43-cip7 | 2742 | 1388 | Sin filtrar: la NVD compara por versión y `linux-renesas` no tiene el `cve-exclusion` de `linux-yocto`. Filtrado: 1917 (ver "Kernel: cifra real") |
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

## Kernel: cifra real (paso 2, 2026-10-28)

**Método** (en luna, como `noxium`):

1. `vulns.git` de kernel.org clonado en `/nox/yocto-routex-rz6/vulns`, fuera de las capas
   (`git pull` antes de cada medición; el 2026-10-28 estaba en `604accad56`).
2. SPDX del kernel con los ficheros compilados (`SPDX_INCLUDE_COMPILED_SOURCES`, que fuerza
   `SPDX_INCLUDE_SOURCES` solo para el kernel): `recipe-linux-renesas.spdx.json` en
   `tmp/deploy/spdx/2.2/routex_w5/recipes/`, unos 21 MB, con 3152 `.c` compilados (los
   mismos que `debugsources.list`). Solo se filtran `.c`/`.h`; Makefile, Kconfig, etc. se
   quedan.
3. El script de poky 5.0.20 lee SPDX 2.2, pero **falla con el `.json` de cve-check de
   scarthgap** (`KeyError: 'detail'`: ese formato no trae `issue[].detail`). Apaño sin
   tocar poky: copia del informe con `detail = ""` en cada issue. poky `6a0c63f249`
   ("validate that cve details field exists", ya en `scarthgap-2026-10`) debería quitar el
   apaño: sin comprobar.
4. `python3 poky/scripts/contrib/improve_kernel_cve_report.py --spdx <recipe-linux-renesas.spdx.json>
   --datadir ../vulns --old-cve-report <copia del .json de la imagen> --new-cve-report <salida>`.
   La versión la toma del informe (`6.12.43-cip7+git` → 6.12.43, como un 6.12.43 sin los
   parches propios de CIP y Renesas).

**Cifras** (imagen `routex-image-dev` del 2026-10-28):

| | NVD sin filtrar | CNA del kernel sin SPDX | CNA + compilados |
|---|---|---|---|
| Sin parchear | 2742 | 7108 | **1917** |
| Ignorados por no compilados | — | — | 5191 |

- De los 2742 de la NVD: 1925 no compilados, 9 arreglados y **808 confirmados**. Se suman
  **1109** que publica el CNA del kernel y la NVD no daba como sin parchear (casi todos sin
  CVSS de la NVD), y 81 CVE antiguos que solo están en la NVD (1999-2018), para cerrar con
  `CVE_STATUS` como hace el `cve-exclusion` de linux-yocto.
- **CVSS ≥ 7: 412** (57 con ≥ 9), pero solo 809 de los 1917 tienen CVSS de la NVD.
- 1728 se arreglan en un 6.12.y posterior; **1502 hasta 6.12.112**, que es el último CIP
  (`v6.12.112-cip33`). Tras subir a él quedarían unos **415** (226 arreglados en 6.12.113-114,
  aún no en CIP; 108 sin arreglo en 6.12.y; los 81 antiguos), con 46 de CVSS ≥ 7 conocido.
- **Conclusión**: no eran falsos positivos en su mayoría. El filtro quita ruido, pero confirma
  unos 1900 reales por ir 70 versiones estables por detrás: la **fase B (hilo 3) es lo más
  urgente del hilo 2**, antes que el triaje de los paquetes de usuario.
- De paso: el kernel lleva `CONFIG_BTRFS_FS=y`, superficie innecesaria en un router; reducir
  el defconfig en la fase B baja también la cifra.

## Paso 3: capas al día (2026-10-28)

poky, meta-openembedded y meta-arm en la rama nueva `scarthgap-2026-10` (detalle y vuelta atrás
en [[project-yocto-layer-cherry-pick]]); de paso, fuera el pseudo 1.9.3 propio de
meta-noxium. `routex-image` construida limpia; informe
`routex-image-routex-w5.rootfs-20261028145008.json`. Comparado con
`/tmp/claude-cvecmp.py` de luna (sin parchear por receta del rootfs, sin kernel ni `-native`)
contra la medición del 27-10 y contra la de `routex-image-dev` del 28-10 (capas viejas, misma
base NVD): las dos dan lo mismo, así que **todo lo que baja es por las capas, no por la NVD**.

| Receta | Versión | Sin parchear antes → después | CVSS ≥ 7 antes → después |
|---|---|---|---|
| curl | 8.7.1 | 16 → **9** | 13 → 7 |
| openssh | 9.6p1 | 15 → **9** | 0 → 0 |
| openssl | 3.5.8 → 3.5.9 | 13 → **0** | 4 → 0 |
| strongswan | 5.9.14 | 10 → 10 | 3 → 3 |
| libxml2 | 2.12.10 | 8 → **0** | 1 → 0 |
| libpcre2 | 10.43 | 5 → 5 | 1 → 1 |
| glibc | 2.39 | 4 → **3** | 2 → 2 |
| tar | 1.35 | 2 → 2 | 0 → 0 |
| busybox | 1.36.1 | 1 → 1 | 1 → 1 |
| python3 | 3.12.14 → 3.12.15 | 1 → 1 | 0 → 0 |
| rsyslog | 8.2402.0 | 1 → **0** | 1 → 0 |
| **Total del rootfs** | | **76 → 40** | **26 → 14** |
| u-boot (fuera del rootfs) | 2024.07 | 11 → 11 | 9 → 9 |
| TF-A (fuera del rootfs) | 2.10 | 1 → 1 | 0 → 0 |
| linux-renesas (NVD sin filtrar) | 6.12.43-cip7 | 2742 → 2742 | — |

- Bajan: curl 7 (CVE-2026-8286, -13608 parcheados; -8458, -8924, -9547, -12064, -82209 con
  `CVE_STATUS`), openssh 6 (3 parches, 3 `CVE_STATUS`), openssl 13 (3.5.9), libxml2 8, glibc 1
  (CVE-2026-6238) y rsyslog 1 (CVE-2026-19654).
- Quedan en curl 9, 7 de CVSS ≥ 7: CVE-2026-11856 y -19931 (9.8), -18924 y -8927 (9.1),
  -80230, -80231 y -8932 (7.5). Siguen siendo lo primero del triaje (paso 4).
- u-boot y TF-A no están en el `.json` de la imagen (no van en el rootfs), solo en
  `log/cve/cve-summary.json`: el informe por release (paso 6) tiene que sumarlos.

## Paso 4: triaje (2026-10-28)

Todo en `meta-noxium/meta-upgrades-scarthgap/recipes-cve/<receta>/` (un bbappend por
receta, parches con `CVE:` y `Upstream-Status`) más una línea en
`meta-routex/recipes-core/busybox/busybox_%.bbappend`. meta-noxium `9bca309`; `routex-image`
construida limpia (informe `routex-image-routex-w5.rootfs-20261028164415.json`).
**Resultado: fuera del kernel, 0 sin parchear** (antes 40 en el rootfs + 11 de u-boot + 1 de
TF-A). Lo no parcheado sale como *Ignored* con motivo (VEX).

Hechos en los que se apoya (rootfs extraído y apps `8d30d12`):
- libcurl la cargan solo el plugin `curl` de strongSwan (CRL/OCSP; un handle por descarga,
  sin autenticación) y `fmhttp` de rsyslog (sin uso: **quitado**). curl sin nghttp2 ni gssapi.
- De openssh solo van `sftp`, `scp` y `sftp-server`; `/usr/bin/ssh` es dropbear. `remote`
  usa `sftp user@[addr]:file dst` (sin `-r`), así que **`openssh-sftp` hace falta**; `scp`
  solo lo usa `test.sh`.
- pcre2 sin JIT; tar solo en `upgradefw` (`tar -xpf … -C /`); python3 solo por los scripts
  de FRR; glibc sin gconv; `/bin/sh` es bash, pero busybox tiene el applet `ash`.
- u-boot (`smarc-rzg2ul_defconfig`): con `CMD_DHCP`/`BOOTP` y `FS_EXT4`; sin `PROT_TCP`,
  `CMD_NFS`, squashfs ni `FIT_SIGNATURE`.

| Receta | CVE | Decisión |
|---|---|---|
| curl | 7168, 8927, 11856 (Digest) | `PACKAGECONFIG:remove = "digest-auth"` + not-applicable-config |
| | 6429 (.netrc) | `--disable-netrc` + not-applicable-config |
| | 18924 (HTTP/2), 19931 (Negotiate) | not-applicable-config (sin nghttp2, sin gssapi) |
| | 8932, 80230, 80231 | ignored: ningún usuario pone certificado de cliente, `PINNEDPUBLICKEY` ni `NATIVE_CA` |
| rsyslog | — | `PACKAGECONFIG:remove = "fmhttp"` (endurecimiento) |
| strongswan | 78123, -124, -127, -129, -130, -131, -132, -135 | parches oficiales de download.strongswan.org/security (`.sig` sin comprobar) |
| | 78126 (eap-aka), 78134 (eap-ttls/peap) | not-applicable-config: plugins no compilados |
| u-boot | 42040, 57254-57259, 46728 (+ 2025-24857) | los 11 parches de poky (`${COREBASE}/meta/recipes-bsp/u-boot/files`), que el `SRC_URI =` de meta-renesas perdía |
| | 29007, 29008 (TCP), 29009 (NFS) | not-applicable-config |
| glibc | 5450 (scanf `%mc`), 5928 (ungetwc) | backport de `release/2.41/master` (`1a74f82eed`, `8941538b92`) sin los tests |
| | 2010-4756 (glob) | upstream-wontfix |
| busybox | 2022-48174 | quitado el `SRC_URI:remove` del parche de poky (venía del primer commit sin motivo) |
| openssh | 106553, -555, -584, -586, -587 | not-applicable-config: sin sshd ni ssh-keygen (el cliente `ssh` sí va desde la fase 3 del hilo 4, por `remote`) |
| | 106582, -585 (compresión) | not-applicable-config: sin sshd y el cliente sin compresión (`Compression=no` por defecto, sin `-C`) |
| | 106583 (`$`/`\` en el usuario) | ignored: el único usuario es el de `remote`, validado a `[A-Za-z0-9._-]` (apps `98b8691`) |
| | 106552 (sftp recursivo) | ignored: `remote` no usa `-r` |
| libpcre2 | 89160 | backport de `4889caf3` (10.48) rehecho para 10.43 |
| | 89156, 89161 (JIT) / 89157, 89158 (32 bits) | not-applicable-config / not-applicable-platform |
| tar | 18477, 18508 | ignored: sin `-G/-g` ni `--one-top-level` en el equipo |
| python3 | 2025-12781 | ignored: nada usa `altchars` ni `urlsafe_b64decode` |
| TF-A | 2023-31339 | not-applicable-platform (AMD Zynq) |

- **curl se queda** por el plugin de strongSwan (revocación online, R.193). Si al tratar la
  PKI se decide no comprobar la revocación en el equipo, fuera curl entero
  (`PACKAGECONFIG:remove:pn-strongswan = "curl"`).
- Los `ignored` dependen del uso actual: **revisarlos si cambia** (otra app con libcurl,
  tar con `-G`, código Python nuevo, sftp recursivo).
- **Probado en placa (2026-10-29)**: DHCP funciona y `busybox ash -c 'echo $((1+2*3))'` da 7.
  **IPsec probado con esta imagen (`9bca309`, Nacho, 2026-10-29)**, dos W5 por `sfp0`: PSK,
  RSA y DPD bien (ver [[project-ipsec]]). El modo CA falló por usar certificados de otro
  escenario y se repetirá cuando vuelva Nacho, pero en ese intento el Routex respondedor
  sí validó la cadena del otro extremo (`using trusted ca certificate`, `reached self-signed
  root ca`, `authentication … successful`): el código parcheado de x509 se ejercitó sin
  problemas. **CA completa probada el 2026-12-01** (Nacho, ya con el kernel CIP 6.12):
  autenticación mutua por certificados de una CA de prueba, tráfico LAN↔LAN y recuperación
  tras cortar el SFP; ver [[project-ipsec]]. **u-boot sin probar**: en desarrollo se arranca de SD
  con el u-boot que Aries dejó grabado en la SPI, no con el nuestro; se probará con el
  arranque seguro desde eMMC ([[project-cra-arranque]]).

## Plan (propuesto 2026-10-27)

1. **`cve-check` en cada build — hecho (meta-noxium `c3c7fe9`, 2026-10-28)**: en
   `routex.conf`, `INHERIT += "cve-check"`, `CVE_CHECK_SHOW_WARNINGS = "0"` (si no, miles de
   avisos del kernel) y `CVE_CHECK_FORMAT_TEXT = "0"`; `NVDCVE_API_KEY` comentada en la
   plantilla y puesta por el usuario en el `local.conf` de luna. Cada imagen deja
   `<imagen>.rootfs-<fecha>.json` (unos 22 MB) junto al `.spdx.tar.zst`, comprobado con
   `routex-image-dev`. De paso, fuera los espacios duros (U+00A0) del sangrado de
   `LICENSE_FLAGS_ACCEPTED`. Falta: archivar el `.json` y el SBOM de cada release (paso 6);
   `vex` no hace falta por ahora.
2. **Kernel aparte — medido (2026-10-28)**: `SPDX_INCLUDE_COMPILED_SOURCES:pn-linux-renesas
   = "1"` en `routex.conf` (meta-noxium `f92274c`), clon de `vulns.git` e `improve_kernel_cve_report.py`. Método y
   cifras en "Kernel: cifra real". El arreglo de fondo es la fase B (hilo 3), al último CIP 6.12.
3. **Capas al día — hecho (2026-10-28)**: rama `scarthgap-2026-10`; fuera del kernel, de 76
   a 40 sin parchear (ver "Paso 3"). Imagen probada en placa (lo principal funciona, 2026-10-28).
4. **Triaje — hecho (2026-10-28, meta-noxium `9bca309`)**: fuera del kernel 0 sin parchear (ver
   "Paso 4"). `openssh-sftp` no sobra (lo usa `remote`); `scp` y `sftp-server`, en
   [[project-cra-servicios]].
5. **SBOM de las apps — hecho (2026-10-29, rama `sbom-apps`, fusionada en la PR #28)**: `make sbom`
   (dentro de `make all`) ejecuta `apps/sbom.py` sobre `output/apps-rzg2ul.tar.gz` y deja
   `output/apps-rzg2ul.spdx.json` (SPDX 2.2, validado con `pyspdxtools`):
   - `routex-rz-apps` (`BUILD_VERSION`, commit de git, `LicenseRef-Noxium`) con los 214
     ficheros (SHA1/SHA256).
   - Terceros: `libnss-ato` 1.0 (`LGPL-3.0-or-later`, según su `copyright`; CONTAINS, con
     sus ficheros) y `include/uci.h` (`LGPL-2.1-only`, BUILD_DEPENDENCY_OF).
   - DEPENDS_ON de la imagen sacado del DT_NEEDED de los 37 ELF: glibc, openssl, uci,
     libxcrypt, libpam y net-snmp, con versión si se pasa `MANIFEST=<.manifest>` (por
     defecto `$PHOME/yocto-image/routex-image-routex-w5.rootfs.manifest`, que en la VM aún no
     está: la carpeta tiene lo del i.MX287). Un soname nuevo sin dar de alta en `SONAMES` es
     error.
   - `apps/gpio` (copias GPL-2.0-only de `tools/gpio` para validar el paso a character
     devices; no estaba en `APPS_ALL`) **borrado** en la misma rama (usuario, 2026-10-29).
   - Las apps no añaden fuentes de CVE propias: lo que cargan está en el informe de la
     imagen; `libnss-ato` (sin CPE en NVD) se revisa a mano.
6. **Procedimiento — decidido (2026-10-29)**: en [[project-cra-cve-procedimiento]], con las
   decisiones del usuario, `scripts/cve-report.py` (meta-noxium PR #1) y `fotas` en
   el repo de apps (PR #29), fusionados. Abajo, la propuesta original.
   **Procedimiento** (lo que se entrega por R.182): informe por release, revisión periódica de
   CVE nuevos sobre equipos ya entregados y criterio de triaje. **Propuesto (2026-10-29),
   faltan decisiones del usuario**: dónde se archivan las releases (propuesta
   `/nox/releases/routex-w5/<versión>/` en luna), cada cuánto se revisa (propuesta: mensual,
   `--runall=cve_check` sobre la etiqueta de la release y cruce con el KEV de CISA), plazos
   (propuesta: 14 días CVSS ≥ 9, 30 días ≥ 7) y quién notifica a ENISA/CSIRT lo explotado
   activamente (art. 14 del CRA, aviso en 24 h). El informe sale del `.json` de cve-check:
   el SPDX de Yocto lleva CPE pero no los CVE parcheados (visto en openssl). Bloquea:
   `fotas` (genera el `.nox`) no está en git y sigue con lo del i.MX287 (`mcu 1`,
   `new-version 6 3 1 3`, busca `apps-1.0.tar.gz`).

Los pasos 1 a 3 tocan Yocto: diff y lo aplica el usuario.
