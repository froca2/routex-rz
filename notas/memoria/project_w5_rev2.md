---
name: project-w5-rev2
description: Nueva revisión de la placa W5 (2026-12-18) — cambios pedidos, switch (seguir con LAN9646), propuesta del usuario: una sola MAC con la SFP en el SGMII del switch y ETH_B opcional, módulo OSM (OSM-SF-IMX93 de TRIA frente al i.MX91 y al Aries), RGMII a 100 por tensiones de E/S, sugerencias de hardware
metadata:
  type: project
---

**Estado (2026-12-19)**: análisis hecho con el usuario; nada decidido con HW todavía. El usuario
propondrá a HW **LAN9646 y una sola MAC** (ver "Propuesta para HW"). Toca a
R.72 (arranque seguro), R.85/R.159 (watchdog, actualización), R.160/R.189 (hora) y a la
WAN (SFP y módems).

## Cambios que pide el usuario para la nueva placa

1. **Regleta (puente) para inhibir el watchdog** TPS3851 y recortar su tiempo (hoy ~14 min).
   Detalle del tiempo propuesto en [[project-cra-actualizacion]] §16 (1 µF ≈ 55-105 s,
   `wdit = 60`, refresco temprano en zinit).
2. **Conector M.2 de los módems girado, en el borde**: latiguillos de antena más cortos y sitio
   para módems 5G "puros" (M.2 3052, más largos que los RedCap 3042).
3. **Las dos MAC de la MPU**: una para la SFP y otra para el switch. *Cambiado el 2026-12-19:
   una sola MAC, ver "Propuesta para HW".*
4. **GPIO al pin 3 (TX_DISABLE) de la jaula SFP**: hoy `sfp: No tx_disable pin` y emite siempre.
5. **Posible cambio de módulo OSM**: el MRZG2LS-BAA de Aries ha triplicado su precio (RAM) y
   anuncian 24 meses de plazo. Un proveedor ofrece OSM-IMX91 y OSM-IMX93 de TRIA a buen precio.

## RGMII a 100: causa (usuario, 2026-12-18)

`eth0` va en `fixed-link` a 100 al puerto 5 del LAN9646 por un **problema de tensiones de E/S**
(malentendido con Aries): en el OSM la MAC va a **1,8 V** (PMIC); en la placa la RGMII iba a
3,3 V. Bajada en placa a **2,5 V** y con retardos en el DT funciona a 100, a 1000 no. Prueba en
curso: adaptador USB/I2C para reprogramar el PMIC en marcha a 3,3 V.

Cautelas apuntadas antes de esa prueba:
- Confirmar con Aries **qué más cuelga de ese raíl de 1,8 V** (eMMC, SPI, otros bancos): a 3,3 V
  podría romper el módulo.
- En el RZ/G2UL la tensión de los buffers de Ethernet la fija `ETHn_POC`, que `pinctrl-rzg2l`
  programa con `power-source` en el pinctrl de `eth0` (y el bootloader también la toca): con
  3,3 V hay que poner `power-source = <3300>`.
- Prueba más segura, si el VDDIO del LAN9646 admite 1,8 V (familia KSZ9477 sí; confirmar en la
  hoja): bajar la placa a 1,8 V en vez de subir el módulo.
- Meses de 3,3/2,5 V entrando en pines de 1,8 V: algún prototipo puede tener la Ethernet
  degradada.

**Nueva placa: misma tensión a los dos lados.** El usuario prefiere alimentar la RGMII de la placa
desde el PMIC del OSM si tiene potencia; propuesta: **1,8 V con LDO propio en la placa**
(VDDIO del switch y del PHY puente), habilitado con el power-good del módulo (sin
retroalimentación por los pines), y la tensión de las RGMII escrita en la hoja del módulo
(pedirlo al proveedor). Retardos RGMII en un solo sitio, decidido en el esquema; resistencias
serie de 22-33 Ω (o 0 Ω) junto a cada emisor; longitudes igualadas por grupo.

## Switch: seguir con el LAN9646

