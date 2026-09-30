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

**How to apply:** contrastar con hardware antes de proponer diffs. Ver
[[project-modem-urc]] y [[project-modem-qmi-registration]].
