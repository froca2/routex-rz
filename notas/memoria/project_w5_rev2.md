---
name: project-w5-rev2
description: Nueva revisión de la placa W5 (2026-12-18) — cambios pedidos, switch (seguir con LAN9646), SFP en la segunda MAC con PHY puente, módulo OSM (OSM-SF-IMX93 de TRIA frente al i.MX91 y al Aries), RGMII a 100 por tensiones de E/S, sugerencias de hardware
metadata:
  type: project
---

**Estado (2026-12-18)**: análisis hecho con el usuario; nada decidido con HW todavía. Toca a
R.72 (arranque seguro), R.85/R.159 (watchdog, actualización), R.160/R.189 (hora) y a la
WAN (SFP y módems).

## Cambios que pide el usuario para la nueva placa

1. **Regleta (puente) para inhibir el watchdog** TPS3851 y recortar su tiempo (hoy ~14 min).
   Detalle del tiempo propuesto en [[project-cra-actualizacion]] §16 (1 µF ≈ 55-105 s,
   `wdit = 60`, refresco temprano en zinit).
2. **Conector M.2 de los módems girado, en el borde**: latiguillos de antena más cortos y sitio
   para módems 5G "puros" (M.2 3052, más largos que los RedCap 3042).
3. **Las dos MAC de la MPU**: una para la SFP y otra para el switch.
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

## Módulo: recomendación OSM-SF-IMX93 (TRIA), no el i.MX91

| | RZ/G2UL (Aries) | i.MX91 | i.MX93 |
|---|---|---|---|
| CPU | 1× A55 1,0 GHz | 1× A55 1,4 GHz | 2× A55 1,7 GHz + M33 + NPU |
| Ethernet | 2× RGMII | 2× RGMII | 2× RGMII (una con TSN) |
| Kernel mainline | sí | entró en 2025, **no está en la CIP 6.12** | maduro en 6.12 |
| Arranque seguro | solo variante U15 (sin muestras) | AHAB/EdgeLock | AHAB/EdgeLock |

- Por qué i.MX93: kernel (CIP 6.12), ~3,4× de CPU (IPsec, QoS, FRR), arranque seguro sin
  depender de una variante (confirmar con el número de pieza), GPIO con IRQ en los dos flancos
  (adiós sondeo de `mod-def0` y apaño de [[project-gpio]]), varios proveedores OSM-SF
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

**Por hacer**: resultado de la prueba del PMIC; hablar con HW; pedir datos a TRIA (y precio a
otros proveedores OSM-SF i.MX93).
