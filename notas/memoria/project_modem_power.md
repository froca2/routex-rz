---
name: project-modem-power
description: "Módems encendidos entre reinicios de wanvisor: power/powerkey como gpio-leds del DT, CFUN=0 al salir, apagado solo por stopping, wan.power_off o fallo; reset fuera de wanvisor"
metadata:
  type: project
---

**Probado en placa el 2026-10-19 y funciona.** Rama `wanvisor-mdm-on` de
`froca2/routex-rz-apps` (4 commits sobre `6c9d88d`), PR sin abrir. El cambio del DT está
aplicado en `meta-noxium` (`routex-w5.dtsi`, nodo `modem-power`) **sin commit**.

**Problema.** Al reiniciar wanvisor, el módem siempre aparecía apagado y había que esperar a
que arrancara. Causa: `rzg2l_gpio_free()` (`drivers/pinctrl/renesas/pinctrl-rzg2l.c`) pone
como **entrada** toda línea que se libera. Al salir wanvisor, `FULL_CARD_POWER_OFF#` queda al
aire y el M.2 se apaga. Por eso dejar el módem a `CFUN=0` no servía de nada solo.

**Solución:**
- **DT:** `mdm1_pwr` (P14_1, línea 113), `mdm1_pkey` (P14_2, 114), `mdm2_pwr` (P11_2, 90) y
  `mdm2_pkey` (P13_1, 105) pasan a nodos `gpio-leds` con `default-state = "off"`. El kernel
  es dueño de las líneas, así que no se sueltan al salir wanvisor. En el shutdown del kernel
  gpio-leds las vuelve a poner a 0. P11_2 es también el `sd1_pwr_en` del hog comentado: no
  activarlo.
- **wanvisor:** maneja las líneas con `mdm_line_set()`/`mdm_line_get()` sobre
  `/sys/class/leds/<nombre>/brightness`. En `hw4_pinn`, `mdm*_pwr`/`mdm*_pkey` quedan como
  `dummy-out`.
- **Al salir:** siempre `CFUN=0`. Solo apaga el módem en tres casos:
  - `pshmem->sys.stopping`, que ya ponen `sys_reboot()`, `sys_halt()` y `sys_halt_no_save()`;
  - `pshmem->wan.power_off`, que pone zcrond antes del `SIGTERM` del reset de radio;
  - fallo propio: `state_fail` o fallo de tty.
- **Al arrancar:**
  - Si `power` (y en M.2 también `pkey`) leen 1 y `mdm_model_find()` encuentra el módem, se
    salta la secuencia de encendido y la espera de 4 s.
  - Si queda un `wan.power_off` pendiente (wanvisor murió sin atenderlo), apaga los módems
    antes de nada.
  - El escalonado de `mdm2` en el primer arranque se mantiene porque la máquina de estados es
    secuencial.
- **Reset (decisión del usuario, 2026-10-19):** wanvisor ya no gestiona la señal de reset de
  los módems; solo la desactivaba. Si la señal existe, la levanta el kernel en el arranque
  (DT). En routex-w5 no existe y el HW hace un pull-up. Con los tty descolocados se sale por
  `state_fail`, que apaga los módems.

**Cuidado:**
- Cambia la shmem: instalar todas las apps juntas.
- wanvisor necesita el dtb con `modem-power`. Sin él, las líneas no existen y no enciende los
  módems.
- En otra placa sin esos nodos tampoco funcionaría: añadirle los nodos o que wanvisor vuelva
  a gpinn cuando falten.
- En el apagado no hay script K para zinit ni para wanvisor. `sendsigs` manda TERM a todos,
  espera 5 s y luego KILL. wanvisor no atiende señales en mitad del encendido (`sleep_ms`). Si
  no llega a tiempo, el corte final lo hace gpio-leds.
- En un corte de tensión (`power_fail`) se hace igual `CFUN=0` antes de cortar. No se ha
  medido si da tiempo.

Relacionado: [[project-rg255c]] (encendido M.2 por nivel).
