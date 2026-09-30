---
name: project-modem-urc
description: URC del módem colándose en respuestas AT (parser_cr3) — mitigado desactivándolas alrededor de los comandos vulnerables; el rediseño del parser queda aparcado
metadata:
  type: project
---

`parser_cr3` (`wanvisor/source/mdm_com.c`) no busca la respuesta: se queda con **el texto
entre el 2º y el 3er `\r`**. Si una URC (`+CREG:`, `+CEREG:`, `+CMTI:`) llega entre el eco y
la respuesta, se devuelve la URC como si fuera el resultado. Aparte, `mdm_drv_rx()` no mira
las URC —solo lo hace `mdm_drv_flush()`—, así que una URC recibida durante un comando **se
pierde** y no activa `reg_event` ni `smsi_event`.

**Mitigación del usuario (2026-09-23, se da por resuelto "por el momento"):**
`mdm_unset_urc()` (`AT+CREG=0`, `AT+CEREG=0`) antes de identificar el módem
(`wan_mob.c:783`) y antes de programar la SIM (`mdm_sims.c:458`); `mdm_set_urc()`
(`CREG=2`, `CEREG=2`) al terminar (`mdm_sims.c:495`). Cierra la ventana alrededor de
`AT+GMR`, `AT+CGSN` y `AT+CIMI`, que eran los vulnerables.

**Resquicio que queda:** `AT+CSQ` (`mdm_cmds_net.c:103`) también usa `MDM_FLAG_PARCR3` y se
ejecuta periódicamente **con las URC activas**; una `+CREG:` inoportuna daría una medida de
cobertura absurda (se corrige sola en la siguiente).

**Why:** el IMSI (`AT+CIMI`) es de donde sale el PLMN que elige la APN, así que no era solo
cosmético. La propuesta completa (sacar `urc_events()` a un sitio común y sustituir
`parser_cr3` por una selección por líneas que descarte eco, líneas vacías, código de
resultado y URC) sigue sobre la mesa si el resquicio molesta.
