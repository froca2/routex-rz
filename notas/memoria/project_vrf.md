---
name: project-vrf
description: VRF (R.60) — APARCADO para el final (decisión del usuario 2026-10-09); borrador de diseño: VRF-lite con dispositivos vrf del kernel, opción vrf en cada objeto, FRR por vrf, zonas de conntrack; faltan CONFIG_NET_VRF y zonas en el kernel; 5 preguntas abiertas
metadata:
  type: project
---

**Estado: APARCADO para el final (usuario, 2026-10-09). Borrador sin revisar, sin rama.**
Requisito R.60: varias tablas de rutado
separadas (VPN/VRF) con espacios de direcciones solapados en el mismo equipo.

## Lo que hay hoy (apps `5cc553c`, imagen en placa)

- Kernel: `NET_L3_MASTER_DEV=y`, `IP_MULTIPLE_TABLES=y`, `IPV6_MULTIPLE_TABLES=y`, `NET_NS=y`.
  **Faltan `CONFIG_NET_VRF`** (el dispositivo vrf), **`CONFIG_NF_CONNTRACK_ZONES`** y
  **`CONFIG_NETFILTER_XT_TARGET_CT`** (separar en conntrack las conexiones de VRF con las
  mismas direcciones); `IP_ROUTE_MULTIPATH` tampoco (no hace falta). `ip vrf` (iproute2
  6.7) y FRR 9.1.3 (VRF-lite con backend netlink, `vrf NAME` en `frr.conf`) ya están.
- Red (`netmng/network.c`, paquete `network` + `vlan`): LAN `lanN` o `br0` (modo switch),
  secundarias, `duN` (dummy) y VLAN sobre LAN/br. **Los nombres de VLAN (`lan0.N`), GRE
  (`tun_greN`) e IPsec (`ipsecN`) salen del orden de configuración**, no son estables.
- Rutado (`routing.c`): `frr.conf` generado con estáticas (staticd), rutas de GRE/IPsec y
  el texto nativo (base64). Estáticas con `ifname` solo de LAN.
- `dnsmasq.c`: **una sola instancia** para DNS, DHCPv4, RA y DHCPv6 de toda la LAN, con
  una base de concesiones.
- Cortafuegos: reglas por nombre de interfaz (LAN/WAN), NAT `MASQUERADE` por la WAN, marca
  `1` del doble WAN (`ip rule fwmark 1 table 201`).

## Modelo propuesto

**VRF-lite**: un dispositivo `vrf` del kernel por VRF, con su tabla; las interfaces de una
VRF se le asignan con `ip link set IF master VRF`. La WAN y el resto se quedan en la VRF
por defecto (tabla main). El kernel pone la regla `l3mdev` (pref 1000) al crear la
primera VRF.

```
            VRF por defecto (main)              VRF "cli1" (tabla 1001)   VRF "cli2" (tabla 1002)
 WAN ────── wwan0/sfp0, NAT, IKE/GRE subyacente  lan1, lan0.10 (VLAN)      lan2, lan0.20
                                                 tun_gre1 / ipsec1         ipsec2
                                                 192.168.1.0/24            192.168.1.0/24 (solapada)
```

- **Túneles como salida de la VRF**: la interfaz GRE (`tun_greN`) o XFRM (`ipsecN`) va en la
  VRF (tráfico cifrado/encapsulado del cliente) y el túnel por debajo sigue saliendo por la
  WAN en main. Así cada VRF llega a su sede por su túnel, con direcciones solapadas.
- **Rutas**: estáticas con `option vrf` → bloque `vrf NAME` de staticd en `frr.conf`; las
  rutas de GRE/IPsec van a la VRF de su túnel. OSPF/BGP por VRF con el texto nativo
  (`router ospf vrf cli1`, `router bgp 65000 vrf cli1`). Cada tabla lleva una ruta
  `unreachable default` de métrica máxima para que nada se escape a main.
- **Cortafuegos**: zona de conntrack por VRF (tabla `raw`, `-i <miembro> -j CT --zone N`,
  y lo propio en OUTPUT), para que dos conexiones iguales de VRF distintas no se mezclen.
  Las reglas por interfaz siguen igual (el nombre es el del miembro). Sin NAT hacia la
  WAN desde una VRF (fase 2 si se pide).
- **Servicios del equipo** (DNS, DHCP, SSH, web, SNMP): `net.ipv4.{tcp,udp,raw}_l3mdev_accept=1`
  para que los sockets de main atiendan también a las VRF; el acceso se sigue limitando
  con las ACL por interfaz.
- **Límites**: hasta 8 VRF; tabla fija por VRF guardada en UCI (1001..1008), no reutiliza
  201 (doble WAN).

## UCI

Paquete nuevo `vrf`:

```
config vrf 'cli1'          # nombre: letras y dígitos, ≤ 15 (es el nombre del dispositivo)
	option enable 'on'
	option table '1001'      # lo asigna consola/web al crearla, no se cambia
```

**Opción `vrf` en cada objeto** (como `monitor` en pathvisor: el objeto dice a qué VRF
pertenece, así no hay que citar nombres de interfaz inestables):
`network.lan`/`switch` (`lanN`/`br0`), `vlan.vlan`, `network.dummy`, el túnel de `gre` y
el de `ipsec`, y `routing.route` (la estática va en esa tabla). Vacía = VRF por defecto.

## Dónde va el código

- `netmng/network.c`: crear las VRF (`ip link add NAME type vrf table T`, up, `unreachable
  default`) antes que las interfaces, y meter cada miembro antes de darle dirección.
  `sysctl` l3mdev_accept.
- `gre.c` / `ipsec.c`: túnel en su VRF; rutas de túnel a su VRF en `frr.conf`.
- `routing.c`: bloques `vrf NAME` (estáticas) en `frr.conf`.
- `firewall.c`: tabla `raw` con las zonas.
- `dnsmasq.c`: ver pregunta 2.
- Consola: menú `vrf` (crear/borrar, ver miembros) y `vrf <nombre>` en los menús de LAN,
  VLAN, GRE, IPsec y rutas. Webif: página VRF (Network > VRF) y selector VRF en esas
  páginas. `status vrf`: `ip vrf show` + tablas.
- Yocto (proponer): `CONFIG_NET_VRF=m`, `CONFIG_NF_CONNTRACK_ZONES=y`,
  `CONFIG_NETFILTER_XT_TARGET_CT=m`.

## Preguntas abiertas para el usuario

1. Modelo: **opción `vrf` en cada objeto** (recomendado: los nombres de VLAN/GRE/IPsec no
   son estables) o una lista de miembros en la sección de la VRF.
2. DHCP con subredes solapadas: fase 1 con el `dnsmasq` único (DHCP solo en VRF cuyas
   subredes no se solapen; se valida), o desde el principio un `dnsmasq` por VRF (más
   trabajo: instancia, concesiones y arranque por VRF).
3. ¿Hace falta salida a Internet desde una VRF (fuga de la ruta por defecto a la WAN con
   NAT), o basta con que cada VRF salga por sus túneles?
4. ¿Gestión (SSH/web/SNMP) accesible desde las VRF, o solo desde la VRF por defecto?
5. ¿Qué objetos pueden ir a una VRF? Propuesta: LAN, VLAN, dummy, GRE e IPsec; la WAN no.
