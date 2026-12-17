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

1. **Bootloader propio en la SPI** (TF-A 2.9 con el parche de Aries + u-boot 2024.07 con A/B
   y lista blanca del entorno): BL2 y FIP por SCIF, comandos abajo ("Grabar la SPI por
   SCIF"). También vale `sf update` desde u-boot con los mismos ficheros y direcciones.
   **Antes, copia de la SPI y comprobar que no sale a ceros.**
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

### Grabar la SPI por SCIF (flash writer)

Ficheros probados en placa (en FOX-PC-05; los mismos en luna, `/home/noxium/w5-bootloader/`):

| Qué | Fichero | Dónde (FOX-PC-05) |
|---|---|---|
| Flash writer | `Flash_Writer_SCIF_MSRZG2UL_DDR4_1GB_MSRZ.mot` (el de Aries, 275884 bytes; el que se usó en la recuperación de noviembre) | `Downloads\w5-recuperacion\` |
| BL2 | `bl2_bp_spi-routex-w5-tfa29.srec` (TF-A 2.9 de scarthgap) | `Downloads\w5-recuperacion\` |
| FIP | `fip-bl31gcc9-lista-blanca.srec` (BL31 de GCC 9 + u-boot con lista blanca), sha256 `2dafbda4…4224bcd` | `Downloads\w5-apps\` |

**No usar los `bl2_*`/`fip-routex-w5.srec` de `deploy/images/routex-w5/`**: ese FIP lleva el
BL31 de GCC 13, que falla en 2 de cada 5 arranques ([[project-cra-actualizacion]] §8).

Secuencia (la estándar del flash writer de Renesas; las direcciones son las de las notas):
1. Pines de modo en **descarga por SCIF** (cuáles en el W5: no está apuntado en las notas;
   preguntar a froca o a HW). Consola en `ttySC0`, **115200 8N1**, sin control de flujo.
2. Encender: sale `SCIF Download mode ... -- Load Program to SRAM --`.
3. Enviar el `.mot` como fichero de texto (Tera Term: File → Send file, sin "Binary"). Sale el
   banner del flash writer y el prompt `>`.
4. Opcional: `SUP` y cambiar el terminal a 921600 para que vaya más rápido.
5. BL2:
   ```
   >XLS2
   Program Top Address  H'11E00
   Qspi Save Address    H'00000
   please send !        -> enviar bl2_bp_spi-routex-w5-tfa29.srec
   Clear OK?(y/n)       y
   ```
6. FIP:
   ```
   >XLS2
   Program Top Address  H'00000
   Qspi Save Address    H'1D200
   please send !        -> enviar fip-bl31gcc9-lista-blanca.srec
   Clear OK?(y/n)       y
   ```
   `1D200` es por TF-A 2.9; el `20000` que sale en notas antiguas era de TF-A 2.10, descartado.
7. Pines de vuelta a arranque desde SPI y apagar y encender.
8. En u-boot, sin SD: `env default -a` y `saveenv`.

Para volver a lo de Aries: `bl2_bp-msrzg2ul-baa.srec` y `fip-msrzg2ul-baa.srec` en
`Downloads\w5-recuperacion\` (mismas direcciones: BL2 `11E00` → `00000`, FIP `00000` → `1D200`).

**Why:** que el Claude de Nacho no use los accesos de froca que aparecen en el resto de notas
y sepa qué pedir. **How to apply:** actualizar esta nota cuando Nacho tenga clave en GitHub,
el W5 preparado o cuenta en luna.
