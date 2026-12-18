---
name: project-fn920c04
description: "Telit FN920C04 (M.2, 5G RedCap, Qualcomm, QMI) en el W5: lo integra Nacho; conecta con wanvisor en placa (2026-12-18, rama telit-fn920c04); trampas CFUN=0, #HSEN y #PDPAUTH; qué falta"
metadata:
  type: project
---

**Estado (2026-12-14): sin empezar.** Lo integra Nacho. Esta nota es su punto de partida:
recoge lo que ya se sabe del módulo, del kernel y de wanvisor para no repetir lo que costó con
el RG255C-GL y el FG132-GL. Todo lo que dice "verificar" está sacado del manual o del código,
**no probado en placa**.

## 0. Estado en placa (2026-12-18): conecta con wanvisor

Rama **`telit-fn920c04`** de apps (sin PR fusionada; froca decide). W5 de Nacho, firmware del
módulo `M0V.060001`, SIM Digi (`internet.digimobil.es`). wanvisor enciende, identifica, deja la
SIM `READY`, registra y conecta por QMI. Lo que hay en la rama para Telit:
identificación (VID `1bc7`, PID `10a0`/`10a4`/`10a9`, filtro de `mdm_model_find()`), ICCID
(`AT#CCID`), contexto (`AT#PDPAUTH`, AUTO → CHAP, sin credenciales → 0), dual SIM
(`AT#SIMSELECT`), RAT (`AT+WS46` 28/36/37), MBN (`AT#FWAUTOSIM`), IMS sin tocar (decidido),
roaming bloqueado por software (registro con stat 5 y APN con roaming off = no registrado, en
`mdm_reg_now()`; decidido), `CFUN=4` y `#HSEN=0` (abajo).

**Visto en placa** (sustituye a lo "por verificar" de abajo donde choque):
- Composición de fábrica `10a0`: interfaz 0 `wwan0` + `cdc-wdm0`; 1, 2 y 3 → `ttyUSB0` (NMEA),
  `ttyUSB1` (**AT**) y `ttyUSB2` (DIAG). Enumera unos 15-20 s después de encender y el primer
  `AT` responde a los ~15 s de enumerar (los `rx tout` iniciales son normales).
- **`CFUN=0` apaga la SIM**: `AT+CGDCONT`, `AT#PDPAUTH`, `AT+CPIN?` y `AT+CMGD` dan `ERROR`
  ("SIM Presence: Required"). wanvisor usa **`CFUN=4`** (solo radio) con Telit en
  `mdm_set_cfun()`.
- **Hot-swap de fábrica activo** (`#HSEN: 1,0` y `1,1`, `#SIMINCFG` activo alto) y en el W5 el
  pin SIMIN no dice que haya SIM (`#SIMPR: 0,0,0`): `+CPIN?` → `SIM not inserted` con la SIM
  puesta. wanvisor pone `AT#HSEN=0,0` y `0,1` (la presencia la mira él por GPIO, como con
  Quectel); vale tras arrancar de nuevo el módulo, así que la primera vez lo apaga y vuelve a
  empezar (`SIM detection disabled in the modem, restarting it to apply`). Se guarda en el
  módulo. Su `#SIMDET` elige ranura: no usarlo para esto.
- `AT#PDPAUTH=<cid>,2,"",""` da `ERROR`: sin usuario ni contraseña se manda `<cid>,0`.
- Trae el cid 2 `ims` y `AT+CGDCONT=2` (borrarlo) da `ERROR`: se ignora.
- Con Digi registra con `+CEREG: 5` (roaming): con el roaming de la APN en off no hay datos.

**Herramientas de prueba**: `box modem verboseon` vuelca cada AT y su respuesta al log
(`verboseoff` para quitarlo; ojo, saca la contraseña del APN en `AT#PDPAUTH`).
`touch /tmp/wanvisor-noreboot` (de root; se borra al reiniciar) evita que `state_fail`
reinicie el equipo al tercer fallo seguido: solo desarrollo, también en la rama.

**Falta**: info de celda (`#RFSTS` para LTE/ENDC, `#NRDS` para NR SA, que no da CID ni TAC en
`#RFSTS`); SMS largos (`+CMGS` en texto concatena hasta 16 según el manual) y recepción; filtro
de `+CCLK` sin NITZ (busca el `80/01/06` de Quectel); probar el cambio a SIM2; probar el bloqueo
de roaming; pausa al apagar entre `pkey` y `power`; `mdm_qmi.c` saca la contraseña del APN en
claro en el log (de antes, para otra PR).

