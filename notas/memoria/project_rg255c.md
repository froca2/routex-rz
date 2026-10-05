---
name: project-rg255c
description: "Quectel RG255C-GL (M.2, 2c7c:0316, QMI) funcionando: encendido por nivel, kernel con qmi_wwan de serie, puertos, comandos AT probados, 5G SA RedCap"
metadata:
  type: project
---

**Funcionando desde el 2026-10-03** (registra, conecta por QMI, conmutación de SIM rápida).
Estado de wanvisor, lo que queda por revisar y las propuestas sin decidir en
`notas/pendiente.md`. El encendido por nivel quedó resuelto
por placa, no por modelo: campo `mdm_m2` en `sysi_hw_str` → `pmdm->m2` en wanvisor
(2026-10-02), porque en routex-w5 los tres módems (SAVA, RG255C, FG132) son M.2.

**Es un M.2, no el LGA.** Se enciende y apaga con `FULL_CARD_POWER_OFF#` (pin 6) **por
nivel**: alto = encendido, bajo o al aire = apagado. No tiene PWRKEY. `RESET#` no está
cableado al conector en nuestra placa (pull-up interno del módulo). Con el pulso de 500 ms de
wanvisor el módulo arranca, pero con la línea vuelta a bajo **se apaga solo a los ~69 s de
enumerar** (84 s tras el pulso), siempre igual, también con `AT+CFUN=4`. Con la línea fija en
alto aguanta (probado más de 5 min). Hay dos Hardware Design en luna: el de la serie (LGA,
habla de PWRKEY) **no aplica**; el bueno es `Quectel_RG255C-GL_M.2_Hardware_Design_V1.0.pdf`.

**Pines en la placa (RZ/G2UL, `/usr/local/files/hw4_pinn`):** `mdm1_pwr` = línea 113 (P14_1),
`mdm1_pkey` = línea 114 (P14_2) → `FULL_CARD_POWER_OFF#`, `mdm1_reset` = `dummy-out`.
`hw3_pinn` tiene todo en `dummy`: no es el de este equipo.

**Kernel (meta-noxium, `0009-Add-support-Quectel-RG255C-GL.patch`, commits `4a22f40` y
`2efc822`):** `qmi_wwan.c` con `QMI_QUIRK_SET_DTR(0x2c7c, 0x0316, 3)` y `option.c` con las
interfaces `ff/ff/30`, `ff/ff/40` y `ff/00/00`. **No** se usa el `qmi_wwan_q.c` de Quectel:
fuerza QMAP en este PID y deja el carrier caído hasta que alguien escribe en `link_state`
(lo hace `quectel-CM`), lo que no encaja con `worker_qmi.sh`; además se pisaba con
`qmi_wwan` en los PID del EC25/EC21. Resultado: `ttyUSB0` DIAG, `ttyUSB1` GNSS, `ttyUSB2` AT,
interfaz 3 → `wwan0` + `/dev/cdc-wdm0`. `AT+QCFG="usbnet"` ya viene a 0 (RmNet).

**Comandos AT (firmware `RG255CGLABR01A05M4G`), probados en placa:**
- `ERROR`: `AT+CREG` (no existe, ni `=?`), `AT+CAVIMS?`, `AT+CGAUTH?`.
- `AT+CEREG` y `AT+C5GREG` solo admiten `<n>` 0-2 (wanvisor usa 3).
- Funcionan aunque el manual no los cite: `AT+CSQ`, `AT+QCCID`, `AT+QCFG="ims"`,
  `AT+QMBNCFG="AutoSel"`, `AT+CCLK?`.
- Equivalentes a los del EC25: RAT → `AT+QNWPREFCFG="mode_pref",AUTO|LTE|NR5G` (sin comillas,
  guarda en NVM); roaming → `AT+QNWCFG="data_roaming",n` con **0 = activado, 1 = desactivado**;
  ICCID también con `AT+ICCID`; IMS sin comando documentado (`ue_usage_setting` 0/1 voz/datos).
- `AT+QENG="servingcell"` en LTE tiene el mismo orden de campos que el EC25 (`srxlev` llega
  como `-`), **pero el `<SINR>` va escalado**: dB = X × 2 − 20 (el EC2x lo da ya en dB). La
  línea NR5G-SA es distinta (`duplex,MCC,MNC,cellID,PCID,TAC,ARFCN,band,bw,RSRP,RSRQ,SINR,
  scs,srxlev`, valores ya en dBm/dB) y aún no se ha visto en real.
- Cobertura: `AT+QCSQ` → `"LTE",rssi,rsrp,sinr,rsrq` o `"NR5G",rsrp,sinr,rsrq`.
- Diagnóstico de NR: `AT+QSCAN=2,1` (celdas NR con TAC = SA), `AT+QSCAN=2,2` (incluye las sin
  TAC = NSA), `AT+QNWCFG="nr5g_cell_type"` (1 = celda RedCap). No hay `rat_acq_order`.

