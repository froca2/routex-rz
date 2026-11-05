---
name: project-cra-kev-imx287
description: CVE del KEV de CISA en el Routex i.MX287 en campo (release 6.2.1), medido el 2026-10-29 con cve_check sobre el árbol kirkstone de luna (/nox/yocto-routex) y los datos de la CNA del kernel; 3 CVE del kernel 5.15 del KEV sin parchear y compilados (6 si la 6.2.1 se hizo con poky 4.0.19); userland limpio; afecta al art. 14 del CRA
metadata:
  type: project
---

**Estado (2026-10-29): medido. El i.MX287 en campo lleva CVE del KEV sin parchear, todos del
kernel y en código compilado.** Falta confirmar con qué árbol se construyó la 6.2.1 y
decidir la notificación del art. 14. Sale del procedimiento de [[project-cra-cve-procedimiento]]
(revisión con el KEV, R.182/R.188) aplicado al producto antiguo; ver también [[project-cra]] y
[[project-versioning]].

## Qué se midió

- **Árbol**: luna `/nox/yocto-routex` (no hay otro del i.MX287 en `/nox`): `MACHINE =
  routex2s`, `DISTRO = poky`, capas poky + meta-openembedded (kirkstone) + meta-noxium (gogs de
  luna, `noxium/meta-noxium.git`). Solo lectura: `cve_check` con `bitbake -R
  /tmp/claude-cve-imx.conf routex-image --runall=cve_check -k` (solo `INHERIT += "cve-check"`,
  sin tocar `local.conf`). La base NVD se copió del árbol del W5 (mismo formato `nvdcve_2-2.db`)
  para no bajarla otra vez (sin clave tarda más de una hora).
- **No se sabe con qué árbol se hizo la 6.2.1.** No hay etiqueta `6.2.1` en luna: meta-noxium
  está en `main` = `v6.1.003` (`8de2c0f`, 2025-09-25) con 3 ficheros sin commit (cligen/clixon,
  pam-passwdqc, parche de syslog de busybox); `sbox.git` (apps antiguas) llega a `v6.1.006`.
  poky y meta-oe estuvieron en **4.0.19** (`e139e9d0ce`, SDK del 19-11-2024) hasta el `git pull`
  del **13-07-2026**, que los subió a **4.0.35** (`393064579d`); después hay builds de
  `routex-image` (historial de julio). Por eso se midieron los dos:
  - **A, árbol actual (4.0.35)**: kernel `linux-yocto` **5.15.201** (en devtool,
    `build/workspace/sources/linux-yocto`, en el SRCREV de poky + DTS propios).
  - **B, poky 4.0.19** (copia con `git archive` en `/tmp/claude-imx/t4019` de luna, temporal):
    kernel **5.15.157** (el de `packages.txt` y del listado de la imagen de agosto de 2024).
- **KEV** del 2026-10-28 (1762 entradas, 32 del kernel). El kernel se contrastó además con los
  datos de la CNA del kernel (`/nox/yocto-routex-rz6/vulns`): coinciden con `cve_check`.
- `.config` real del kernel: `workspace/sources/linux-yocto/.config`. El listado del rootfs de
  2024 es `build/routex1.txt`.

## Resultado

**Fuera del kernel, nada del KEV sin parchear** en ninguno de los dos casos. En B sale sudo
CVE-2025-32463 (9.3), pero **sudo no va en la imagen** (está en el grafo de dependencias, no en
`IMAGE_INSTALL` ni en el listado del rootfs). glibc CVE-2023-4911 sale *Ignored* (arreglado en
la rama 2.35 de kirkstone).

Kernel, todos con vector **local** (escalada de privilegios desde un proceso del equipo):