No hay R.xx del cliente para esto: es trabajo de plataforma (otro módem soportado).

## 1. Documentación

En el PC de la oficina, `C:\Users\froca\PROYECTOS\routex-rz\doc\FN920C04\` (sin subir a git,
son documentos "Confidential" de Telit):
- `TC_FN920C04_Family_AT_Command_Reference_Guide_r2.pdf` (1VV0302009 Rev.2, 2025-11-06, 860 pág.).
- `TC_Enabling_QMAP_in_Linux_Application_Note_r1.pdf` (80455NT12007A Rev.1, 21 pág.).
- `TC_FN920C04_Hardware_Design_Guide_r3.pdf` (1VV0301994 Rev.3, 2025-11-06, 73 pág.). Es el
  del **M.2** (Type 3042-S3-B), el que aplica; resumen en §2 bis.

Sin `pdftotext` en Windows ni en luna: el texto se saca con pypdf
(`python -m pip install --target <dir> pypdf` y `sys.path.insert`). Los tiempos de los
cronogramas de encendido y apagado **solo están en las figuras**: para verlas, renderizar la
página con PyMuPDF (`pip install --target <dir> pymupdf`, `page.get_pixmap(dpi=110).save(...)`).

## 2 bis. Hardware Design: encendido, apagado, reset y SIM

Leído el 2026-12-14 (§3.4, §4, §5, §7.2 y §7.3 del manual).

- **Encendido por nivel, como el RG255C**: `FULL_CARD_POWER_OFF_N` (pin 6, 1,8 V / 3,3 V,
  **pull-down interno de 100k**): alto = encendido, bajo o al aire = apagado. Sin PWRKEY. Encaja
  con el modo M.2 de wanvisor (`mdm_m2`) y los gpio-leds del DT sin cambios.
- **Arranque (fig. 3, pág. 31):** `VREG_L6B_1P8` sube a los ~13 ms; **el USB empieza a
  enumerar a los ~15 s** y el módulo **está operativo a los ~50 s**. Telit desaconseja hablar
  con él antes. wanvisor busca el modelo por `lsusb` cada 5 s (hasta 15 veces), espera 4 s y
  empieza con AT: con este módulo empezará unos 30 s antes de tiempo. Ver en placa si los AT
  fallan o se pierden en esa ventana; si es así, esperar a que responda `AT` (o a `+CPIN`, o
  usar `AT#SHDNIND` + pin BOOT_OK, que no tenemos cableado) en vez de un tiempo fijo.
- **Apagado ordenado (fig. 6, pág. 34):** bajar `FULL_CARD_POWER_OFF_N` dispara el apagado; el
  módulo tarda **~1 s** y lo indica bajando `VREG_L6B_1P8` (pin 65). Solo funciona si ya ha
  terminado de arrancar. Telit avisa de que no seguir el procedimiento puede dañar el módulo.
  **Hoy `modem_power_off()` (`wan_mob.c`) baja `pkey` y corta `power` justo después, sin
  esperar**: para este módulo (y probablemente para todos los M.2) conviene esperar entre las
  dos, p. ej. 2-3 s o hasta que desaparezca del `lsusb`, que se puede ver desde software
  (`VREG_L6B_1P8` no llega a ningún GPIO). Lo mismo pasa en el shutdown del kernel, donde
  gpio-leds pone a 0 las dos líneas a la vez ([[project-modem-power]]): un `CFUN=0` antes ya
  se hace, pero no es lo mismo. Si se cambia, que sea con la PR y sin tocar a los demás
  módems sin probarlos.
- **Fast shutdown por GPIO** (`AT#FASTSHDN`, `AT#SHDNIND`): necesita una TGPIO del módulo
  cableada al host. No aplica en el W5.
- **Reset:** `SYS_RESIN_N` (pin 67, pull-up interno de 100k), bajo > 1 s = reset en caliente,
  solo para emergencias. **Telit prohíbe un pull-up externo en esta línea** (latch-up del
  regulador): solo colector abierto. **En el W5 el pin 67 está al aire** (confirmado por el
  usuario con el esquema, 2026-12-14): bien, y sin reset desde el host.
