---
name: project-cra-cve-procedimiento
description: CRA hilo 2, paso 6 — procedimiento de CVE por release del W5 (entregable de R.182, cumple R.188) con las decisiones del usuario del 2026-10-29 (archivo en /nox/releases/routex-w5/<versión>/ de luna, revisión mensual con KEV de CISA, 14 días CVSS ≥ 9 y 30 días ≥ 7, notifica froca); scripts/cve-report.py (meta-noxium, rama cve-report) y fotas en el repo de apps (rama fotas); 4 CVE del kernel en el KEV
metadata:
  type: project
---

**Estado (2026-10-29): procedimiento decidido por el usuario; herramientas en dos ramas sin
fusionar** (meta-noxium `cve-report`, apps `fotas`). Paso 6 de [[project-cra-sbom]], hilo 2
de [[project-cra]]. Es lo que se entrega por **R.182** (procedimientos de endurecimiento) y
lo que garantiza **R.188** (nada con vulnerabilidades conocidas al suministrar). Sin
probar todavía de punta a punta: la primera release del W5 será la prueba.

## Decisiones (usuario, 2026-10-29)

| Tema | Decisión |
|---|---|
| Archivo | `/nox/releases/routex-w5/<versión>/` en luna, con `SHA256SUMS` y de solo lectura |
| Revisión | Mensual (primera semana): `cve_check` sobre la release y cruce con el KEV de CISA |
| Plazos (desde que se confirma que afecta) | CVSS ≥ 9: 14 días; ≥ 7: 30 días; resto: siguiente release; en el KEV: lo antes posible |
| Notificación a ENISA/CSIRT (art. 14) | froca; suplente por nombrar |

## 1. Alcance

Todo lo que va en un W5:
- Imagen Yocto `routex-image`: rootfs, kernel `linux-renesas`, u-boot y TF-A (los dos
  últimos no están en el `.json` de la imagen, solo en `log/cve/cve-summary.json`).
