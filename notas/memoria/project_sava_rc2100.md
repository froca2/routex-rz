---
name: project-sava-rc2100
description: "SAVA-RC2100 (UTA Wireless) en wanvisor — APARCADO 2026-09-28 porque CGDCONT/CGAUTH exigen +CPIN: READY; comandos AT equivalentes, PIDs USB y dónde están los manuales"
metadata:
  type: project
---

**APARCADO (2026-09-28).** En pruebas, el módem rechaza `AT+CGDCONT` y `AT+CGAUTH` sin SIM
insertada y `+CPIN: READY`; UTA confirma que es intencionado ("para cumplir 3GPP"). Es el
único módem así y obligaría a cambiar bastante la máquina de estados de wanvisor; no hay
tiempo. Retomar solo si el usuario lo pide, y empezar por ese cambio de máquina de estados
(configurar el contexto tras `CPIN READY`). Lo ya empezado en `mdm_models.c` y la tabla de
funciones sin despachar para UTAW están en `notas/pendiente.md`.

Juego AT estilo SIMCom (plataforma SDX35), VID `3910`:
- PID `9074` = PPP: `ttyUSB0` DIAG, `1` NMEA, `2` AT, `3` MODEM. Otros: `9071`/`9081` RmNet
  (`qmi_wwan_uta` fuera de árbol, pedir a UTA), `907B` RNDIS, `9078` ECM. Cambio con
  `AT+CUSBCFG=usbid,3910,<pid>`. Sin MBIM.
- RAT: `AT+CNMP` 2/38/71 (+ `AT+CSYSSEL="nr5g_disable"`). Celda: `AT+CPSI?` (orden RSRP/RSRQ
  distinto en LTE y NR). ICCID: `AT+CICCID` → `+ICCID:`. SIM: `AT+UIMHOTSWAPON/LEVEL`
  (reset), `AT+SMSIMCFG`. SMS largo: `AT+CMGSEX`. URC: `AT+CATR`.
- Sin comando documentado para IMS ni roaming.
- `AT+CGAUTH` según el manual: `<cid>,<auth_type>,<passwd>,<user>` (passwd antes que user) —
  verificar en hardware.

Manuales en luna, `/nox/yocto-routex-rz6/`:
`SAVA-RC2 Series_AT Commands Manual_(UTD-04022501) (1).pdf` (311 pág.) y
`SAVA-RC2 Series_Linux USB_User Guide_(UTD-04022502)_R02.pdf` (25 pág.). Ni luna ni Windows
tienen `pdftotext`; se extrajo texto con pypdf (`pip --target /tmp/pdfx`), que puede haber
desaparecido.

**Estado del código al aparcarlo (2026-09-28)**: en `wanvisor/source/mdm_models.c`,
`utaw_rc2_ppp()` (fabricante `UTA Wireless`/`MDM_MANU_UTAW`, modelo `SAVA-RC2100`/
`MDM_UTAW_RC2_PPP`, 5G y 4G sí, 3G y 2G no; `ttyUSB1` GNSS, `ttyUSB2` AT, `ttyUSB3` PDP;
`tty_qmi = NULL`, `data_mode = WAN_DATA_PPP`, `ifname = ppp0`; cids 1..15,
`cid_reg = cid_ppp = 1`), detectado por USB `3910:9074` en `identify_modem_model()`. Queda
`KIMO-ToDo: averiguar los tty del segundo modem SAVA-RC2100` (con `id != 0` devuelve -1).
Las funciones que despachan por fabricante solo conocen Quectel y Fibocom, así que el SAVA
cae en el `default`:

| Función | Fichero | Qué hace hoy con UTAW |
|---|---|---|
| `mdm_setne_gen` (RAT) | `mdm_cmds_device.c` | aviso + `-1` |
| `mdm_setne_ims_disable` | `mdm_cmds_device.c` | aviso + `-1` |
| `mdm_setne_roaming` | `mdm_cmds_device.c` | aviso + `0` |
| `mdm_get_net_cell_info` | `mdm_cmds_net.c` | aviso + `-1` |
| `mdm_get_sim_iccid` | `mdm_cmds_sim.c` | rama `_other` genérica |
| `mdm_setne_sim_detection_mode` | `mdm_cmds_sim.c` | `-1` (solo Quectel) |
| `mdm_setne_dual_sim_switch` | `mdm_cmds_sim.c` | `-1` (solo Fibocom) |
| `mdm_send_sms_segment` | `mdm_cmds_sms.c` | `-1` (solo Quectel) |
| `mdm_setne_context` | `mdm_cmds_context.c` | genérica: `AT+CGDCONT` + `AT+CGAUTH` |

**How to apply:** contrastar con hardware antes de proponer diffs. Ver
[[project-modem-urc]] y [[project-modem-qmi-registration]].