- **`USB_PCIE_SWITCH`** (pin 20, pull-up interno de 10k): al aire o alto = USB (lo que
  queremos); bajo = PCIe EP. Se lee al encender. **En el W5 el pin 20 está al aire**
  (confirmado, 2026-12-14): arranca en USB. Los `CONFIG_0..3` del módulo son GND/GND/NC/NC (pines 21, 69, 75, 1),
  "Port Configuration 2": el host necesita sus pull-ups.
- **Alimentación:** 3,3 V nominal (3,135-4,4 V), **pico de 2,5 A**, rizado máx. 30 mV. En
  LTE a potencia máxima, 1,4 A de media. Ya se encienden los dos módems por turnos porque la
  fuente sufre con los picos: vigilar con este, sobre todo con dos.
- **SIM:** dos ranuras (UIM2 puede ser eSIM opcional, entonces no hay SIM2 externa). Detección
  `UIM1_PRESENT` (pin 66) y `UIM2_PRESENT` (pin 40), activas a nivel alto por defecto
  (estándar M.2), con pull-up interno; se cambia con `AT#SIMINCFG`. Encaja con el parámetro
  `active_high` de `mdm_setne_sim_detection_mode()`.
- **Otros pines:** `W_DISABLE1_N` (pin 8, RF) y `W_DISABLE2_N` (pin 26, GNSS) con pull-up
  interno: al aire, radio activa. `LED_N` (pin 10) en drenador abierto.
- Obligatorios aunque no se usen: `VPH_PWR`, GND, `FULL_CARD_POWER_OFF_N` y USB D+/D−.

## 2. Kernel: ya lo soporta, sin parche

El kernel de la imagen (CIP `6.12.112-cip33`, [[project-cra-kernel]]) ya trae el módulo de
serie (comprobado en `build/tmp/work-shared/routex-w5/kernel-source` en luna):
- `qmi_wwan.c`: `QMI_QUIRK_SET_DTR(0x1bc7, 0x10a0|0x10a4|0x10a9, 0)` (composiciones RmNet,
  interfaz 0 = `wwanN` + `/dev/cdc-wdmN`).
- `option.c`: todas las composiciones `0x10a0`..`0x10ab`. Para `0x10a0`:
  `RSVD(0) | NCTRL(3)`; para `0x10a4`: igual; para `0x10a9`: `RSVD(0) | NCTRL(2) | RSVD(3) | RSVD(4)`.
- Config: `CONFIG_USB_NET_QMI_WWAN=m`, `CONFIG_USB_SERIAL_OPTION=y`. **`CONFIG_RMNET` no está**
  (ver §5).

Así que, a diferencia del RG255C (parche `0009`) y el FG132 (parche `0007`), no hace falta
tocar `meta-noxium` para que enumere. Si hiciera falta algo, va en `meta-noxium` con rama + PR.

## 3. Composición USB (`AT#USBCFG`)

VID `1bc7` (Telit). El PID depende de la composición, que se guarda en el módulo y sobrevive
a una actualización de firmware; el cambio reinicia el módulo solo:

| `#USBCFG` | PID | Interfaces |
|---|---|---|
| 0 (fábrica) | `10a0` | RmNet + NMEA + DUN [+ DIAG] |
| 4 | `10a4` | RmNet + DUN + AUX [+ DIAG] |
| 8 | `10a9` | RmNet + DUN [+ DIAG + ADPL + ADB] |
| 1/2/3, 5/6/7, 9/10 | `10a1/a2/a3`, `10a6/a7/a8`, `10aa/ab` | RNDIS, MBIM o ECM: no nos sirven |

`AT#USBEXT` (0-3, fábrica 3) añade DIAG/ADPL/ADB; con 0 se quitan (Telit dice que es
obligatorio para el selective suspend). Cambia tras reiniciar a mano.

**Decidir en placa**: `10a0` (la de fábrica, con NMEA para GNSS) o `10a4` (dos puertos AT:
DUN + AUX, sin NMEA). Con QMI los datos no van por tty (`tty_pdp = NULL`), así que el DUN queda
libre para AT en cualquiera de las dos. Lo primero en placa: `lsusb`, `lsusb -t`,
`ls -l /sys/bus/usb-serial/devices/` y probar `ATI` en cada `ttyUSBx` para saber qué es cada uno.
Ojo al escribir en `/dev/ttyUSBx` desde un script: si el nodo no existe se crea un fichero
normal que lo tapa.

