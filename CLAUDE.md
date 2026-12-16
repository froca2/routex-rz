# Routex RZ/G2UL — guía para Claude Code

Router industrial con radio móvil sobre Renesas RZ/G2UL (Cortex-A55). Dos mitades con reglas
distintas: la **imagen Yocto scarthgap** (en luna) y las **aplicaciones propias** (en la VM
del SDK, en el PC de la oficina). Esta carpeta no tiene código: es el contexto del proyecto,
compartido por git entre los PC del usuario y con Nacho: `origin` = GitHub privado
`git@github.com:froca2/routex-rz.git` desde el 2026-12-14; el antiguo de luna queda como
remoto `luna` (ver `notas/memoria/project_notas_github.md`).

## Quién trabaja (leer primero)

Dos personas, cada una con su Claude y **sus propios accesos**:
- **froca**: responsable del proyecto; decide las fusiones de PR y los cambios de Yocto.
  Trabaja en FOX-PC-05 (oficina) o en el PC de casa.
- **Nacho**: en su VM `Nacho` (10.133.2.23). Ahora integra el módem Telit FN920C04
  (`notas/memoria/project_fn920c04.md`). Sus accesos en `notas/memoria/reference_nacho.md`.

Saber con quién se trabaja (`hostname`, `whoami`, la ruta del clon) y usar **solo los accesos
de esa persona** (sección "Acceso a las máquinas"). No usar claves, cuentas ni máquinas de la
otra aunque aparezcan en las notas.

## Al empezar un hilo

1. `git pull --rebase` en esta carpeta (froca trabaja desde dos PC y Nacho desde su VM: las
   notas cambian entre sesiones).
2. Leer `notas/memoria/INDICE.md` y abrir solo las notas que toquen al tema del hilo.
   Detalle amplio en `notas/proyecto.md`, `notas/trabajo-hecho.md` y `notas/pendiente.md`.

## Al cerrar un tema

Proponer al usuario qué guardar y, con su visto bueno, actualizar `notas/` (una nota por
tema en `notas/memoria/` con su línea en `INDICE.md`; estado en `pendiente.md`), y después
commit + push. **El contexto duradero va en `notas/`, no en la memoria privada de Claude**,
que es local a cada PC. La memoria privada solo para cosas de ese PC concreto.

Con dos personas escribiendo: cada uno actualiza sobre todo **su nota de tema**; en
`INDICE.md` y `pendiente.md`, cambios pequeños (son los que chocan). Antes del push,
`git pull --rebase`; si hay conflicto, resolverlo conservando lo de los dos, nunca pisar.

## Cómo trabajar

- **Apps y `meta-noxium`: rama y PR** (en `meta-noxium` desde el 2026-10-29). Editar en una
  rama del tema en el clon (`git switch -c <tema>`), compilar (o `bitbake`), commit, push de
  la rama y pasar el enlace de la PR. **Nunca commit ni push a `main`**: la fusión la decide
  froca (también la de las PR de Nacho).
- **Resto del árbol Yocto: proponer, no editar** (`build/conf/local.conf`, ramas y ficheros de
  poky, meta-openembedded, meta-arm y meta-renesas): enseñar el diff y que lo aplique froca.
  Solo aplicar directamente cuando haya aprobado **ese** cambio concreto.
- Investigar en solo lectura (grep, find, dmesg, qmicli…) siempre está bien. Las notas de
  esta carpeta sí se editan libremente.
- Contestar en castellano.
- Citar el requisito del cliente (R.xx) que cubre cada trabajo; lista en
  `notas/memoria/project_functional_requirements.md`.

## Acceso a las máquinas

### Nacho

Ver `notas/memoria/reference_nacho.md`: VM `Nacho` con su clon de las apps y su SDK, su
cuenta de GitHub y su W5. **Sin acceso a luna ni a la VM `sbox-rz`** por ahora: lo que
necesite de allí (bitbake, imágenes, ficheros), pedirlo a froca.

### froca

- **Desde casa, lo normal es escritorio remoto a FOX-PC-05**: misma sesión de Claude y mismo
  acceso a luna y a la VM que en la oficina. La alternativa es trabajar en el PC de casa por
  VPN (ver luna).
