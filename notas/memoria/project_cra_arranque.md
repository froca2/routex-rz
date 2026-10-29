---
name: project-cra-arranque
description: CRA hilo 5, arranque seguro — entradas que salen del hilo 1: u-boot interrumpible y su diff propuesto (diff 6, sin aplicar), JTAG bloqueado en OTP, descarga por SCIF y salidas por ttySC0; necesita muestras con U15
metadata:
  type: project
---

**Estado (2026-10-26): sin empezar; necesita muestras con el U15.** Hilo 5 de [[project-cra]]
(letras f, e; R.72, R.183, R.192-193). Sale del hilo 1 ([[project-cra-credenciales]]).

## u-boot (aplazado al hilo 5 por el usuario, 2026-10-20)

Hoy los W5 arrancan desde la SD con el u-boot de Aries pregrabado en el SOM (MSRZG2UL); el de
meta-renesas no se usa. El definitivo arrancará desde la eMMC con u-boot propio y "todas las
seguridades", junto con el arranque seguro.

Lo que hay (`u-boot-initial-env`, `include/configs/smarc-rzg2ul.h` de renesas-u-boot-cip
`4eebfbaa`): `bootdelay=2`, `bootcmd=env default -a;run bootcmd_check;run bootimage`, entorno en
eMMC (`CONFIG_ENV_IS_IN_MMC`), `bootargs ... rw`. Con 2 s para pulsar una tecla se llega a la
consola de u-boot y de ahí a `init=/bin/sh`: root sin contraseña aunque Linux esté cerrado.
`bootdelay` se lee del entorno guardado **antes** del `env default -a`. Si el arranque falla,
cae al prompt. Nada en Linux usa el entorno (sin `libubootenv` ni `fw_setenv`).

**Diff 6 propuesto (sin aplicar)**: `meta-routex/recipes-bsp/u-boot/u-boot_2024.07.bbappend`
(`u-boot-renesas.inc` usa `u-boot.inc` de poky, que funde los `*.cfg` de `SRC_URI`):
```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
# Produccion: sin pausa ni consola de u-boot y sin entorno guardado. Para depurar un
# equipo concreto: ROUTEX_UBOOT_DEBUG = "1" en local.conf
SRC_URI += "${@'' if d.getVar('ROUTEX_UBOOT_DEBUG') == '1' else 'file://routex-prod.cfg file://0001-routex-reset-si-falla-el-arranque.patch'}"
```
`files/routex-prod.cfg`: `CONFIG_BOOTDELAY=-2`, `# CONFIG_ENV_IS_IN_MMC is not set`,
`CONFIG_ENV_IS_NOWHERE=y`. El parche añade `;reset` al final de `CONFIG_BOOTCOMMAND`. Falta ver
que `merge_config.sh` no se queja de los `CONFIG_SYS_MMC_ENV_*` huérfanos y probar que no hay
prompt ni con el teclado pulsado ni con la eMMC sin kernel. La recuperación iría por el flash
writer (descarga por SCIF), sin consola de u-boot. `upgradefw` no actualiza u-boot: solo llega a
equipos grabados de nuevo (no hay ninguno vendido).

## JTAG y descarga por SCIF (pack de seguridad de Renesas, 2026-10-20)

- **JTAG**: en el U11 de los prototipos siempre abierto. En el U15, `OTPJAM` elige entre sin
  autenticación (fábrica), con un ID de 128 bits (la OTP guarda el hash) o bloqueado.
  **Decidido: bloqueado en la serie** (`OTPJAM` = 11b), grabado en producción. Es OTP: probar
  antes el procedimiento en muestras.
- **Descarga por SCIF**: vía de recuperación y también forma de grabar otra cosa. Con el
  arranque seguro, la imagen tiene que ir firmada igualmente; `SECBTOPTION1` permite desactivar
  la descarga por SCIF y el arranque de emergencia. Propuesta: dejarla, con firma obligatoria.
- Detalle: manual R11AN1002, §3.3 (Secure Debug) y §3.5 (Provisioning); guía R11AN1000 (tabla
  de ajustes OTP).
- Hasta el arranque seguro, quien tenga el equipo en la mano puede reescribir la eMMC: al
  análisis de riesgos (hilo 8).

## `ttySC0`

El login por `ttySC0` queda siempre habilitado (decidido en el hilo 1; conector sin montar en
producción). Las salidas de u-boot y del kernel por ese puerto se deciden aquí.

## u-boot propio sin probar

Hoy se arranca de SD con el u-boot que Aries dejó grabado en la SPI, no con el de la imagen.
El nuestro lleva los 11 parches CVE de poky (hilo 2, paso 4, meta-noxium `9bca309`): al pasar
a arranque desde eMMC, probar DHCP y arranque desde ext4 con él ([[project-cra-sbom]]).