## 4. wanvisor: qué hay que tocar

Repo de apps `froca2/routex-rz-apps`, `wanvisor/source/` (`git pull` antes de nada; rama del
tema y PR, nunca a `main`). Modelo a copiar: **`quectel_rg255c_gl()`** en `mdm_models.c`, que
es el último QMI M.2 que se integró y funciona.

1. **`include/wani.h`**: `MDM_MANU_TELIT` **ya existe** en el enum de fabricantes (herencia del
   i.MX287). Añadir el modelo (`MDM_TELIT_FN920C04`) al enum de modelos. Si se cambia
   cualquier struct de la shmem, instalar todas las apps juntas.
2. **`mdm_models.c`**:
   - `#define USB_VID_TELIT "1bc7"` y los PID que se acepten.
   - Función `telit_fn920c04()`: `manun`, `model`, `has5G = has4G = 1`, `has3G = has2G = 0`,
     `tty_at` (según §3), `tty_gnss` si `10a0`, `data_mode = WAN_DATA_QMI`,
     `tty_qmi = "/dev/cdc-wdm0"`, `ifname`, `cid_*`, `dual_sim = 1` (tiene `#SIMSELECT`).
     Como los demás, con `pmdm->id != 0` devuelve -1 (KIMO-ToDo del segundo módem).
   - `identify_modem_model()`: rama para el VID de Telit.
   - **`mdm_model_find()` filtra por VID** (`STREQ (USB_VID_QUECTEL, vid) || ...UTAW || ...FIBOCOM`):
     si no se añade Telit ahí, el módem no se ve aunque esté todo lo demás. Fácil de olvidar.
3. **Encendido**: en el W5 los módems son M.2 y se encienden por nivel con
   `FULL_CARD_POWER_OFF#` (`mdm_m2` por placa, gpio-leds del DT; [[project-modem-power]]).
   Confirmado en el Hardware Design: el FN920C04 funciona igual (§2 bis). Hay que mirar dos
   cosas: la espera hasta que esté operativo (~50 s) y la pausa entre bajar `pkey` y cortar
   `power` al apagar. `pwkey_pulse_on/off` solo se usan en placas sin M.2.
4. **Funciones que despachan por fabricante** (hoy solo Quectel y Fibocom; un Telit cae en el
   `default`, que avisa y devuelve -1 o hace algo genérico). Añadir rama Telit en:

   | Función | Fichero | Candidato Telit (verificar) |
   |---|---|---|
   | `mdm_setne_gen` (RAT) | `mdm_cmds_device.c` | `AT+WS46=28` (solo LTE), `36` (solo NR), `37` (ambas, fábrica); se guarda en NVM. No mezclar con `#BND`/`#5GCTL`. También `AT#RATORDER` |
   | `mdm_setne_roaming` | `mdm_cmds_device.c` | `AT#ICMROAMINGEN=<pdn>,<0/1>`, pero es por PDN de su gestor de llamadas `#ICM*`: ver si afecta a una llamada QMI |
   | `mdm_setne_ims_disable` | `mdm_cmds_device.c` | `AT+CEUS=1` (data centric); `AT#IMSSETTING` no tiene un "apagar IMS" |
   | `mdm_setne_redcap_search_timer` | `mdm_cmds_device.c` | solo RG255C; ver si Telit tiene algo equivalente (`AT#OOSTMR`?) |
   | `mdm_get_net_cell_info` | `mdm_cmds_net.c` | `AT#RFSTS` (formato LTE, LTE+ENDC y NR SA distintos) o `AT#SERVINFO`, `AT#LTEDS`, `AT#NRDS` |
   | `mdm_get_sim_iccid` | `mdm_cmds_sim.c` | `AT#CCID` o `AT+ICCID` |
   | `mdm_setne_dual_sim_switch` | `mdm_cmds_sim.c` | `AT#SIMSELECT=1/2` (DSSS); `AT#ENSIM2=1` para habilitar la ranura 2 (tras reinicio) |
   | `mdm_setne_sim_detection_mode` | `mdm_cmds_sim.c` | `AT#SIMDET`, `AT#SIMINCFG`, `AT#HSEN` (hot-swap): leer bien, su `#SIMDET` no es lo mismo que el de Quectel |
   | `mdm_setne_sim_autosel_mbn` | `mdm_cmds_sim.c` | `AT#FWAUTOSIM=1` (cambio de configuración de operador por SIM); con él, `#FWSWITCH` da ERROR |
   | `mdm_send_sms_segment` | `mdm_cmds_sms.c` | `AT+CMGS` / `AT#CMGS` en PDU; hoy solo sabe Quectel |
   | `auth2cgauth` / `mdm_setne_context` | `mdm_cmds_context.c` | **no hay `AT+CGAUTH`** en el manual: es `AT#PDPAUTH=<cid>,<0 none/1 PAP/2 CHAP>,<user>,<pass>` (sin "both") |

