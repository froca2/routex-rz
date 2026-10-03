---
name: project-modem-qmi-registration
description: "Estado del modo QMI en el FG132: parametros de la llamada, contexto de attach y la SIM del cliente (Vodafone GDSP) que no registra"
metadata:
  node_type: memory
  type: project
---

**Llamada QMI (hecho y compilado el 2026-09-23):** `conf_qmi()` en `mdm_qmi.c` escribe tambien
`AUTH` e `IPTYPE` en `/etc/qmi/qmi_mdmN.conf`, y `worker_qmi.sh` los pasa a
`--wds-start-network`. Verificado contra las fuentes de libqmi 1.34.0 (la de la imagen):
`auth` solo admite **PAP|CHAP|BOTH|NONE** (de ahi que `WAN_CNF_AUTH_AUTO` vaya a `both`, no a
`auto`) e `ip-type` solo **4 o 6**, nunca dual: una sesion WDS lleva una familia, asi que
`V4V6` se pide como 4. El doble stack exigiria dos sesiones y el script solo parsea los
settings IPv4.

**APN de attach:** el modem **reescribe la tabla de contextos entera** cuando carga su
configuracion de operador (MBN), y eso pasa al **cambiar de SIM**, despues de nuestro
`AT+CGDCONT` en la ventana de `CFUN=0` → nuestro cid 1 se pierde en ese arranque (y solo en
ese: con el perfil ya cargado aguanta incluso un ciclo `CFUN=0/1`). Resuelto en `wan_mob.c` con
`apn_context_check()` (2026-09-24, **probado en placa: comportamiento esperado en los
dos caminos**): se llama a los 10 s de entrar en `STATE_NOREG` —usando `state_step`, que
`goto_state()` pone a 0 en cada estado, no hace falta campo nuevo— y tambien en
`STATE_NOWAN` antes de `mdm_wan_start()` **solo en modo PPP**. Ese segundo sitio hace falta
porque si el registro llega antes de los 10 s se sale de NOREG sin comprobar nada, y PPP
marca con `ATD*99***<cid>#`, o sea con el contexto tal cual este en el modem; en QMI da igual
porque la APN viaja en la llamada `qmicli`.
**Actualizado el 2026-10-03:** el usuario lo ha rehecho: `apn_reg_context_check()` cada 10 s
mientras se está en `STATE_NOREG` (para todos los módems) y, para PPP, dentro de
`mdm_ppp_start()`; la llamada en `STATE_NOWAN` ya no existe.

**SIM del cliente que no registra (aparcado el 2026-09-24):** IMSI 901280027191726 = **Vodafone GDSP**,
APN `iot.tgel.es`. Acampa en celdas de 214-01 (Vodafone ES) con `+CEREG: 3,2` eterno y **sin
una sola URC de denegacion**: nadie la rechaza, el modem descarta la red. **La misma SIM
registra sin problema en otros equipos del laboratorio (2026-09-23) y otras SIM del cliente
registran bien en este equipo (2026-09-24)**, asi que no es la suscripcion ni nuestra
configuracion: es un problema particular de esa SIM con este modulo. **Se aparca**: el 2026-09-25 se
pidio **asistencia tecnica al fabricante del modem** y se retomara con su respuesta.

Descartado ya: el APN de attach (con cid 1 correcto sigue igual), el roaming
(`Roaming preference` sale `(null)` = 0x00, campo CDMA sin uso en 3GPP; `Registration
restriction: unrestricted`), y la lista de PLMN prohibidas (el propio codigo borra EF_FPLMN
cada 180 s en `wan_mob.c`). `AT+CEMODE=0` (data centric) se acepta pero no cambia nada —
faltaba comprobar con `--nas-get-system-selection-preference` si `Usage preference` pasa de
`voice-centric` a `data-centric`, que quiza necesite `AT+CFUN=1,1`.

Por donde seguir cuando se retome: **comparar la configuracion del FG132 con la del modulo
del equipo que si registra esa SIM**, empezando por bandas y `Mode preference` (aqui solo
`lte, 5gnr`). Sin ejecutar aun: `qmicli --nas-network-scan` (da `forbidden/home/roaming` por PLMN),
`--nas-get-serving-system`, `at+cops=1,2,"21401"` y `at+ceer`.

**Why:** se han quemado varias vueltas persiguiendo el APN de attach y el roaming; ninguna
era la causa. Ver [[project-modem-urc]] y [[project-wanvisor-source-of-truth]].