4 PHY GbE + RGMII + SGMII, PTP 1588v2; driver `ksz` en mainline desde la 6.13 (en nuestra CIP
6.12 ya funciona). Alternativas: KSZ9477 (5 PHY, mismo driver), RTL8365MB (barato, sin PTP,
NDA), Marvell 88E6352/6390 (`mv88e6xxx`, PTP, NDA y caro), LAN9645xF (driver DSA aún en
revisión en ago-2026: pronto).

**SFP en la segunda MAC**: las MPU (RZ/G2UL e i.MX9x) solo tienen RGMII y la SFP habla
1000BASE-X/SGMII: hace falta **PHY puente**, Marvell **88E1512** (SFP por phylink en el driver
`marvell` de mainline; alternativa TI DP83869). Ventaja: la WAN no pasa por el switch de la LAN
(aislamiento; un fallo de `eth0` no tumba `sfp0`, ver [[project-ravb-tx-timeout]]). Si no
compensa: SFP en el SGMII del LAN9646 y CPU a 1 Gbit/s.

Alternativas al par LAN9646 + 88E1512 (2026-12-19), por las funciones que sobran: casi no cuestan
(el driver no las usa y el LAN9646 ya es el barato de su familia); lo que manda es driver en
mainline, temperatura industrial y RGMII a 1,8 V. Switch: RTL8365MB (4 PHY + RGMII, `rtl8365mb`,
sin PTP; sin confirmar rango industrial ni 1,8 V), Marvell 88E6141 (NDA, no más simple). Puente:
TI DP83869HM (industrial, pero su soporte de SFP en Linux seguía en revisión en jun-2026: habría
que mantener un parche), RTL8211FS(I) (soporte de fibra dudoso). Un switch sin gestión no sirve
(`lanN`, VLAN, L2TP por puerto, QoS).

## Propuesta para HW (usuario, 2026-12-19)

**LAN9646 y una sola MAC**: la CPU por ETH_A a 1 Gbit/s al puerto RGMII del switch y la SFP en su
SGMII, como hoy (`sfp0` como puerto DSA, sin software nuevo). Sin 88E1512. Se pierde el
aislamiento WAN/LAN; el i.MX93 tampoco enrutaría mucho más de 1 Gbit/s.

- **Otros OSM con una sola MAC**: el estándar admite 0-2 Ethernet; usando solo ETH_A vale
  cualquier OSM-S que la saque (comprobarlo en cada hoja, igual que la tensión de la RGMII y qué
  controlador va a ETH_A: en el i.MX93 uno es el eQoS/`stmmac` con TSN y otro el FEC; TRIA dice
  ETH_A = ENET1, mirar en el manual de NXP cuál es). Cambiar de SoC cuesta bootloader, DT, drivers,
  arranque seguro y A/B: la ventaja realista es la **segunda fuente del mismo i.MX93** (Toradex,
  Ezurio, F&S). Sin funciones propias del fabricante (p. ej. la LVDS de TRIA en los pines RGB).
- **Segunda MAC (ETH_B) como variante de montaje**: huella de un PHY de cobre (88E1512, DP83867…)
  y RJ45 propio, sin poblar en la versión base. Usos: **WAN Ethernet** que no pasa por el switch
  (recupera el aislamiento) o **puerto de gestión fuera de banda** (encaja con el paquete `mgmt`
  de [[project-cra-servicios]] fase 4; argumento para el CRA). Uno u otro según configuración.
  El DT de cada variante habilita ETH_B; el ID de revisión de placa sirve también para la
  variante. Ese PHY a 1,8 V cuenta contra los 100 mA de `ETH_IOPWR`: otro motivo para LDO propio.

## Módulo: recomendación OSM-SF-IMX93 (TRIA), no el i.MX91

| | RZ/G2UL (Aries) | i.MX91 | i.MX93 |
|---|---|---|---|
| CPU | 1× A55 1,0 GHz | 1× A55 1,4 GHz | 2× A55 1,7 GHz + M33 + NPU |
| Ethernet | 2× RGMII | 2× RGMII | 2× RGMII (una con TSN) |
| Kernel mainline | sí | entró en 2025, **no está en la CIP 6.12** | maduro en 6.12 |
| Arranque seguro | solo variante U15 (sin muestras) | AHAB/EdgeLock | AHAB/EdgeLock |

