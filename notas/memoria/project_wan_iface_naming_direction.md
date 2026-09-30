---
name: project-wan-iface-naming-direction
description: "Estado del rediseño de nombres de interfaz WAN en sbox: qué está ya aplicado (ifas.c, publicación en shmem) y qué queda (firewall, console, inadyn, vpnvisor)"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-17T21:06:23.529Z
---

Rediseño para que las interfaces WAN dejen de renombrarse a `pppN` y cada una lleve su
nombre real por `pshmem->wan.ifa[id].name`. **Ya no es una dirección futura: está aplicado
a medias** (última sesión 2026-09-19).

**Aplicado:**
- `NXSET_RENAME_WAN` / `NXSET_RENAME_WAN_FMT` (`nxset.h:95`): interruptor de compilación
  que mantiene el renombrado a `pppN` mientras se migran los consumidores. Hoy vale 1.
- Publica quien sabe el nombre: `wan_eth_init()` para SFP, `mdm_model_find()`
  (`mdm_models.c`) para móvil. `wan_shm_init()` (`wan.c`) ya no siembra `"ppp%d"`.
- `ifas.c` reescrito: `ifa_id_by_name()` en vez de `strstr("ppp")` + dígito; una sola
  `ifas_addr()` (netmng ya guarda en `lan.ifa[].name` el nombre del modo activo, así que
  la bifurcación switch/noswitch sobraba).
- `SHM_IFA_NAME_SIZE` = 16, y las structs de `netmng/network.c` usan esa misma constante
  para que no pueda crecer un lado sin el otro.

**Invariante que da seguridad al resto:** `ifas` solo toca `.up` e `.ip.valid` de
interfaces casadas por nombre, así que `up`/`ip.valid` cierto ⟹ nombre publicado. De ahí
que `inadyn` (que zinit gatea con `wani_wan_is_up()`) no tenga problema de orden.

**Punto 4 aplicado** (2026-09-18/19): `netmng/firewall.c` lee los nombres de shmem y
pliega "sin nombre" dentro de `enabled`; `console/mod_status.c` (WAN por `ip.valid` en vez
del pidfile, que en QMI es `qmi-dialN.pid`) y `mod_diagnostic.c` (`is_interface_operative`,
`interfaces_cmd`) van por `lan.ifa[]`; `zinit/init_inadyn.c` usa el nombre publicado y
`NXSET_WAN_INTERFACE_ROOT` está borrado. `box` tiene `dev_resolve()` (`main.c`), que
traduce los alias `wanN`/`lanN` al nombre real, y `webif/status-wan.sh` ya los usa.
El firewall se rehace con un flag diferido `mob->firewall_restart`, puesto solo cuando un
nombre cambia de verdad (`mob_shm_wan_ifname_update`).

**Terminado (2026-09-23)**: el interruptor `NXSET_RENAME_WAN`, sus `#if` y todo el renombrado
de interfaces WAN están **eliminados**. Las interfaces usan su nombre nativo (`wwan0`),
`ifas` las casa por nombre y el firewall genera reglas correctas. `nnet_ifa_rename` solo
sigue usándose para renombrar puertos LAN (eth→lan) en `netmng/network.c`, que es legítimo.

**Pendiente:** `vpnvisor/utils.c:80,1388` (fuera por decisión del usuario); los nombres de
los puertos físicos en modo switch no se publican en shmem, así que
`console/mod_status.c:network_cmd` sigue construyéndolos por índice para ese caso (meterlos
en `lan.ifa[]` rompería `ifas`, harían falta un array aparte); los selectores del editor de
configuración (`mod_network.c`, `mod_dhcp.c`, `mod_vlan.c`, `mod_vrrp.c`) siguen ofreciendo
`br0|lan0..` fijos, que es otro trabajo.

**Why:** el renombrado tiene que deshacerse simétricamente y cualquier camino que lo
olvide (crash, kill -9) deja una `ppp0` ajena que engaña al siguiente arranque — causa
raíz de un bucle de reconexión QMI ya arreglado. Un nombre llevado por shmem no tiene ese
modo de fallo.

Ver [[feedback-shmem-volatile-cast]] para el cast `(void *)`/`(const char *)` al leer esos
campos.
