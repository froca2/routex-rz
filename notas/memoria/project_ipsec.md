---
name: project-ipsec
description: IPsec (R.67-71, R.82) — strongSwan 5.9.14 con swanctl sin stroke; netmng/ipsec.c es la unica implementacion (vpnvisor descartado); XFRM_INTERFACE activado; rama ipsec-netmng de Nacho en revision
metadata:
  type: project
---

Requisitos: R.67 (ESPv3), R.68 (IKEv2), R.69 (PSK y certificados), R.70 (AES-128/256),
R.71 (SHA-256/384/512), R.82 (secretos). Lista en [[project-functional-requirements]].

**Imagen (2026-10-04).** strongSwan 5.9.14 de meta-networking con su `PACKAGECONFIG` por
defecto: `charon`, `swanctl`, `vici`, plugins aes, gcm, sha2, openssl, x509, pem, pkcs*,
curve25519… **Sin `stroke`**: no hay `/usr/libexec/ipsec/` (ni `stroke` ni `starter`) ni
`strongswan-plugin-stroke` en el manifest. Entra por `packagegroup-nox-apps.bb`.

**Kernel (6.12.43-cip7).** XFRM, ESP v4/v6, GCM, SHA512, AUTHENC presentes. Como módulo
(`=m`): `INET_ESP`, `XFRM_USER`, `NETFILTER_XT_MATCH_POLICY`, `NET_KEY` → comprobar en
equipo que entran y cargan (`kernel-modules` entra entero por `packagegroup-nox-base`).
**`CONFIG_XFRM_INTERFACE=m` activado** el 2026-10-06 en
`meta-noxium/meta-routex/recipes-kernel/linux/files/routex_defconfig` (el defconfig es de
meta-noxium, no depende de la fase B) e imagen reconstruida. `NET_IPVTI=m` e `IPV6_VTI` se
dejan como estaban: se usa XFRM, no VTI. Sin aceleración ARMv8 (`CRYPTO_AES_ARM64_CE`,
`SHA512_ARM64_CE`): antes de activarla mirar `grep Features /proc/cpuinfo` (`aes`, `sha2`).

**Implementación:** `netmng/source/ipsec.c` (+ consola `mod_ipsec.c`, sin página webif):
`swanctl`, un `/etc/swanctl/conf.d/tunnelN.conf` por túnel (`conn-tunN`, `child-tunN`),
PSK, RSA y CA. **`vpnvisor` descartado** (decisión del usuario, 2026-10-05): no está en
`APPS_ALL` (en el RZ ni se compila), su IKEv2 iba por `stroke`; lo sustituye `pathvisor`,
ver [[project-pathvisor]]. Las páginas webif `vpn-ikev2.sh`/`vpn-dmvpn.sh` y el
`/etc/init.d/vpnvisor` de `apply.sh` quedan colgando.

**Siguiente paso (fase 0, tras Nacho):** pasar `ipsec.c` a interfaces XFRM: `ip link add
ipsecN type xfrm if_id N` + `up`; `if_id_in`/`if_id_out = N` en el child y fuera el
`updown … _updown iptables`; selectores `local_subnet`/`remote_subnet` configurables (para
extremos por políticas) o `0.0.0.0/0,::/0`; ruta a `remote_subnet` por `ipsecN` en staticd;
quitar las excepciones `-m policy --pol ipsec` del NAT y permitir el reenvío LAN↔`ipsecN`;
el modo transporte (GRE sobre IPsec) se queda. Da OSPF/BGP por IPsec, VRF, QoS y firewall
por interfaz y contadores SNMP.

**Revisión de `netmng/ipsec.c`** (2026-10-01): documento de Claude Docs «Revisión de
netmng/ipsec.c», https://claude.ai/artifact/EXXbDiKeaLiphXf5xsX3t9 . Seis arreglos: varios
túneles (`tun` local en el parser), parar/reiniciar, `dpd_action=restart`, permisos de la
PSK, PSK cifrada con `cry` y sin PSK por defecto (R.82), clave privada RSA/CA nunca escrita.

**Rama `ipsec-netmng`** (creada 2026-10-04 desde `2dbf92f`): la trabaja Nacho
(NachoNoxium). Revisada el 2026-10-05 (sección al final del mismo documento): **no
compila** porque faltan `zlib/source/pem/` e `include/pem_n.h` (librería `pem` nueva que
sustituye a `process_cert`/`generate_pem` en ipsec y syslog); el temporal
`/tmp/tunnelN.conf` sigue legible con la PSK descifrada; quedan flecos de los puntos 1, 4
y 5; `-t 2` en `swanctl -i` y el reinicio de syslog solo si cambia la configuración (no si
cambian los PEM). Tiene que hacer `merge origin/main` antes de la PR. A la espera de que
suba los cambios; después: compilar en la VM y probar con la lista «Cómo probarlo».