- Por qué i.MX93: kernel (CIP 6.12), ~3,4× de CPU (IPsec, QoS, FRR), arranque seguro sin
  depender de una variante (confirmar con el número de pieza), GPIO con IRQ en los dos flancos
  en los pines nativos del SoC (adiós sondeo de `mod-def0` y apaño de [[project-gpio]]; ojo: la
  mayoría de los GPIO del OSM de TRIA van por expansores I2C, ver abajo), varios proveedores OSM-SF
  (TRIA, Toradex, Ezurio, F&S): diseñar ceñido al estándar OSM 1.1 Size-S.
- Coste en software: imx-boot (ELE + TF-A + u-boot de NXP), rehacer A/B, contador, lista blanca
  y arranque seguro; DT nuevo y meta-freescale; `fec`/`stmmac` en vez de `ravb`; grabación por
  USB con `uuu` en vez de SCIF; repetir el análisis de CVE. Apps casi intactas.
- Pedir a TRIA: hoja y pinout (el PDF dice "OSM-MF" y 30×30 mm, incoherente), que saca las dos
  RGMII y a qué tensión, BSP scarthgap, RAM/eMMC, temperatura industrial, longevidad; comparar
  precio con Toradex y Ezurio.
- **Común a los tres**: solo USB 2.0 y sin PCIe: un 5G puro se queda en ~300 Mbit/s reales.
  5G a pleno: i.MX8M Plus o i.MX95 (TRIA OSM-LF-IMX95), más grande y caro. Decidir qué
  velocidad por módem se pide.

## Manual de TRIA leído (2026-12-19)

`doc/TRIA/TRIA OSM-SF-IMX93_IMX91 User Manual-v4` (feb. 2026, uno para los dos; solo en el PC
de la oficina, sin subir). Lo que importa para el W5:
- **Size-S, 30×30 mm**, OSM 1.1, 322 pines (el "OSM-MF" de la tabla técnica es una errata). 5 V
  ±5 % de entrada única, 0,5 W en reposo y ~2 W a plena carga (i.MX 9352).
- **i.MX91: solo muestras de ingeniería bajo pedido** (115534, ES1). Otro motivo para el i.MX93.
- **Variantes i.MX93 "PV"**: 111852 (9352, 2 GB, 16 GB eMMC, −40..85 °C) y 111801 (9352, 1 GB,
  8 GB). Hay 9332 sin NPU (DCL, −25..85) bajo pedido o PV; para un router sobra la NPU: preguntar
  precio del 9332 industrial. Inline ECC desactivado por defecto (pedirlo a TRIA). eMMC MLC salvo
  la de 64 GB (20 GB en pSLC).
- **Ethernet**: ETH_A = ENET1 y ETH_B = ENET2, RGMII a 1 Gbit/s con **MDIO separado** para cada
  una. **`ETH_IOPWR` (M17) da 1,8 V a la placa para la Ethernet, máx. 100 mA**: es lo que quería
  el usuario (misma tensión a los dos lados), pero 100 mA puede no llegar para todo el VDDIO del
  LAN9646 + 88E1512; usarlo si el consumo de los dominios RGMII cabe, si no LDO propio
  habilitado por `CARRIER_PWR_EN`.
- **Toda la E/S a 1,8 V** (SPI, I2C, UART, GPIO, JTAG): el SPI del switch, la SFP, el TPS3851,
  los módems (power/powerkey) y la consola necesitan 1,8 V o adaptadores de nivel.
- **USB**: 2× USB 2.0; **solo USB_A tiene OTG** y es el de `uuu` (serial downloader). Con dos
  módems: o un módem en USB_B y el otro en USB_A con un conmutador USB hacia un conector de
  servicio, o un hub en USB_B para los dos (comparten 480 Mbit/s) y USB_A libre para servicio.