- Apps propias (`.nox`), con su SBOM `apps-rzg2ul.spdx.json` (`make sbom`, PR #28). Lo que
  cargan de la imagen ya sale en el informe de la imagen; `libnss-ato` (sin CPE en la NVD) y
  el código propio se revisan a mano.

## 2. Al hacer una release

Versión SemVer según [[project-versioning]]. En luna como `noxium` (ver `pendiente.md` §3).

1. **Etiquetas**: `w5-<versión>` en meta-noxium y en el repo de apps (anotadas, en el commit
   de `main` que se entrega). Las otras capas no son nuestras: se apunta su commit en
   `capas.txt` (`git -C <capa> rev-parse HEAD` y rama de poky, meta-openembedded, meta-arm,
   meta-renesas y meta-noxium).
2. **Imagen**: `bitbake routex-image` (con `cve-check` en `routex.conf` desde `c3c7fe9`, deja
   `<imagen>.rootfs-<fecha>.json` y `*.spdx.tar.zst`). Antes, `git -C vulns pull`.
3. **Kernel filtrado**: `python3 poky/scripts/contrib/improve_kernel_cve_report.py --spdx
   build/tmp/deploy/spdx/2.2/routex_w5/recipes/recipe-linux-renesas.spdx.json --datadir vulns
   --old-cve-report <.json de la imagen> --new-cve-report kernel-cve.json`. Con poky
   `scarthgap-2026-10` ya **no hace falta el apaño de `detail`** (comprobado el 2026-10-29).
4. **KEV**: `curl -sSfo kev.json https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json`.
5. **Informe**: `meta-noxium/scripts/cve-report.py --summary build/tmp/log/cve/cve-summary.json
   --kernel kernel-cve.json --kev kev.json --title "Routex W5 <versión>" <.json de la imagen>
   > cve-report.md`. Markdown con: resumen por receta (sin parchear, CVSS ≥ 7 y ≥ 9,
   ignorados, en KEV), los del KEV, la lista de sin parchear fuera del kernel, la cifra del
   kernel y todos los *Ignored* con su motivo (`detail` + `description`, que es el VEX
   que se puede enseñar). Sale con código 2 si algún CVE del KEV sigue sin parchear.
6. **Apps** (en la VM, en la etiqueta): `make` (incluye `pack` y `sbom`, con
   `MANIFEST=<.manifest de la imagen>` para las versiones) y `make base` →
   `output/BAS_<versión>_H6S4.bin.nox`.
7. **Criterio para entregar (R.188)**: ninguno del KEV sin parchear; fuera del kernel, ninguno
   sin parchear sin triaje (parche o `CVE_STATUS` con motivo en `recipes-cve`); el kernel en
   el último CIP 6.12 disponible. **Hoy no se cumple por el kernel** (ver "Situación").
8. **Archivo** en `/nox/releases/routex-w5/<versión>/`:

   | Fichero | De dónde |
   |---|---|
   | `routex-image-routex-w5.rootfs.wic.gz` (o lo que se grabe), `.manifest` | `deploy/images/routex-w5/` |
   | `routex-image-routex-w5.rootfs.spdx.tar.zst` | ídem (SBOM de la imagen) |
   | `routex-image-routex-w5.rootfs-<fecha>.json`, `cve-summary.json`, `kernel-cve.json` | cve-check, paso 3 |
   | `kev.json`, `cve-report.md` | pasos 4 y 5 |
   | `BAS_<versión>_H6S4.bin.nox`, `apps-rzg2ul.tar.gz`, `apps-rzg2ul.spdx.json` | `apps/output/` |
   | `capas.txt` | paso 1 |
   | `SHA256SUMS` | `sha256sum * > SHA256SUMS`, al final |

   Después, `chmod -R a-w`. La carpeta `/nox/releases` aún no existe (crearla de `noxium`).
   La copia fuera de luna queda a criterio del usuario.

## 3. Revisión mensual

Primera semana de cada mes, por cada release con equipos en campo (y la actual en desarrollo):
1. `cve_check` de nuevo con la base NVD del día. Si el árbol de luna está en la misma
   versión que la release (`capas.txt` coincide), basta con `bitbake routex-image
   --runall=cve_check`. Si no, `git worktree` de cada capa en el commit de `capas.txt` y un
   `build-<versión>` con la plantilla (`TEMPLATECONF`), compartiendo `DL_DIR` y
   `SSTATE_DIR`; no hace falta construir la imagen. **Por probar la primera vez.**
2. Kernel filtrado, KEV del día y `cve-report.py` como en la release; guardar el informe en
   `/nox/releases/routex-w5/<versión>/revisiones/<AAAA-MM>.md` (la carpeta de la release
   sigue de solo lectura salvo `revisiones/`).
3. Comparar con el informe anterior: lo nuevo sin parchear y lo nuevo en el KEV se trían.
4. Revisar los *Ignored* que dependen del uso (curl, tar, python3, openssh-sftp; lista en
   "Paso 4" de [[project-cra-sbom]]) si algo ha cambiado en las apps.
5. Apuntar en `pendiente.md` lo que salga, con su plazo.

Fuera de la revisión mensual, un CVE crítico publicado (aviso de CIP, strongSwan, OpenSSL…)
o un aviso de un cliente se trata igual en el momento.

## 4. Triaje y plazos

- **¿Afecta?** Igual que en el paso 4: ¿se compila? (configuración, `PACKAGECONFIG`, ficheros
  del kernel por SPDX), ¿se usa en el equipo?, ¿es alcanzable desde la red? Si no afecta,
  `CVE_STATUS` con el motivo en `meta-upgrades-scarthgap/recipes-cve/<receta>/` (sale como
  *Ignored* en el informe). Si afecta, parche o versión nueva.
- **Plazos** desde que se confirma que afecta: **CVSS ≥ 9, 14 días; ≥ 7, 30 días**; el resto,
  en la siguiente release. **En el KEV: lo antes posible**, sin esperar a la revisión, y
  además el art. 14 (abajo).
- **Arreglo** = release PATCH nueva (imagen y/o `.nox`) con su propio archivo e informe.
  Las actualizaciones de seguridad son gratuitas y separadas de las funcionales cuando se
  pueda (Anexo I, parte II, 8).

## 5. Vulnerabilidad explotada activamente (art. 14 del CRA)

- **Se aplica desde el 11-09-2026** (art. 71.2), también a productos puestos en el mercado
  antes del 11-12-2027 (art. 69.3): **ya obliga para el Routex i.MX287 en campo** y para el W5
  desde la primera unidad entregada.
- Plazos desde que se tiene conocimiento: **alerta temprana en 24 h**, **notificación en
  72 h** e **informe final a los 14 días** de tener la corrección o mitigación. Para un
  incidente grave que afecte a la seguridad del producto: 24 h, 72 h y un mes.
- Por la **plataforma única de notificación de ENISA**, dirigida al CSIRT coordinador del
  Estado de establecimiento (España: **sin confirmar** cuál; previsiblemente INCIBE-CERT).
- **Notifica froca**; falta nombrar suplente. Además, informar a los usuarios afectados
  (clientes) con las medidas de mitigación.
- Disparador: un CVE que afecta al equipo aparece en el KEV de CISA (o hay constancia por
  otra vía de que se explota). `cve-report.py` sale con 2 en ese caso.

## Herramientas

- **`meta-noxium/scripts/cve-report.py`** (rama `cve-report`, `07d01d6`, PR por abrir):
  https://github.com/froca2/meta-noxium-rz/pull/new/cve-report. Probado en luna con la
  imagen `9bca309` (`routex-image-routex-w5.rootfs-20261028164415.json`).
- **`fotas` en el repo de apps** (rama `fotas`, `fdb5f55` tal cual + `cd85890` arreglado):
  https://github.com/froca2/routex-rz-apps/pull/new/fotas. `base` generaba el `.nox` con lo
  del i.MX287 (`mcu 1`, `hskp 3 1`, `new-version 6 3 1 3`, `apps-1.0.tar.gz`); ahora genera
  la cabecera como `beta`, con `MCU_ID`, `BUILD_HWID/SWID` y `BUILD_VERSION` de `xom.mk`, y
  toma `apps-$(SDK_SUBNAME).tar.gz`. `make base`/`beta` usa `fotas/` del repo. Sin
  `max-version` en `base`, para poder instalar una release sobre una beta de la misma versión
  (`0.1.0` < `0.1.0.55`). Probado en la VM con `cry say`. `beta.counter` fuera de git (copiado
  a 54). Tras fusionar, sobra `/home/noxium/sbox/fotas` (su contador sigue en 54).
- El `cry` del host (`/usr/bin/cry`, de `host-apps`, que no está en git) dice "Unknown mcu"
  para `mcu 6`: solo es el texto, el valor va bien.

## Situación con la imagen `9bca309` (informe del 2026-10-29)

- Fuera del kernel: **0 sin parchear** (también u-boot y TF-A), 72 *Ignored* con motivo.
- Kernel filtrado: **1917 sin parchear**, 56 con CVSS ≥ 9 y 411 con ≥ 7.
- **4 CVE del kernel en el KEV, en código compilado** (catálogo 2026.10.28):

  | CVE | CVSS | Fichero | Arreglado en | En el KEV desde |
  |---|---|---|---|---|
  | CVE-2025-39682 | 9.8 | `net/tls/tls_sw.c` | 6.12.44 | 2026-09-18 |
  | CVE-2026-46300 | 7.8 | `net/core/skbuff.c` | 6.12.91 | 2026-10-28 |
  | CVE-2026-53266 | 8.8 | `net/bridge/netfilter/ebt_snat.c` | 6.12.94 | 2026-09-18 |
  | CVE-2026-53362 | 7.8 | `net/ipv6/ip6_output.c` | 6.12.95 | 2026-08-27 |

  Otros dos del KEV (CVE-2025-39964, CVE-2026-31431) quedan *Ignored* por no compilados.
  Los cuatro se arreglan con el CIP `v6.12.112-cip33`: **la fase B (hilo 3) es requisito
  para la primera release** y, si hay algún W5 en manos de un cliente, ya entra en el art. 14.
