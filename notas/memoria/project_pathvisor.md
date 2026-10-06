---
name: project-pathvisor
description: pathvisor — demonio nuevo de vigilancia de caminos (R.74), hasta 8 monitores; sustituye a vpnvisor; fases 0-3; fase 0 en curso (XFRM_INTERFACE hecho, GRE a staticd en rama)
metadata:
  type: project
---

Requisito R.74: monitor de túnel/interfaz (disponibilidad y latencia extremo a extremo) con
acciones por umbral, p.ej. cambiar el tráfico de camino. Diseño acordado en la sesión
«Acceso a Luna» (2026-10-05) y confirmado por el usuario el 2026-10-06.

**Decisiones del usuario**
- `vpnvisor` se **descarta** (no está en `APPS_ALL`: en el RZ ni se compila; su IKEv2 iba
  por `stroke` y su DMVPN no funciona aquí). Se hace un demonio nuevo: **`pathvisor`**.
- Hasta **8 monitores** (tamaño de la memoria compartida).
- **Sin conmutación de SIM.**
- El keepalive de wanvisor (`mdm_keep.c`, recupera el enlace móvil) **se queda en
  wanvisor**; pathvisor puede consultar `wani_wan_is_up()` para no sondear por una WAN caída.
- Las rutas de GRE (y luego de IPsec) pasan a **staticd**.
- IPsec pasa a **rutado por interfaz con interfaces XFRM** (`ipsecN`, `if_id`), no VTI.

**Diseño**
- Sondas en UCI, una sección `monitor` por camino: `method` (`icmp` | `tcp` | `bfd`),
  `target`, `iface` opcional, `interval`, `timeout`, `down_count`, `up_count`, y en fase 2
  `rtt_max` / `loss_max`. `icmp` y `tcp` con la librería `keep` de zlib (IPv4/IPv6, salida
  por interfaz, histéresis; hoy no mide RTT, `KEEP_RTT_MAX` ya existe en `keep.h`). `bfd`
  lo hace FRR (`bfdd` + `bfd` en la ruta); pathvisor solo lee el estado.
- Las acciones van en el objeto vigilado, que nombra al monitor: estática
  (`option monitor 'x'`) → retirar/reponer la ruta en staticd con `vtysh` (no se guarda en
  disco: `frr.conf` es generado), entra la de respaldo con más distancia; túnel IPsec →
  reinicio (`swanctl --terminate` + `--initiate`) y, con interfaces XFRM, también cambio de
  camino por rutas.
- Estado en memoria compartida (arriba/abajo, RTT, pérdida, último cambio) para consola,
  webif y SNMP (R.59); cambios a syslog.

**Fases**
- **0**: arreglos de `netmng/ipsec.c` (rama `ipsec-netmng` de Nacho, ver [[project-ipsec]]);
  `CONFIG_XFRM_INTERFACE=m` en `meta-noxium/.../routex_defconfig` (**hecho** 2026-10-06,
  imagen reconstruida); rutas de GRE a staticd (rama **`gre-staticd`**, `a65fde4`, compila,
  **sin probar en placa**); `ipsec.c` a interfaces XFRM y sus rutas a staticd (pendiente,
  después de Nacho).
- **1**: pathvisor con `icmp`/`tcp`, acciones sobre estáticas y reinicio de IPsec, UCI,
  consola, estado en shmem.
- **2**: umbrales de RTT y pérdida (ampliar `keep`).
- **3**: `bfd` vía FRR y webif.

**Rama `gre-staticd`**: `gre_frr_routes()` en `gre.c` escribe `ip route RED tun_greN` en
`frr.conf` (ruta por interfaz: staticd la instala cuando aparece el túnel); 
`gre_service_start()` regenera `frr.conf` (la webif aplica GRE con `bridge restart`, la
consola con `gre restart`), también con GRE deshabilitado. Las rutas GRE no dependen de la
LAN. Coste: cada `bridge start` (evento de WAN) valida `frr.conf` con `vtysh -C`. Prueba en
placa: ruta `proto static` en `ip route`, cae y vuelve con `ip link set tun_gre0 down/up`,
desaparece al deshabilitar GRE. Ver [[project-frr-routing]].