5. **Registro**: `AT+CREG` sí existe (el RG255C no lo tenía). `AT+CEREG` admite `<mode>` 0-2
   (como el RG255C); `AT+C5GREG` mirar en placa. `AT+CSQ` existe.
6. **URC**: `parser_cr3` se queda con el texto entre el 2.º y el 3.er `\r` y una URC puede
   colarse ([[project-modem-urc]]). Ojo con URC propias de Telit (`#`...) que no conozcamos.
7. **Llamada QMI**: `worker_qmi.sh` + `/etc/qmi/qmi_mdmN.conf` (de `conf_qmi()` en `mdm_qmi.c`)
   hacen `--wds-start-network` con APN, auth e ip-type en raw-ip, sin QMAP
   ([[project-modem-qmi-registration]]). Debería valer tal cual: el `QMI_QUIRK_SET_DTR` ya está.

## 5. QMAP: no hace falta para empezar

La nota de Telit explica QMAP (multiplexación y agregación) con `rmnet` + `qmi_wwan` en
`pass_through`, mux-id ≥ 129, `--wda-set-data-format` y `--wds-bind-mux-data-port`. Solo
compensa para varios PDN simultáneos o para sacar el máximo caudal. Para una sola sesión, el
modo raw-ip de `worker_qmi.sh` es el de siempre. Si se quisiera: falta `CONFIG_RMNET` en el
kernel (fragmento en `meta-noxium`), libqmi ≥ 1.32 (la imagen lleva 1.34.0) e iproute2 ≥ 6.14
para crear el `rmnet`, y reescribir `worker_qmi.sh`. Con el RG255C ya se descartó el driver de
Quectel precisamente porque forzaba QMAP. Podría interesar más adelante para R.65 (varios
bearers), pero no es parte de esta integración.

## 6. Orden propuesto

1. En placa, a mano (wanvisor parado): enumeración, puertos (§3), `ATI`, `AT+GMR`,
   `AT#USBCFG?`, `AT#USBEXT?`, `AT+WS46?`, `AT#SIMSELECT?`, registro y una llamada QMI con
   `qmicli` como hace `worker_qmi.sh`. Medir cuánto tarda en enumerar y en responder bien a
   AT tras subir `FULL_CARD_POWER_OFF#`, y cuánto tarda en salir del `lsusb` tras bajarlo.
   (Pines 20 y 67 del zócalo ya comprobados en el esquema: al aire, correcto.)
2. Identificación en `mdm_models.c` (§4.1-2) y que wanvisor lo encienda, lo identifique y
   conecte por QMI con los valores por defecto.
3. Funciones por fabricante (§4.4), una a una contra el módem.
4. Al cerrar, actualizar esta nota (comandos probados, sorpresas) y `notas/proyecto.md` §1
   (lista de módems).

**Pruebas en el equipo:** el W5 de Nacho, con su clave de root (ver [[reference-nacho]]; la
`root-key` de FOX-PC-05 es de froca). El wanvisor
de prueba con `POWERON_ONLY` ignora `SIGTERM`: `kill -9` y `/etc/init.d/wanvisor start`, o el
nuevo sale con `EBUSY`.

**Why:** que Nacho (y su Claude) partan de lo ya averiguado: el kernel ya lo reconoce, dónde
se despacha por fabricante y las trampas conocidas (filtro de VID, `CGAUTH`, URC, apagado
sin esperar, arranque de ~50 s). **How to apply:** leer junto con [[project-rg255c]], [[project-modem-power]],
[[project-modem-qmi-registration]] y [[project-modem-urc]]; verificar cada comando AT en placa
antes de darlo por bueno.
