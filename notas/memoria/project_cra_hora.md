---
name: project-cra-hora
description: CRA, hora sin RTC en el W5 — de dónde sale la hora, marcas de hora fiable en la shmem, efecto en caducidades, support, certificados y logs; propuestas (guardar la hora cada hora, hora del navegador endurecida, RTC en el hardware definitivo)
metadata:
  type: project
---

**Estado (2026-10-21, sin empezar)**. Sale del hilo 1 ([[project-cra-credenciales]]). Toca a
las fases 3 y 5 de [[project-cra-roles]], al hilo 6 (certificados) y al 7 (logs).

**El W5 no tiene RTC** (usuario, 2026-10-21). Al arrancar, poky (`bootmisc.sh`) pone la hora
de `/etc/timestamp` (último apagado limpio o fecha de la imagen). Luego llega la buena por NTP
(`pshmem->sys.ntpSYNCed`, `zcrond/sched_task_sync.c`), por la red móvil (`netSYNCed`,
`wan_mob.c`) o por el navegador (`webSYNCed`). `zinit/source/init_ntpd.c` ya usa
`ntpSYNCed || netSYNCed` como "hora fiable".

- **Caducidad de contraseñas**: con el reloj atrasado se aplica tarde y con el adelantado
  obliga antes, pero nunca deja fuera a nadie (se pide cambiar, no se deniega). La fecha del
  último cambio (`users.@user[].changed`) solo se escribe con hora fiable: así lo hacen ya
  `noxpass` y la consola (fase 1); si no la hay, se completará al sincronizar (fase 3).
- **`support` (24 h)**: cuenta también por `CLOCK_BOOTTIME` y caduca con lo primero; tras un
  reinicio sin hora fiable queda bloqueada.
- **Que el reloj no retroceda entre arranques**: guardar la hora cada hora desde `zcrond` (al
  estilo de `fake-hwclock`), no solo al apagar.
- **Hora del navegador** (`index.html` → `webif/source/cgi-client-date.c`): funciona.
  `fun_strstr()` devuelve el carácter siguiente a la coincidencia, no el principio como
  `strstr()`. Solo actúa si en ese arranque no ha llegado otra hora. `MIN_DATE_VALUE` está en
  segundos y se compara con milisegundos, así que no filtra. Hoy la pone cualquier usuario
  autenticado. Propuesta (fase 3): nunca cuenta como hora fiable (los logs marcan "hora no
  fiable"); solo un `admin`; solo hacia delante respecto a la última guardada; al log con
  usuario, origen y salto (R.160); desactivable desde el `oem.xml` (desactivada para ENEL);
  NTP y la red móvil la corrigen al llegar.
- **Más serio**: validar certificados (R.189, R.193-195), la hora UTC de los logs (R.160) y las
  marcas de tiempo de datos firmados (R.192) necesitan hora fiable. Recomendación: RTC con
  batería o supercondensador en el hardware definitivo (U15), si se puede; si no, al análisis
  de riesgos (hilo 8).
