---
name: project-cra-kernel
description: CRA hilo 3, fase B del kernel (R.182, R.188; Anexo I a, j, k) — CIP puro v6.12.112-cip33 de kernel.org en vez del rz_linux-cip de Renesas, recortado y endurecido; meta-noxium rama kernel-cip33 (e35f168) probada en placa el 2026-10-30..11-04 y fusionada (PR #2, cf0be55); GPIO sin debugfs con libgpiod-tools en la imagen dev (PR #3); CVE del kernel de 1917 a 329; lección del control de flujo en la LAN
metadata:
  type: project
---

**Estado (2026-11-09): rama `kernel-cip33` de meta-noxium (`e35f168`) probada en placa
(2026-11-04) y fusionada en `main` (PR #2, `cf0be55`).** Hilo 3 de
[[project-cra]]; sale del paso 2 de [[project-cra-sbom]] (el kernel era el 97 % de los CVE).
Cubre **R.188** (nada con vulnerabilidades conocidas) y es parte de lo que se entrega por
**R.182**; Anexo I letras a (CVE), j (superficie) y k (mitigaciones).

## Decisión: CIP puro, no la rama de Renesas

- Antes: `linux-renesas` 6.12.43-cip7 (`rz_linux-cip`, `rz-6.12-cip7`). Renesas solo llega a
  `rz-6.12-cip15` (6.12.63), rehízo su rama (cip15 no desciende de cip7) y soltó cosas del BSP
  (bloque del watchdog con `CPG_WDTRST_SEL`/`bootstatus`, `dmas` de SCIF…). Además
  `rz-6.12-cip15` no enlaza sin STMMAC (XDP de DSA llama a `stmmac_get_rx_page_pool`).
- CIP de kernel.org (`linux-6.12.y-cip`, `v6.12.112-cip33`, `3be432a1964261021750e13704e407022ff319c8`)
  ya trae el soporte del G2UL (472 commits de ingenieros de Renesas encima de 6.12.112).
  Mismo `.dtb` y mismos módulos que con la rama de Renesas. De la rama de Renesas solo se
  traen los dos arreglos de SDHI (parches 0010 y 0011). Si aparece una regresión sin parche
  posible, la alternativa es cip15 + merge de cip33 + 5 reverts (fork propio).
- **`meta-renesas` no se mueve** (sigue en `tmp`): todo va en
  `meta-routex/recipes-kernel/linux/linux-renesas_6.12.bbappend` (`LINUX_VERSION`,
  `KERNEL_URL`, `KERNEL_BRANCH`, `KERNEL_REV`). Vuelta atrás = `main` de meta-noxium. Poner
  `meta-renesas` al día es una fase B2 aparte y sin prisa (ver abajo).
- Para subir de CIP: cambiar `LINUX_VERSION` y `KERNEL_REV` (`git rev-parse <etiqueta>^{commit}`).
  El clon de `DL_DIR` (`build/downloads/git2/git.kernel.org.pub.scm.linux.kernel.git.cip.linux-cip.git`)
  se sembró a mano con la etiqueta porque kernel.org bajaba a ~24 MB/min: la próxima subida
  necesita fetch completo o volver a sembrar.

## Qué lleva la rama `kernel-cip33`

- Parches regenerados contra cip33: 0001 (subdir noxium), 0002 (LAN9646), 0003 (SAVA), 0005
  (SGMII KSZ9477, `sgmii_port` recolocado), 0006, 0007 (Fibocom), 0008, 0009 (RG255C: solo
  `qmi_wwan`, `option` ya viene en CIP); fuera 0004 (cpg sin MIPI DSI, sobra); nuevos 0010 y
  0011 (SDHI, `59c8f70a082e` y `41a56b436357`).
- `routex-reduce.cfg` (a, j): fuera otras plataformas, KVM/Xen/EFI/SCMI, btrfs, NFS y
  `ROOT_NFS`, UBI/UBIFS/JFFS2/squashfs, Wi-Fi, SCTP, TIPC, LLC2, SLIP, PF_KEY, ayudantes de
  conntrack heredados (también SIP; se quedan FTP y TFTP), USB gadget, almacenamiento USB y
  SCSI, fbdev, `tcrypt`. `Image` de 24,9 a 18,2 MB.
- `routex-hardening.cfg` (j, k): FORTIFY, HARDENED_USERCOPY, INIT_ON_ALLOC, SLAB/kmalloc
  aleatorios, LIST_HARDENED, pila aleatoria, ZERO_CALL_USED_REGS, SHADOW_CALL_STACK; lockdown
  en integridad, Yama, DMESG_RESTRICT; **módulos firmados obligatorios** (SHA-512, clave
  generada en cada build: gestión de claves con el hilo 5); BPF_JIT_ALWAYS_ON. Fuera
  DEBUG_FS, KEXEC, CRASH_DUMP, HIBERNATION, MAGIC_SYSRQ, IKCONFIG, KALLSYMS_ALL, DEVMEM,
  DEVPORT, PROC_KCORE, COMPAT, IO_URING, LDISC_AUTOLOAD, FW_LOADER_USER_HELPER, USERFAULTFD.
  `securityfs` no se compila (no hace falta para lockdown).
- Fuera `devmem2` de `packagegroup-nox-debug.bb` (sin DEVMEM no sirve).
- Decisiones del usuario (2026-10-30): mismo kernel para `routex-image` y `-dev`;
  **`PANIC_ON_OOPS` apagado por ahora** (`PANIC_TIMEOUT=0`): activarlo (`=y`, `10`) cuando se
  haya visto la estabilidad.

## CVE del kernel (vulns.git + `improve_kernel_cve_report.py`)

| Kernel | Sin parchear | CVSS ≥ 7 | CVSS ≥ 9 |
|---|---|---|---|
| 6.12.43-cip7 | 1906 | 413 | 57 |
| cip33, misma configuración | 423 | 46 | 6 |
| **cip33 + recorte + endurecimiento** | **329** | **39** | **4** |

Build real: 317 (33 ≥ 7, 3 ≥ 9). De los 329: 180 se arreglan en 6.12.113+ (próximo CIP), 68 sin
arreglo en 6.12.y (triaje) y 81 antiguos solo en la NVD (cerrar con `CVE_STATUS`). Con poky
`scarthgap-2026-10` el script ya no necesita el apaño de `detail`:

```sh
cd /nox/yocto-routex-rz6
sudo -n -u noxium git -C vulns pull --ff-only
sudo -n -u noxium python3 poky/scripts/contrib/improve_kernel_cve_report.py \
  --spdx build/tmp/deploy/spdx/2.2/routex_w5/recipes/recipe-linux-renesas.spdx.json \
  --datadir vulns --old-cve-report build/tmp/deploy/images/routex-w5/<imagen>.rootfs-<fecha>.json \
  --new-cve-report /tmp/kernel-cve.json
```

## Probado en placa (2026-10-30 a 11-04)

Arranque desde SD (más rápido), módems (RG255C-GL: `ttyUSB0-2`), fibra, Ethernet, `ttySC0`,
watchdog (`cat > /dev/watchdog` + Ctrl-C reinicia), MTU 1500 real con DF por `lanN`, cambios
de configuración. Endurecimiento: `dmesg` con `Kernel is locked down` y
`lsm=lockdown,capability,yama`; sin `/dev/mem`, `/dev/port`, `/proc/kcore`,
`/proc/sysrq-trigger` ni debugfs; `dmesg_restrict` 1, `ptrace_scope` 1; un `.ko` con la firma
rota da `Loading of unsigned module is rejected`.

Avisos de `dmesg` revisados, ninguno es regresión: KASLR sin semilla (u-boot no la pasa:
**KASLR no está activo**), SPI NOR con JEDEC `ff` (igual con cip7; la flash está montada pero
Linux no la usa: decidir en el hilo 5 si se deshabilita el nodo), MTU de `ksz`/`ravb`
(cosmético), irq 56 = `mod-def0` de la SFP que pasa a sondeo (el G2UL no admite doble flanco),
`sfp: No tx_disable pin`.

## Lección: control de flujo en la LAN (no es del kernel)

iperf3 daba ~55 Mbit/s en vez de ~94 y parecía regresión. Era **un PC con el control de
flujo apagado en su tarjeta**: el W5 pasa todo a la CPU por una RGMII de **100 Mbit/s**
(`eth0` ↔ puerto 5 del LAN9646). Con el PC a 1 Gbit/s y sin pausa negociada
(`ethtool lanN`: `Link partner advertised pause frame use: No`; `dmesg`: `flow control off`),
el switch no puede frenarle, tira tramas hacia la CPU (`rx_discards`, `p05_tx_discards`) y TCP
se hunde. El W5 sí anuncia pausa. Se arregla activando el control de flujo en el equipo
(Windows: «Control de flujo» Rx y Tx) o con un cable/enlace a 100. Pasaba igual con el kernel
viejo. Mejora posible aparte: limitar la entrada de `lanN` en el switch.

**Why:** costó varios días de pruebas descartar el kernel (endurecimiento, PAUSE en `ravb`,
QoS, SFP) cuando la causa era el equipo de prueba.

**How to apply:** antes de medir rendimiento, mirar `ethtool lanN | grep -i pause` del lado
del PC; con un cliente que se queja de ~55 Mbit/s, preguntar por el control de flujo.

## GPIO sin debugfs (2026-11-05; fusionado y probado en placa el 2026-11-09, PR #3, `45c51e1`)

Sin `DEBUG_FS` no hay `/sys/kernel/debug/gpio` ni `/sys/kernel/debug/pinctrl`, y sin `DEVMEM`
tampoco se leen los registros `P`/`PM`/`PIN` con `devmem2`. Queda el dispositivo
`/dev/gpiochipN` (`GPIO_CDEV`) con libgpiod 2.x: `gpioinfo` (líneas, consumidor, dirección,
active-low; sin valor) y `gpioget -a -c gpiochipN <línea>` (`--as-is`, no la pasa a entrada).
Una línea pedida por un driver da `Device or resource busy`: se lee por el driver
(`/sys/class/leds/<nombre>/brightness` para power/powerkey de [[project-modem-power]],
`evtest` para gpio-keys). `libgpiod-tools` va solo en `routex-image-dev`
(`packagegroup-nox-debug`, meta-noxium `68a08fc`, PR #3). Si hiciera
falta debugfs de verdad: variante de kernel para la imagen dev con un fragmento propio, no
tocar el de producción.

## Pendiente

- ~~Volver a medir los CVE con el build de `main`~~ hecho el 2026-11-09 (`routex-image-dev`
  `20261109100745`, vulns.git `47a51be7d7` del 07-11): **332 sin parchear, 33 CVSS ≥ 7, 3 ≥ 9**
  (suben 15 por CVE nuevos publicados desde el 30-10). Fuera del kernel aparecen **11 de
  sqlite3 3.45.3** (CVE-2026-119371..119379, -119586, -119591; cuatro de 7,8), nuevos en la
  NVD. Solo los traía strongSwan (plugin `sqlite`, sin uso con `swanctl.conf`): rama
  `strongswan-sin-sqlite` de meta-noxium (`c16c7f7`, `PACKAGECONFIG:remove = "sqlite3"` en
  `meta-routex/recipes-support/strongswan/`), compilada: sin sqlite y **0 CVE fuera del
  kernel**. Túnel PSK probado en placa (2026-11-09): OK. Fusionada (PR #4, `40aa69b`).
- sysctl de endurecimiento (no hay `sysctl.d` en la imagen): **`kptr_restrict` está a 0**
  (ponerlo a 1 o 2), `bpf_jit_harden=2`, `fs.protected_*`.
- Activar `PANIC_ON_OOPS` cuando se haya visto la estabilidad.
- Corregir la letra k del CRA en [[project-cra]]: PAC y BTI son NOP en el Cortex-A55 (ARMv8.2)
  y KASLR no está activo hasta que el u-boot propio pase `kaslr-seed` (hilo 5,
  [[project-cra-arranque]]).
- SPI NOR: en el hilo 5, deshabilitar el nodo del DT o arreglarla si Linux tiene que escribirla.
- `bootargs` del DT con `root=/dev/nfs`: cambiarlo o quitarlo (el root lo pone u-boot).
- Solapes de ID de Fibocom en 0007 con los de CIP (0x010a/0x010b/0x0111/0x0112/0x0115): cuando
  responda Fibocom.
- Fase B2, `meta-renesas` al día (sin prisa): su `rzg2l-family.inc` quita `crypto` de
  `TUNE_FEATURES` (recompila todo el userland), mete un parche de `it6263` que no aplica
  (`SRC_URI:remove`) y trae u-boot/TF-A nuevos.
- El análisis completo y las pruebas paso a paso están en la carpeta de notas compartidas
  de FOX-PC-05 (`side-session-notes/…/hilo3-kernel/PLAN.md`, kernels de prueba A y B en `test/`).