| CVE | CVSS | Fichero / config | Arreglado en 5.15 | En el KEV desde | A (5.15.201) | B (5.15.157) |
|---|---|---|---|---|---|---|
| CVE-2026-31431 | 7.8 | `crypto/af_alg.c`, `algif_aead`, `algif_skcipher` (`=m`) | 5.15.204 | 2026-05-01 | **sí** | **sí** |
| CVE-2026-46300 | 7.8 | `net/core/skbuff.c` (siempre) | 5.15.208 | 2026-10-28 | **sí** | **sí** |
| CVE-2026-53266 | 8.8 | `net/bridge/netfilter/ebt_snat.c` (`=m`) | 5.15.210 | 2026-09-18 | **sí** | **sí** |
| CVE-2024-36971 | 7.8 | `net/core/dst`, `ipv4/ipv6 route.c` (siempre) | 5.15.161 | 2024-08-07 | no | **sí** |
| CVE-2025-38352 | 7.8 | `kernel/time/posix-cpu-timers.c` (siempre) | 5.15.186 | 2025-09-04 | no | **sí** |
| CVE-2025-39964 | 7.8 | `crypto/af_alg.c` (`=m`) | 5.15.194 | 2026-09-18 | no | **sí** |

- **Todos en código compilado**: los módulos `af_alg`, `algif_*` y `ebt_snat` van en el rootfs
  (`kernel-modules` en `MACHINE_ESSENTIAL_EXTRA_RDEPENDS`) y se cargan solos. El producto no
  usa ebtables (no hay binario), pero con `CONFIG_USER_NS=y` un proceso sin privilegios puede
  crear reglas en su propio espacio de nombres; AF_ALG lo abre cualquier proceso.
- No afectan a 5.15: CVE-2025-39682 (kTLS, desde 6.0) y CVE-2026-53362 (desde 6.0), que sí
  están en el W5. No compilados: CVE-2024-50302 (HID), CVE-2024-53104 (UVC), CVE-2024-53150 y
  CVE-2024-53197 (sonido USB). El resto del KEV del kernel (los antiguos, CVE-2024-1086…)
  sale *Patched* o *Ignored* en los dos casos.
- Riesgo real: hace falta ejecutar código en el equipo (una app comprometida, una shell). No
  hay vector remoto directo; aun así, son vulnerabilidades explotadas activamente.

## Qué hacer

1. **Saber qué kernel tienen los equipos en campo**: `uname -r` en uno con 6.2.1
   (`5.15.157-yocto-standard` → caso B; `5.15.201` → A), o el `.nox`/imagen de la release si
   está en su repositorio propio. Hasta entonces, suponer **B**.
2. **Art. 14 del CRA (decide y notifica froca)**: un CVE que afecta al producto en el KEV es
   el disparador del procedimiento ([[project-cra-cve-procedimiento]] §5). CVE-2026-46300 entró
   el 2026-10-28; los demás llevan semanas o meses. Alerta temprana en 24 h desde que se tiene
   conocimiento, notificación en 72 h e informe final a los 14 días de la corrección. Falta
   confirmar el CSIRT español y el suplente.
3. **Corrección**: kernel 5.15 a **≥ 5.15.210** (kirkstone ya no sube `linux-yocto`: hay
   que llevar el devtool a la estable `v5.15.210` o posterior, o portar los parches) y una
   release PATCH del i.MX287 con su imagen. La 5.15 LTS termina en diciembre de 2026.
4. **Mitigación mientras tanto** (por `.nox`, sin reimagen): no cargar `af_alg`, `algif_aead`,
   `algif_skcipher`, `algif_hash`, `algif_rng` ni `ebt_snat`/`ebtables` (`install <mód>
   /bin/false` en `/etc/modprobe.d/`), si nada del equipo usa AF_ALG (strongSwan y OpenSSL
   no lo usan por defecto: comprobar). Con eso quedan CVE-2026-46300 y, en B, CVE-2024-36971
   y CVE-2025-38352, que solo se arreglan con el kernel. `kernel.unprivileged_userns_clone`
   no existe en el kernel de Yocto; `user.max_user_namespaces=0` reduce la superficie.

Datos en luna (temporales, en `/tmp`): `/nox/yocto-routex/build/tmp/log/cve/cve-summary.json`
(A), `/tmp/claude-imx/t4019/build/tmp/log/cve/cve-summary.json` (B), `/tmp/claude-imx/kev.json`.
El `build/tmp` que creó la medición en `/nox/yocto-routex` se puede borrar.