**5G (hilo "Registro en 5G", 2026-10-03/04).** Es **RedCap**: solo NR5G SA y LTE, **sin
NSA**, 1T2R. Busca primero celdas RedCap y veta las demás `redcap_search_timer` segundos (61
de fábrica) antes de aceptarlas. En la PR #1 de `froca2/routex-rz-apps` (rama
`registro-5g`, fusionada en `2dbf92f`):
- AcT 10–13 de 27.007 en `wani.h`: el 10 era `RAT_TETRA` y es `RAT_EUTRAN_5GC` (4G);
  `RAT_NG_RAN` (12) y `RAT_EUTRAN_NR_DC` (13) cuentan como 5G.
- `parse_cell_info_quectel_nr5g_sa()` en `mdm_cmds_net.c` (antes estando en 5G se borraba la
  info de celda); quita el espacio que el manual pone delante de `"NR5G-SA"`.
- `wani_net_str`: `lac` a `uint32_t` y `cid` a `uint64_t` (TAC de 3 bytes, cell ID de 36 bits).
  **Cambia la shmem: instalar todas las apps juntas.**
- `mdm_setne_redcap_search_timer()` pone 10 s (lo que recomienda Quectel en red real) desde
  `sims_set_functional_parameters()`; se guarda en el módem y vale tras reiniciarlo.
- SINR de LTE convertido solo para el RG255C. Probado en LTE por el usuario.

**Sin probar** por falta de cobertura: la línea NR5G-SA real, los AcT 10–13 y el efecto del
temporizador. En el laboratorio (2026-10-03) con Orange: `COPS=?` da 21403 con AcT 12 (hay SA),
pero `QSCAN=2,1` solo ve una celda n78 de Movistar con RSRP −111 y **`srxlev` −24** (no apta)
y ninguna NSA: se queda en LTE por cobertura, no por software. Antes de culpar a wanvisor,
mirar `srxlev` y que las antenas cubran 3,3–3,8 GHz y estén las dos conectadas.

**Manuales** en luna, `/nox/yocto-routex-rz6/`: AT Commands V1.1, Network Registration and
Dial-up V1.0, Linux USB Driver V3.4 y los dos Hardware Design. Texto extraído con pypdf
(`PYTHONPATH=/tmp/pdfx python3`), que puede desaparecer de `/tmp`.

**Pruebas en el equipo:** `ssh -i ~/root-key root@192.168.12.1` desde FOX-PC-05 (clave en
`C:\Users\froca\root-key`). Cada imagen nueva cambia la clave de host de dropbear. El
wanvisor de prueba (`POWERON_ONLY`) se queda en `pause()` e **ignora `SIGTERM`**: para
reiniciarlo, `kill -9` y luego `/etc/init.d/wanvisor start`; si no, el nuevo sale con
`EBUSY` en los GPIO. Ojo al escribir en `/dev/ttyUSBx` desde un script: si el nodo no
existe se crea un fichero normal que tapa el dispositivo.

**Estado en wanvisor (2026-10-02/03, en `main`):** con `pmdm->m2`, `modem_pwrkey_on/off()`
ponen la línea en `PINN_ON`/`PINN_OFF` en vez de pulsar; `state_powering_up()` alimenta,
llama siempre a `modem_pwrkey_on()` y busca el modelo hasta 15 veces cada 5 s.
`quectel_rg255c_gl()` con `MDM_MANU_QUECTEL`/`MDM_QUECTEL_RG255C_GL` (`include/wani.h`),
despacho propio de roaming y modo de red en `mdm_cmds_device.c`. APN de registro:
`state_noreg()` llama a `apn_reg_context_check()` cada `NOREG_CONTEXT_SEC` (10 s) para todos
los módems (sustituye a `mbn_check_sec`); la comprobación de PPP pasó a `mdm_ppp_start()`.
`CREG` solo si `has2G`; `CREG`/`CEREG`/`C5GREG` en modo 2; `+C5GREG:` en `mdm_drv_flush()`.
5G SA (PR #1): AcT 10–13, celda NR5G-SA en `AT+QENG`, `lac`/`cid` más anchos en la shmem,
`redcap_search_timer` a 10 s, SINR de LTE escalado.

**Propuestas sin decidir (2026-10-02)**, si se prueba una placa sin M.2 o se ve un apagado del
módem al reiniciar wanvisor: (1) en placas sin M.2, pulsar solo si el módem está apagado
(`if (pmdm->m2 || mdm_model_find (pmdm) != 0) modem_pwrkey_on (pmdm);`); (2) pedir
`mdm1_pkey`/`mdm2_pkey` en `gpio_init()` con `mob->mdm[i].m2 ? PINN_IVAL1 : PINN_IVAL0`.
**Sin revisar en su despacho**: IMS, ICCID, `QMBNCFG`, SMS largo (no hay `AT+QCMGS`),
`AT+CGAUTH` (no existe; en QMI va en `qmicli`) y `AT+QUIMSLOT`.

**Why:** se perdió media sesión buscando un PWRKEY que no existe por leer el Hardware Design
equivocado. **How to apply:** antes de tocar encendido o puertos, partir de esta nota. Ver
[[project-modem-qmi-registration]] y [[project-sava-rc2100]].
