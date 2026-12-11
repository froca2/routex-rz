---
name: project-ravb-tx-timeout
description: Ethernet caída una vez en el arranque (2026-12, W5 con bundle dev 0.1.13, kernel CIP 6.12.112-cip33) — NETDEV WATCHDOG en ravb eth0, reset, sfp0 rebota y page_pool atascado; no reproducido; qué recoger si vuelve
metadata:
  type: project
---

Visto por el usuario en uno de los arranques de la prueba de la fase 4 del hilo 6 (entre el
2026-12-09 y el 2026-12-11), W5 con el bundle dev 0.1.13 y el kernel CIP `6.12.112-cip33`
([[project-cra-kernel]]). La Ethernet no funcionaba; al reiniciar volvió y **no se ha vuelto a
reproducir**. Apuntado para investigarlo si se repite; nada hecho.

Montaje de entonces: `sfp0` a otro W5 (WAN), `lan3` a un PC, `eth0` (ravb, RGMII a 100 Mbit/s)
como conducto DSA del LAN9646 (`ksz-switch spi0.0`).

`dmesg` (resumen):
- Arranque normal hasta ~10 s: `eth0` up 100/Full, `lan0..3` y `sfp0` configurados, `sfp0` up
  1G, `lan3` up 1G.
- `665.22`: `ravb 11c20000.ethernet eth0: NETDEV WATCHDOG: CPU: 0: transmit queue 0 timed out
  5856 ms` y `transmit timed out, status 00000000, resetting...`.
- `666.12`: `sfp0: Link is Down`; `673.23` up, `673.74` down, `673.74` up otra vez (solo
  `sfp0` rebota, las `lanN` no).
- Desde `725` cada 60 s: `page_pool_release_retry() stalled pool shutdown: id 2, 1 inflight`
  (una página del pool de RX de ravb que no vuelve tras el reset; síntoma del reset, no causa).

Hipótesis (sin comprobar): la cola TX de ravb se queda parada (falta una interrupción o el
DMA se atasca) y el reset de ravb no la recupera del todo. Que `sfp0` rebote justo después
puede ser coincidencia o efecto de la WAN (netmng/wanvisor relanzando al perder tráfico).

**Si vuelve a pasar, antes de reiniciar** recoger: `dmesg` completo, `ethtool -S eth0`,
`ip -s link show eth0`, `grep -i eth /proc/interrupts` (dos veces, para ver si suben),
`ethtool -S lan3` y `ethtool -S sfp0`, `logread | tail -n 100`, uptime y qué tráfico había.
Probar después `ip link set eth0 down; ip link set eth0 up` para ver si se recupera sin
reiniciar. Buscar en el changelog de 6.12 estable/CIP arreglos de `ravb` por TX timeout.
