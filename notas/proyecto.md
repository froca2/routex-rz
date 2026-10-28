# Proyecto Routex RZ/G2UL — visión general

Router industrial con radio móvil basado en Renesas RZ/G2UL. Dos mitades bien separadas:
la **imagen Yocto** (vive en luna, bajo git) y las **aplicaciones propias** (viven en la VM
del SDK, sin git todavía).

## 1. Hardware y máquinas

- SoC Renesas RZ/G2UL (Cortex-A55), módulo SMARC. Tune `cortexa55`.
- Dos máquinas en `meta-noxium/meta-routex/conf/machine/`:
  - `routex-w5.conf` — **la del producto**, `MACHINE ??= 'routex-w5'` en `local.conf`.
  - `routex-evk.conf` — placa de evaluación.
- De `routex-w5.conf`: consola `115200;ttySC0`, device tree `noxium/routex-w5.dtb`,
  `KERNEL_IMAGETYPE = "Image.gz"`, TF-A 2.10 (`TFA_PLATFORM = g2ul`,
  `TFA_BOARD = g2ul_smarc SOC_TYPE=1 SPI_FLASH=AT25QL128A`), u-boot 2024.07
  (`smarc-rzg2ul_defconfig`), `FLASH_WRITER_BOARD = RZG2UL_SMARC`.
  Se quitan features de máquina: `screen keyboard touchscreen alsa bluetooth`.
- Distro propia: `meta-noxium/meta-routex/conf/distro/routex.conf` (`DISTRO ?= "routex"`).
- Radio: módems USB en `/dev/ttyUSBx` + `/dev/cdc-wdmN`. Modelos soportados hoy
  (ver `wanvisor/source/mdm_models.c`):
  - Quectel EC25 / EC21 / EC200A (VID `2c7c`) — PPP.
  - Fibocom FG132-GL (VID `2cb7`, PID `0108` y `0112`) — **QMI**.
  - UTA Wireless SAVA-RC2100 (VID `3910`, PID `9074`) — PPP, **integración a medias**.
  - Quectel RG255C-GL M.2 (VID `2c7c`, PID `0316`) — **QMI**, funcionando
    (`memoria/project_rg255c.md`).
- Doble SIM (conmutación por GPIO y por `AT+GTDUALSIM` en Fibocom), switch DSA en la LAN,
  SFP, GPIOs por el uAPI v2 de Linux.

## 2. Capas Yocto (en luna)

Raíz: **`/nox/yocto-routex-rz6`**

```
/nox/yocto-routex-rz6
├── poky/                 rama scarthgap-2026-10   (b6ae714a1d)
├── meta-openembedded/    rama scarthgap-2026-10   (2db6aece32)
├── meta-arm/             rama scarthgap-2026-10   (0a4b911d)
├── meta-renesas/         rama tmp                 (c35fce83)  <- sin actualizar aún
├── meta-noxium/          rama main                (1626456)   <- capa propia, git en luna
├── build/                conf + tmp + downloads + sstate
├── enter-sdk.sh          abre bash con PHOME=/nox/yocto-routex-rz6 y ./bashrc
└── README-6.md
```

`build/conf/bblayers.conf` monta, por orden: `poky/meta`, `poky/meta-poky`,
`poky/meta-yocto-bsp`, `meta-openembedded/{meta-oe,meta-python,meta-multimedia,meta-networking}`,
`meta-arm/{meta-arm-toolchain,meta-arm}`, `meta-renesas/{meta-rz-bsp,meta-rz-distro}`,
`meta-noxium/{meta-upgrades-scarthgap,meta-routex}` y `build/workspace` (devtool).

**Importante sobre las ramas**: `scarthgap-2026-10` es una rama local que sigue a
`origin/scarthgap` (creada el 2026-10-28 desde su punta, `yocto-5.0.21-78`; ver
`memoria/project_yocto_layer_cherry_pick.md`). Vueltas atrás, intactas en poky,
meta-openembedded y meta-arm: **`scarthgap-2026-09`** (la del 2026-09-22/23, ver
`trabajo-hecho.md`) y, antes, **`tmp`**: `git switch <rama>` en las tres. `meta-renesas`
sigue en `tmp` a propósito (el kernel no se ha subido todavía).

### meta-noxium

Dos capas:

- **`meta-noxium/meta-routex`** — la capa del producto:
  - `recipes-core/images/routex-image.bb` — **la imagen**; `inherit core-image`, mete
    `packagegroup-nox-{base,bringup,core,apps,web}`, añade `ssh-server-dropbear`, deja solo
    el idioma `en_US.UTF-8`. (Hasta el 2026-10-28 fijaba `PREFERRED_VERSION_pseudo ?= "1.9.3"`.)
    También existe `routex-image-minimal.bb`.
  - `recipes-core/packagegroups/packagegroup-nox-*.bb` — qué paquetes de terceros entran.
    `frr` está en `packagegroup-nox-core.bb`; `libqmi`, `net-snmp`, `strongswan`, `kea`,
    `ppp`, `uci`, `cligen`, `clixon`, `inadyn`, `keepalived`… en `packagegroup-nox-apps.bb`.
  - bbappends: `busybox_%.bbappend` (configs en `recipes-core/busybox/configs/*.cfg`),
    `dropbear_%.bbappend`, `lighttpd_%.bbappend`, `init-ifupdown_%.bbappend`,
    `recipes-protocol/net-snmp/net-snmp_%.bbappend`,
    `recipes-kernel/linux/linux-renesas_6.12.bbappend`.