- **GPIO**: de los 20 "GPIO" OSM, 16 son de dos expansores **PCAL6408A** por I2C (0x20/0x21,
  sin línea de interrupción documentada: preguntar) y solo 4 nativos (GPIO_A_4..7, dos
  compartidos con SPI CS1). Pines nativos aprovechables como GPIO si no se usan sus funciones:
  UART_A RTS/CTS, UART_B, PWM_0/1, CAN_A/B, I2S, SPI_B. Ojo: UART_CON_TX, UART_C_TX, I2S_LRCLK e
  I2S_A_DATA_OUT son **straps de arranque** (sin pull-up/down en la placa). Lo que necesita
  interrupción por flanco (SFP, botón) a pines nativos; lo lento (LED, power de los módems) puede
  ir a los expansores.
- **Arranque**: `BOOT_SEL0#/1#` (eMMC o SD), `FORCE_RECOVERY#` a GND = USB serial downloader
  (`uuu`), `TEST_GENERIC`; todos en drenador abierto, sin resistencias en la placa. Si falla el
  medio de arranque, entra solo en serial downloader. Puente para `FORCE_RECOVERY#` en la placa.
- **Reset y alimentación**: `SYS_RST#` (U17, POR_B, drenador abierto, la placa puede resetear el
  SoC), `PWR_BTN#`, `CARRIER_PWR_EN` (V17, la placa no debe alimentar nada antes). Watchdog del
  SoC programable 1-600 s.
- **RTC**: RV-8803-C7 opcional en el módulo (I2C_A 0x32), `RTC_PWR` (W17) para supercondensador:
  el módulo da 3,3 V siempre encendidos para cargarlo. Confirmar que la variante pedida lo lleva.
  Cubre lo de [[project-cra-hora]].
- **EEPROM** del módulo en I2C_A 0x50-0x53: no poner nada más en esas direcciones; desde 0x80
  libre para nosotros (¿MAC, número de serie?).
- **SDIO_A** 1,8/3,3 V (SD de la placa), SDIO_B solo 1,8 V. PMIC en I2C_B 0x25.
- **Problemas conocidos**: silicio A2 del i.MX93 necesita firmware ELE 2.0.2 (BSP LF6.12.20) y
  **el BSP de TRIA aún no tiene kernel 6.12**: lo nuestro sería CIP 6.12 + DT propio, con el
  firmware ELE de NXP. Solo arranca desde el A55 (sin M33), sin importancia para nosotros.

## Identificador de placa y EEPROM (propuesta, 2026-12-19)

**Hardware**: lo que describe el hardware (revisión y variante de montaje) en **resistencias**, a
GPIO o, si faltan pines, en un divisor a ADC_0/ADC_1 (ref. 1,8 V; resistencias al 1 %; comprobar
el ADC en el u-boot del i.MX93); lo de cada equipo (número de serie, MAC) en la **EEPROM de la
placa**. No usar la EEPROM del módulo (identifica al módulo, no a la placa). Ejemplo de 5 bits:
0-2 revisión (000 = sin identificar), 3 = ETH_B poblado, 4 reservado.

**Software**:
- **FIT firmada** con kernel, todos los DT y overlays por variante (hace falta también para el
  arranque seguro, hilo 5); en Yocto `KERNEL_IMAGETYPE = "fitImage"` y `kernel-fitimage`.
- **u-boot** lee el ID en `board_late_init` y arranca `bootm ${loadaddr}#conf-routex-w5-rev2`
  (+ `#overlay-ethb`). La elección se calcula en código, **no en el entorno** (respeta la lista
  blanca de `BOOT_*`). ID desconocido: DT más conservador, aviso y anotación para Linux. ID en
  bruto a Linux (`/chosen` o `bootargs`).
- **Linux y apps**: `compatible` (`"noxium,routex-w5-rev2"`) y `model` por DT; la tabla de
  `sysi_hw.h` (`SYSI_HWID_*`, `wdit`) se asocia al `compatible`; revisión en `status`, web y SNMP.