- **luna**: `ssh froca@luna.local` (por VPN si es desde el PC de casa). Autorizada la clave
  de FOX-PC-05; la del PC de casa hay que añadirla. En luna también trabaja una sesión de Claude como
  usuario `noxium`; su espejo de apps está en `/home/noxium/sbox-apps`.
- **VM del SDK**: VM de VirtualBox `sbox-rz` (hostname `sbox`) en **FOX-PC-05** (oficina),
  port-forward `22222 → 22`. Desde FOX-PC-05: `ssh sbox-rz` (alias en `~/.ssh/config` con
  `HostKeyAlias sbox-rz`, porque otras VM de ese PC también usan `localhost:22222` y chocan
  en `known_hosts`; solo una de ellas puede estar encendida a la vez). Si la VM no está
  encendida: `VBoxManage startvm sbox-rz --type headless`. Desde luna:
  `ssh -p 22222 noxium@<IP VPN de FOX-PC-05>`, que **cambia entre sesiones**: ante
  "No route to host", preguntarla y volver a aceptar la clave de host.
- Previsto: llevar SDK y apps a luna (ya existe algo así para el Routex antiguo i.MX287).
  Cuando se haga, actualizar esta sección.

## Yocto (en luna)

Raíz `/nox/yocto-routex-rz6`. `poky`, `meta-openembedded` y `meta-arm` en la rama
**`scarthgap-2026-10`** (vuelta atrás: `scarthgap-2026-09` y, antes, `tmp`); `meta-renesas` sigue
en `tmp` a propósito (el kernel CIP 6.12.112-cip33 sale del `.bbappend` de meta-noxium,
fusionado en `main` con la PR #2; ver `notas/memoria/project_cra_kernel.md`); capa propia `meta-noxium` (git, `origin` = GitHub privado
`git@github.com:froca2/meta-noxium-rz.git` desde el 2026-10-29; el antiguo de luna queda como
remoto `luna`, ver `notas/memoria/project_meta_noxium_github.md`) con `meta-routex` y
`meta-upgrades-scarthgap`.

```sh
cd /nox/yocto-routex-rz6 && . poky/oe-init-build-env build
bitbake routex-image      # salida en build/tmp/deploy/images/routex-w5/
bitbake -p                # solo parsear
```

Para crear un `build/` nuevo, usar la plantilla de la capa (la ruta tiene que ser absoluta):
`TEMPLATECONF=$PWD/meta-noxium/meta-routex/conf/templates/routex . poky/oe-init-build-env build`.
En luna todo (bitbake y git) se ejecuta como `noxium`, como hace `sdk 7`; los commits con la
identidad `froca` (procedimiento en `notas/pendiente.md` §3).

`MACHINE = routex-w5`, `DISTRO = routex`. Qué entra en la imagen:
`meta-noxium/meta-routex/recipes-core/packagegroups/packagegroup-nox-*.bb`. El `.manifest` de
`deploy/images/routex-w5/` dice la versión de cada paquete. **Sin `debug-tweaks`** (CRA,
2026-10-20): `routex-image` es la de producción y no se construye con él; para desarrollo,
`routex-image-dev` (herramientas de depuración y root con `ROUTEX_DEV_ROOT_HASH` de
`local.conf`). Ver `notas/memoria/project_cra_credenciales.md`.

## Aplicaciones propias

SDK + `apps/Makefile` (`build`, `pack`, `install`, `backup`). En la rama `routex-apps` de
meta-noxium (sin fusionar en `main`) también las compila bitbake, receta `routex-apps`, para meterlas en
la imagen (`notas/memoria/project_cra_actualizacion.md` §10); el SDK de la VM queda para
pruebas rápidas.
- **Fuente de verdad: GitHub**, repo privado `git@github.com:froca2/routex-rz-apps.git`
  (`main`). Clones: en la VM `/home/noxium/sbox/apps` (donde se compila) y en luna
  `/home/noxium/sbox-apps` (como `noxium`). **`git pull` y releer antes de citar o
  parchear.** **`/nox/sbox/apps` en luna está viejo: no usar.** Detalle en
  `notas/memoria/project_apps_github.md`.
- Compilar en la VM: `export PHOME=/home/noxium/sbox SDK_SUBNAME=rzg2ul`,
  `. /opt/routex/1.0/environment-setup-cortexa55-poky-linux`, `make` en la app.
  Sin `PHOME`/`SDK_SUBNAME` falla. `-Werror` activo. (Al entrar por terminal, el menú de
  `~/quenv` hace esto con la opción 2; por `ssh` no interactivo no sale.)