- **`meta-noxium/meta-upgrades-scarthgap`** — recetas más nuevas que las de scarthgap, para
  no tocar las capas de terceros: `inadyn_2.12.0.bb`, `cligen_7.8.0.bb`, `clixon_7.8.0.bb`,
  `haserl_0.9.36.bb`, `uci_1.0+gitX.bb`, `pam-radius_2.0.0+gitX.bb`,
  `pam-tacplus_1.6.1+gitX.bb` (+ sus parches en los subdirectorios `files/`). El
  `pseudo_git.bb` 1.9.3+git propio se quitó el 2026-10-28: tapaba al de poky (1.9.11).

### local.conf (`/nox/yocto-routex-rz6/build/conf/local.conf`)

Lo que no es plantilla estándar:

```
MACHINE ??= 'routex-w5'
DISTRO ?= "routex"
EXTRA_IMAGE_FEATURES ?= "debug-tweaks"
INHERIT += "rm_work"
RM_WORK_EXCLUDE += "busybox frr net-snmp linux-renesas"
```

`debug-tweaks` se mantiene **a propósito** (root sin contraseña en la primera arranque, que se
normaliza al configurar el equipo). `rm_work` se añadió para no llenar el disco; las cuatro
recetas excluidas son las que estamos tocando y conviene poder inspeccionar su `work/`.
La plantilla vive en `meta-noxium/meta-routex/conf/templates/local.conf.sample`.

## 3. Cómo se compila la imagen

En luna:

```sh
cd /nox/yocto-routex-rz6
. poky/oe-init-build-env build        # build/ ya existe con su conf
bitbake routex-image
```

Resultado en **`/nox/yocto-routex-rz6/build/tmp/deploy/images/routex-w5/`**
(`routex-image-routex-w5.rootfs.*`, `Image.gz`, dtb, y el `.manifest` con la lista de
paquetes y versiones — útil para saber qué versión de un paquete hay en la imagen, p.ej.
`grep -i '^libqmi' *.manifest`).

Comprobación rápida sin construir nada: `bitbake -p` (parsea todas las recetas).

## 4. Aplicaciones propias

**No se construyen con bitbake.** Se compilan con el SDK y se empaquetan aparte; la imagen
Yocto solo lleva paquetes de terceros.

### Dónde viven

- **Fuente de verdad: GitHub**, repo privado `git@github.com:froca2/routex-rz-apps.git`
  (rama `main`), desde el 2026-10-03. Detalle en `memoria/project_apps_github.md`.
- **Clon de trabajo en la VM del SDK**: `/home/noxium/sbox/apps`. Ahí se compila.
- **Clon en luna**: `/home/noxium/sbox-apps` (usuario `noxium`). `git pull` antes de citar o
  parchear. Sustituye al antiguo espejo por rsync (ya borrado).
- `/nox/sbox/apps` en luna es una copia **vieja**: no usarla.
- El mismo árbol sirve para RZ/G2UL (w5) e i.MX287: el menú de `~/quenv` al entrar en la VM
  solo elige el SDK (`SDK_SUBNAME`).

### Qué aplicaciones hay

`zlib` (biblioteca común: gpinn, nnet, file_n, proc_n, cry…), `wanvisor` (radio, SIM, APN,
PPP/QMI, interfaces WAN), `netmng` (red, firewall, rutado), `zinit` (arranque de servicios),
`console` + `console_at` (CLI de operación), `webif` (CGI haserl + `revalidate`),
`zcrond` (tareas periódicas, NTP), `zserial`, `zio`, `zled`, `zmibs` (SNMP), `config`,
`parameters`, `box`, `cry`, `files`, `misc`, `modem`, `gpio`, `upgradefw`, `vpnvisor`,
`libnss-ato`, `ztest`.

### Cómo se compilan

En la VM (por `ssh -p 22222`):

```sh
export PHOME=/home/noxium/sbox SDK_SUBNAME=rzg2ul
. /opt/routex/1.0/environment-setup-cortexa55-poky-linux
cd $PHOME/apps/wanvisor && make          # una app
cd $PHOME/apps && make                   # todas: build + pack
```

`PHOME` y `SDK_SUBNAME` son obligatorios (los pone `~/quenv` de forma interactiva; sin ellos
el Makefile busca `/apps/zlib/output/zlib-.a` y falla). Flags: `-Wall -Wextra -Werror
-Wundef -Wshadow`. En la VM también está el SDK de la plataforma antigua i.MX287
(`/opt/poky/4.0.19/environment-setup-armv5e-poky-linux-gnueabi`, `SDK_SUBNAME=imx287`).

Objetivos de `apps/Makefile`: `build` (compila e instala en `build/`), `pack`
(`output/apps-rzg2ul.tar.gz`), `install DESTDIR=…`, `clean`, `code-check` (cppcheck),
`backup` (tar con fecha en `/home/noxium/sbox`, sin `output` ni `*.o`), `firmware` (`./fw.sh`),
`base`/`beta` (delegan en `../fotas`).