- **RAUC**: un solo `compatible` por familia, un solo bundle para todas las revisiones.
- Límite: solo entre revisiones con i.MX93. Los prototipos RZ/G2UL son otro `MACHINE` y otro
  `compatible` de RAUC. El ID tiene que estar desde la primera placa con i.MX93.

**Reparto de los I2C del OSM** (todos a 1,8 V con pull-ups de 2,2 kΩ en el módulo: no añadir más
en la placa):

| Bus | En el módulo | Para la placa |
|---|---|---|
| I2C_A (estándar) | EEPROM módulo 0x50-0x53, RTC 0x32 | **EEPROM de la placa en 0x54** |
| I2C_B (estándar) | PMIC 0x25 | nada |
| I2C_CAM (estándar) | expansores 0x20/0x21 | SFP por aislador, sensor de temperatura |
| I2C_LCD (propio de TRIA, D6/D7) | nada | evitarlo: no estaría en otros OSM |

- **EEPROM**: **24AA025E48** (A0-A2: A2 = 1 → 0x54; la 24AA02E48 está fija en 0x50 y choca),
  alimentada a **1,8 V** del LDO de la placa (a 3,3 V no reconoce los niveles altos del bus; nunca
  de los `VCC_x_TEST`). Nada más en I2C_A (si algo bloquea la EEPROM del módulo, no arranca).
  Protección: pin WP si el encapsulado lo tiene (punto de prueba para fábrica), si no
  `read-only` en el DT. u-boot la lee en `board_late_init`; Linux con `at24` y celdas `nvmem`
  enlazadas con `nvmem-cells` a la Ethernet: MAC sin `ethaddr` en el entorno.
- **SFP**: su EEPROM está en 0x50/0x51, su I2C es de 3,3 V y se enchufa en caliente: en I2C_CAM
  tras un **TCA9543A** (canal 0 SFP con pull-ups a 3,3 V, canal 1 de reserva) o un **PCA9306** con
  habilitación; el driver `sfp` con `i2c-bus` al canal.

## Otras sugerencias de hardware

- **Watchdog/reset**: puente en SET1 con su estado leído por GPIO; CWD 1 µF; WDI con
  resistencia; GPIO en drenador abierto al `MR` del TPS3840 (reset ordenado), inactivo al arrancar.
- **SFP**: TX_DISABLE con pull-up (láser apagado hasta el driver); TX_FAULT, LOS, MOD_ABS a GPIO
  con IRQ; I2C propio; alimentación filtrada SFF-8431 para SFP de cobre (1,5-2 W).
- **Módems**: fijaciones 3042 y 3052; 3,3 V por ranura con picos ≥ 3 A; interruptor de carga por
  ranura además de FULL_CARD_POWER_OFF#/RESET#/W_DISABLE#; disipación al chasis; SIM con
  detección y ESD; un 5G puro usa 4 antenas: con dos módems + GNSS hasta 10 SMA en la carátula.
- **Hora e identidad**: RTC con supercondensador (RV-3028 o el del i.MX93 si el módulo saca VBAT;
  ver [[project-cra-hora]]); EEPROM con EUI-48 (24AA025E48) para las MAC; ID de revisión de
  placa (straps o EEPROM) para elegir el DT con una sola imagen.
- **Fabricación**: USB OTG accesible para `uuu` y modo de arranque; consola serie en conector;
  puntos de prueba en WDI, RESET y raíles.
- **Sensores**: temperatura junto a los módems; tensión de entrada y aviso de corte con retención.

**Resumen para HW (2026-12-19)**: documento compartible de Claude «Routex W5: propuesta para la
nueva placa» (https://claude.ai/artifact/DBVRNRKtXqPvs6Ru5aYcCQ) y su exportación a PDF en
`doc/Routex W5 propuesta para la nueva placa.pdf` (A4, 6 páginas; solo en el PC de la oficina,
sin subir a git). Si cambia el documento, volver a exportar el PDF.

**Por hacer**: resultado de la prueba del PMIC; hablar con HW; pedir datos a TRIA (y precio a
otros proveedores OSM-SF i.MX93).