- No hay `gh`: la PR se abre con el enlace que imprime `git push` o desde la web.

## Convenciones de código (resumen; detalle en `notas/memoria/feedback_*`)

Tabuladores; comentarios en castellano sin acentos, y en inglés lo que llega al usuario (logs,
ayuda, mensajes de consola y web). `STRNCPY`/`STRNCAT` en vez de
`fun_strncpy` con `sizeof` a mano, sin cast en el primer argumento. `pshmem` es `volatile`:
`(void *)` antes de pasar direcciones a libc. `proc_noshell*` son síncronos. Secretos en la
webif: `cry` con comillas y `_old` desde lo guardado. Puede haber ficheros **CRLF**: un `sed`
con `$` falla en silencio.

## Estado en una línea (2026-10-19)

Apps en GitHub (`froca2/routex-rz-apps`) con flujo de ramas y PR.

**Ahora: seguridad para el CRA (clase I)**, los R.xx funcionales en pausa. Análisis general
en `memoria/project_cra.md`, del que salen los hilos de trabajo. Hilo 1 (credenciales y
depuración) cerrado y fusionado (PR #27): cuentas en UCI, `repair`, `provision` y
`pam_noxrepair`. Hilo 2 (SBOM y CVE) con el procedimiento por release decidido
(`memoria/project_cra_cve_procedimiento.md`); el kernel (fase B) bloquea la primera release.

FRR 9.1.3 sustituye a Quagga (estáticas en `staticd`, texto nativo en base64, `frr.conf`
generado: `vtysh write memory` no sirve); falta la parte modelada de OSPF/BGP y VRF (R.60).
IPsec (`memoria/project_ipsec.md`): swanctl, interfaces XFRM `ipsecN` y rutas de GRE e IPsec
en staticd, fusionado (PR #7 y #8); entre dos Routex probados PSK, RSA y DPD
(2026-10-29) y CA (2026-12-01, solo desde la web; robustez y negativas en curso); página web fusionada (PR #9). `vpnvisor` descartado; el monitor de
caminos (R.74) es `pathvisor` (`memoria/project_pathvisor.md`): fase 1 + webif
fusionada (PR #10) y **probada en placa** (cambio de camino e IPsec); rutas de túneles
IPsec/GRE con `monitor` y `distance` (PR #11) y fase 2, RTT y pérdida con estado DEGRADED
(PR #12) y BFD vía bfdd (PR #13), también probadas: R.74 completo. NTPv4 autenticado hecho. Nombres WAN por shmem. IPv6 y DHCP
(`memoria/project_ipv6.md`): LAN, dnsmasq en lugar de kea, relay y cliente DHCP/PD e IPv6
estática en la SFP, todo fusionado; la LAN probada en placa, la WAN SFP se probará con los
routers de la oficina. Cortafuegos IPv6 cerrado con IPv6
desactivado (PR #6), probado en placa. SAVA-RC2100 **aparcado**. SIM TGEL con FG132-GL a la espera de
Fibocom. Avahi y rpcbind fuera de la imagen (sin probar en equipo). QoS (R.63/R.64,
`memoria/project_qos.md`): 4 clases por DSCP con HTB + ETS en la salida WAN, fusionada (PR #15)
y probada en placa, con consola y página web (PR #16); faltan GRE/IPsec con extremos. Versiones con
SemVer por release (`memoria/project_versioning.md`). Ayuda de la webif en Markdown bajo
demanda (`memoria/project_webif_help.md`): QoS (PR #18) y 8 páginas más (PR #19),
fusionado y probado en placa. Módems encendidos entre reinicios de wanvisor
(`memoria/project_modem_power.md`): power/powerkey como gpio-leds del DT, rama
fusionado (PR #20) y probado en placa; DT en meta-noxium `8054985`. L2TPv3 (R.50,
`memoria/project_l2tpv3.md`): seudocables Ethernet estáticos puenteados a `lanN`, `br0` o
una VLAN, con consola y web, fusionado (PR #21) y probado en placa entre dos W5; VLAN
con la dirección en CIDR en consola, web y configuración (PR #22), y el paquete network
(LAN, switch, dummy y secundarias) igual (PR #23); criterio en
`memoria/feedback_cidr.md`). Ver
`notas/pendiente.md`.
