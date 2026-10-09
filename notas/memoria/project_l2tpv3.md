---
name: project-l2tpv3
description: L2TPv3 (R.50) — BORRADOR de diseño 2026-10-09, pendiente de revisión del usuario; seudocables Ethernet estáticos con ip l2tp (sin protocolo de control), puenteados a un segmento local; el kernel ya lo soporta
metadata:
  type: project
---

**Estado: borrador para revisar, sin rama.** Requisito R.50: L2TPv3, encapsulado de
tráfico de nivel 2 sobre IP.

## Lo que hay hoy (apps `5cc553c`, imagen en placa)

- Kernel: `L2TP=m`, `L2TP_V3=y`, `L2TP_IP=m` (sobre IP, protocolo 115, también IPv6),
  `L2TP_ETH=m` (seudointerfaz Ethernet), `BRIDGE=y` con filtrado de VLAN. `ip l2tp` en la
  imagen (iproute2 6.7). **No hace falta tocar Yocto.**
- Apps: nada de L2TP. Lo más parecido es GRE (`netmng/gre.c`, paquete `gre`), que es de
  nivel 3: túneles anónimos `tun_greN` con rutas en staticd, creados en `bridge start`
  (al subir la WAN), con consola (`mod_gre.c`) y web (VPN > GRE).
- Red: LAN `lanN` (sin switch) o `br0` (modo switch), VLAN sobre LAN/br (`lan0.N`).

## Modelo propuesto

**L2TPv3 estático** (lo que en Cisco es `l2tp-class` con `manual`): túnel y sesión creados
con `ip l2tp` por netlink, sin protocolo de control (RFC 3931 con control necesitaría un
demonio que no hay en Linux; los equipos industriales y de operador suelen admitir el
modo manual). Un túnel = una sesión = un seudocable Ethernet (`l2tpeth`), que se mete en
un puente con el segmento local:

```
 equipo LAN ── lanN | br0 | lan0.N ──┐
                                     puente ── l2_<nombre> (l2tpeth) ══ L2TPv3 ══ WAN ══ otro extremo
```

- **Encapsulado**: `udp` (puertos configurables, 1701 por defecto; pasa NAT) o `ip`
  (protocolo 115, menos cabecera, no pasa NAT). IPv4 o IPv6.
- **Identificadores**: `tunnel_id`/`peer_tunnel_id` y `session_id`/`peer_session_id`
  (1..2^32-1), y cookie opcional de 4 u 8 bytes en cada sentido (hex), como pide RFC 3931.
- **Direcciones**: `remote` obligatoria; `local` vacía = la dirección de la WAN, y el
  túnel se rehace al subir la WAN (como GRE, en `bridge start`), porque en móvil cambia.
- **Cortafuegos**: abrir en INPUT lo que llega del otro extremo (UDP al puerto local o
  protocolo 115) solo desde `remote`.
- **MTU**: el seudocable lleva tramas de 1514 bytes; con 1500 en la WAN el paquete exterior
  no cabe. Por defecto se deja la `l2tpeth` a 1500 y el exterior se fragmenta (transparente
  para los equipos); opción `mtu` para bajarla si el otro extremo no reensambla.
- **Cifrado**: L2TPv3 no cifra. Para protegerlo, IPsec en modo transporte entre los dos
  extremos (como "GRE sobre IPsec", que ya admite `transport_mode`), con selectores para
  UDP 1701 o protocolo 115: fase 2 si se pide.
- **Estado**: `ip l2tp show tunnel/session` y contadores de la `l2tpeth`; con monitor de
  pathvisor opcional sobre una IP del otro lado, solo para estado (no hay rutas que quitar).
- **Límites**: hasta 4 seudocables.

## UCI (paquete `l2tp`)

```
config l2tp 'setting'
	option enable 'off'

config tunnel 'sede1'            # nombre ≤ 12 (dispositivo l2_<nombre>)
	option enable 'on'
	option attach 'lan1'           # lo que se une al seudocable (ver pregunta 1)
	option remote '203.0.113.10'
	option local ''                # vacío = IP de la WAN
	option encap 'udp'             # udp | ip
	option sport '1701'
	option dport '1701'
	option tunnel_id '100'
	option peer_tunnel_id '200'
	option session_id '1'
	option peer_session_id '1'
	option cookie ''               # 8 o 16 dígitos hex
	option peer_cookie ''
	option mtu ''                  # vacío = 1500
```

## Dónde va el código

- `netmng/source/l2tp.c` (nuevo): `netmng l2tp start|stop|restart|status`; crea túnel,
  sesión, puente y miembros; se llama desde `bridge start` (WAN arriba) como GRE e IPsec.
- `firewall.c`: reglas INPUT por túnel.
- Consola `mod_l2tp.c` (`l2tp` en el menú raíz y en `status`), webif VPN > L2TPv3,
  `apply.sh`, XML 0.1.0 con el paquete vacío.

## Preguntas abiertas para el usuario

1. **Qué se une al seudocable** (`attach`):
   a) un **puerto LAN** (`lanN`, modo sin switch) dedicado: todo lo que entre por ese puerto
      viaja al otro extremo; el puerto deja de tener IP propia (o la conserva en el puente);
   b) **toda la LAN del switch** (`br0`);
   c) una **VLAN** (`lan0.N`), para llevar solo esa VLAN;
   ¿cuáles hacen falta? Propuesta: las tres, con a) sin IP del router en ese segmento.
2. ¿El router necesita IP propia en el segmento transportado (para gestionarlo o
   enrutar), o es un cable transparente?
3. ¿Encapsulado `udp`, `ip` o los dos? Propuesta: los dos, `udp` por defecto.
4. ¿Cifrado con IPsec en modo transporte ya en esta fase, o después?
5. MTU: ¿fragmentar el paquete exterior (por defecto) o bajar la MTU del seudocable?
