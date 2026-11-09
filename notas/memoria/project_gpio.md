---
name: project-gpio
description: "gpinn mínimo (sin mirar el HW): en el W5 un solo flanco, debounce 0 y polling del otro; gpinn_reset_lreq_event; un lreq por gpiochip y proceso → un lector que reparte; probado en placa 2026-11-09"
metadata:
  type: project
---

**Probado en placa el 2026-11-09 y funciona.** Rama `gpinn-simple` de
`froca2/routex-rz-apps` (`90f8f4d`, `a760976`), pendiente de PR y fusión. El usuario añadió
a mano en zcrond la eliminación de la consola serie (pulso breve del botón), que el W5 no
tiene. Mantenimiento de la base: no corresponde a un R.xx.

**Problema.** Las GPIO con interrupción no acababan de funcionar. La librería intentaba
emular en el RZ/G2UL lo que el hardware no tiene (ambos flancos alternando el flanco a mano
con `line_arm_edge`, confirmación con `sleep_ms` dentro de la librería) según
`GPINN_HW_EDGE_BOTH`.

**Decisión del usuario: librería mínima, la gestión en las apps.**
- gpinn pide al kernel lo que pide la app y supone que el hardware lo soporta:
  `PINN_INT_BOTH` = los dos flancos, `debounce_ms` (antes `confirm_ms`) = atributo
  `GPIO_V2_LINE_ATTR_ID_DEBOUNCE` del kernel. Fuera `GPINN_HW_EDGE_BOTH`, `line_arm_edge.c`
  y `arm_toggle_lines()`. `PLATFORM_CFLAGS` (`-DSDK_RZG2UL`/`-DSDK_IMX287`) de `xom.mk` ya no
  lo usa nadie.
- `gpinn_read_lreq_event` solo traduce el evento a `gpinn_id` + `val` + `timestamp`; **no
  actualiza el valor del gpinn**: lo hace quien lo llama si lo necesita (`gpinn_get`).
- `gpinn_reset_lreq_event (lreq)` nueva: vacía la cola sin procesarla (`poll` a 0 antes de
  cada `read`, el fd es bloqueante). Borra los eventos de **todas** las líneas del lreq.
- En las apps se evita `PINN_INT_BOTH` (queda solo en zio, que el W5 no tiene): un flanco,
  normalmente el de subida, y el otro por polling.

**Por qué en el W5 hay que usar un solo flanco y debounce 0.** El TINT del IRQC del RZ/G2UL
no admite `IRQ_TYPE_EDGE_BOTH` (EINVAL), y si el pinctrl no tiene debounce, el de software
de `gpiolib-cdev` pide los dos flancos. Cualquiera de las dos cosas hace fallar **la petición
entera del gpiochip** de ese proceso (todas sus líneas ED), con
`GPIO_GET_LINE_IOCTL failed: 22`.

**Un lreq por gpiochip y proceso.** Todas las ED de un proceso en el mismo gpiochip
comparten lreq y fd. Si dos módulos leen cada uno "su" evento del mismo fd, uno tira el
evento del otro o se bloquea en un `read` sin eventos. Hay que leer una vez y repartir por
`e.gpinn_id` (así quedó zcrond con `gpio_events_pro()`).

**Líneas del W5** (`files/source/files/hw4_pinn`, todas en gpiochip0): sim1 97, sim2 106,
power_fail 144 (inv), button 145 (inv), wdi 91 y leds 107/108 (salidas).

**Cómo lo usa cada app:**
- **wanvisor**: SIM con `PINN_INT_RISING` (inserción) y debounce 0. Al llegar un evento,
  `gpinn_reset_lreq_event` (se lleva los rebotes) y se adelanta `sims_pro` para que mire el
  pin 1 s después (`SIMS_PIN_CONFIRM_SEC`); la extracción la ve el polling de 10 s. Arreglado
  de paso: el fd de SIM2 usaba el lreq de SIM1.
- **zcrond**: botón con subida y debounce 0; los rebotes durante la pulsación se ignoran y la
  suelta se mide por polling cada 100 ms. power_fail con subida, debounce 0 y comprobación
  con `gpinn_get` como antes.
- **zio**: sigue con `PINN_INT_BOTH` y `ED_CONFIRM_MS`; si algún RZ tiene entradas
  digitales, habrá que pasarlo al mismo esquema.

Relacionado: [[project-modem-power]] (líneas de salida que no pueden ir por el char device).
