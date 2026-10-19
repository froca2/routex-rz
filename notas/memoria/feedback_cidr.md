---
name: feedback-cidr
description: El usuario prefiere notación CIDR (IP/prefijo) sobre IP + máscara donde se pueda; se migra poco a poco, primero en consola y web, lo guardado sigue en ip + netmask
metadata:
  type: feedback
---

El usuario prefiere la notación **CIDR** (`192.168.50.1/24`) a IP + máscara por separado,
**donde sea posible**. Se va haciendo **poco a poco** (decisión 2026-10-19).

**Why:** más corta y menos propensa a errores; la consola y la web deben pedir lo mismo.

**How to apply:**
- Al tocar una página de la web o un menú de la consola que pida IP + máscara, pasarlo a
  un solo campo IP/prefijo (prefijo 1..32 para una dirección de interfaz) y mostrarlo así
  en `info` y en las tablas. Consola y web siempre iguales.
- **Lo guardado no se cambia de momento**: se sigue escribiendo `ip` + `netmask` (lo leen
  netmng, wanvisor, vpnvisor, los XML 0.1.0 y quizá sistemas externos que importan XML);
  la conversión va en la consola y en la web. Cambiar el formato guardado sería en todos
  los paquetes a la vez, en una rama propia y después de confirmar que nada externo
  depende de `ip`/`netmask`; nunca solo en uno.
- Hecho: VLAN (consola `mod_vlan.c` y web `network-vlan.sh`, rama `fix-vlan-console`
  `548eb76`, revalidate `vlan-addr`). Ejemplo a seguir: `vlan_addr_split`/`vlan_addr_join`
  en C, `prefix_to_mask`/`mask_to_prefix` en shell.
- Pendientes con IP + máscara: LAN y switch (`mod_network.c`, `network-lan.sh`), WAN
  Ethernet (`mod_wan.c`, `network-wan.sh`), secundarias y dummy (consola network), DMVPN.
