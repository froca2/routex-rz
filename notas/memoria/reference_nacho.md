---
name: reference-nacho
description: "Accesos y entorno de Nacho (VM Nacho 10.133.2.23): GitHub con su cuenta, SDK en su VM, sin luna; W5 propio por actualizar de SD antigua a eMMC con lo último"
metadata:
  type: reference
---

Nacho trabaja en el proyecto desde el 2026-12 (primer tema: [[project-fn920c04]]). Su Claude
corre en su VM; esta nota dice qué tiene y qué no. **Usar solo estos accesos**: las claves,
cuentas y máquinas de froca que salen en otras notas (FOX-PC-05, `root-key`, `froca@luna`,
VM `sbox-rz`, la clave `noxium` de luna) no son suyas.

## Lo que tiene (2026-12-16)

- **VM `Nacho`**, `ssh` en `10.133.2.23:22` (misma red que luna, `10.133.0.0/16`).
- **GitHub**: colaborador de `froca2/routex-rz` (notas), `froca2/routex-rz-apps` y
  `froca2/meta-noxium-rz`, **con su propia cuenta**. Su clave SSH va en **su** cuenta de
  GitHub (Settings → SSH keys), no en `froca2`: si la metiera en `froca2`, sus commits y
  push aparecerían como de froca. Pendiente de darla de alta (2026-12-16).
- **SDK ya instalado en su VM.** Al compilar, `PHOME` (raíz de su clon de las apps) y
  `SDK_SUBNAME=rzg2ul`, y el `environment-setup-cortexa55-poky-linux` de su SDK (en la VM de
  froca, `/opt/routex/1.0`). Sin `PHOME`/`SDK_SUBNAME` falla; `-Werror` activo. Comprobar que
  su SDK es el mismo que el de `sbox-rz` (fecha del instalador o `version-*` del SDK): uno
  más antiguo puede dar binarios que no casen con la imagen actual.
- **Flujo**: rama del tema y PR en apps (y en `meta-noxium` si hiciera falta); **froca
  fusiona**. Notas: `git pull --rebase`, su nota de tema y push a `main` del repo de notas.

## Lo que no tiene

- **luna** (Yocto, `bitbake`, imágenes, manuales en `/nox/yocto-routex-rz6`): sin cuenta.
  Si hace falta, lo previsto es un usuario `nacho` con `sudo -u noxium`, como froca, no
  compartir cuenta. Mientras, las imágenes y bundles se los pasa froca.
- **Manuales de fabricantes** (PDF "Confidential", `doc/` del PC de froca): fuera de git; se
  los pasa froca.

## Su W5 (por preparar, 2026-12-16)

Tiene un W5 que **arranca de SD con una versión bastante antigua**. Se deja como el de froca:
arranque de **eMMC** con la última imagen y la misma configuración. Pasos (detalle en
[[project-cra-actualizacion]] §8-§12 y §15; hacerlo con froca, que una vez dejó un equipo sin
bootloader):

1. **Bootloader propio en la SPI** (TF-A 2.10 + u-boot 2024.07 con A/B y lista blanca del
   entorno). FIP actual: `fip-bl31gcc9-lista-blanca.{bin,srec}` (luna
   `/home/noxium/w5-bootloader/`, copia en FOX-PC-05 `Downloads\w5-apps`). Con el u-boot de
   Aries de fábrica hay que grabar también el BL2 (`bl2_bp_spi-routex-w5`). Por SCIF con el
   flash writer (`XLS2`; BL2 en `00000`, FIP en **`1D200`**) o con `sf update` desde u-boot.
   **Antes, copia de la SPI y comprobar que no sale a ceros.** Después,
   `env default -a; saveenv`.
2. **eMMC**: arrancar una SD con la imagen nueva (`.wic` de `routex-image-dev` o
   `routex-image`, Balena Etcher) y desde ella `zcat imagen.wic.gz | dd of=/dev/mmcblk0 bs=1M`
   la primera vez (RAUC no crea particiones). Después, sin SD: arranca la ranura A de la eMMC.
   Las siguientes, `upgradefw` o `rauc install` con el `.raucb`.
3. **Aprovisionar**: `provision` (cuentas, `admin`, UNESA y MAC; `provision done`). Ver
   [[project-cra-credenciales]].
4. **Configuración igual que la del W5 de froca**: exportar su `.nox` (**con frase**; sin frase
   no se exporta) e importarlo en el de Nacho con la misma frase. Los secretos se recifran con
   la clave del equipo que importa; avisa de que el XML es de otro número de serie (normal).
   Revisar lo que es propio del equipo (direcciones IP, nombre) para que no choquen si están
   en la misma red. Ver [[project-cra-servicios]] fase 6.
5. **SSH como root**: añadir **su** clave pública, no la `root-key` de froca.

**Why:** que el Claude de Nacho no use los accesos de froca que aparecen en el resto de notas
y sepa qué pedir. **How to apply:** actualizar esta nota cuando Nacho tenga clave en GitHub,
el W5 preparado o cuenta en luna.
