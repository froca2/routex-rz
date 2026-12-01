---
name: project-ipsec
description: IPsec (R.67-71, R.82) — swanctl sin stroke; netmng/ipsec.c con interfaces XFRM ipsecN y rutas en staticd (PR #8); PSK, RSA, DPD y CA probados entre dos Routex (CA el 2026-12-01); robustez y negativas en curso; webif nueva fusionada (PR #9), DPD renombrado
metadata:
  type: project
---

Requisitos: R.67 (ESPv3), R.68 (IKEv2), R.69 (PSK y certificados), R.70 (AES-128/256),
R.71 (SHA-256/384/512), R.82 (secretos). Lista en [[project-functional-requirements]].

**Imagen (2026-10-04).** strongSwan 5.9.14 de meta-networking con su `PACKAGECONFIG` por
defecto: `charon`, `swanctl`, `vici`, plugins aes, gcm, sha2, openssl, x509, pem, pkcs*,
curve25519… **Sin `stroke`**: no hay `/usr/libexec/ipsec/` (ni `stroke` ni `starter`) ni
`strongswan-plugin-stroke` en el manifest. Entra por `packagegroup-nox-apps.bb`. iproute2
6.7 (`/sbin/ip`, el `CMD_IP` de las apps) sabe crear interfaces `xfrm`.

**Kernel (6.12.43-cip7).** XFRM, ESP v4/v6, GCM, SHA512, AUTHENC presentes. Como módulo
(`=m`): `INET_ESP`, `XFRM_USER`, `NETFILTER_XT_MATCH_POLICY`, `NET_KEY` → comprobar en
equipo que entran y cargan (`kernel-modules` entra entero por `packagegroup-nox-base`).
**`CONFIG_XFRM_INTERFACE=m` activado** el 2026-10-06 en
`meta-noxium/meta-routex/recipes-kernel/linux/files/routex_defconfig` (el defconfig es de
meta-noxium, no depende de la fase B) e imagen reconstruida. `NET_IPVTI=m` e `IPV6_VTI` se
dejan como estaban: se usa XFRM, no VTI. Sin aceleración ARMv8 (`CRYPTO_AES_ARM64_CE`,
`SHA512_ARM64_CE`): antes de activarla mirar `grep Features /proc/cpuinfo` (`aes`, `sha2`).

**Implementación:** `netmng/source/ipsec.c` (+ consola `mod_ipsec.c`, sin página webif):
`swanctl`, un `/etc/swanctl/conf.d/tunnelN.conf` (0600) por túnel (`conn-tunN`,
`child-tunN`), PSK, RSA y CA. **`vpnvisor` descartado** (decisión del usuario,
2026-10-05): no está en `APPS_ALL`, su IKEv2 iba por `stroke`; lo sustituye `pathvisor`,
ver [[project-pathvisor]]. Las páginas webif `vpn-ikev2.sh`/`vpn-dmvpn.sh` y el
`/etc/init.d/vpnvisor` de `apply.sh` quedan colgando.

**Fusionado en `main` (PR #8, 2026-10-06, `2e0e6e5`)**: los commits de Nacho de la rama
`ipsec-netmng` + el cierre de la revisión y el paso a XFRM (`9aefcc5`). Sin probar en placa.
- **Rutado por interfaz**: túnel N (1..3) en modo túnel → interfaz `ipsecN` (xfrm,
  `if_id N`, sin `dev`, MTU 1400) y `if_id_in/out = N` en el child; solo se cifra lo que
  se enruta por `ipsecN`. Selectores `local_ts`/`remote_ts` los configurados (para
  extremos por políticas). Fuera el `_updown iptables` en modo túnel. **Modo transporte**
  (GRE sobre IPsec) sigue por políticas, sin interfaz.
- Ruta a `remote_subnet` por `ipsecN` en `frr.conf` (`ipsec_frr_routes()` en `ipsec.c`,
  llamada desde `routing.c` como `gre_frr_routes()`); `netmng ipsec start` regenera
  `frr.conf`. **Sin ruta no hay túnel**: un túnel sin `remote_subnet` no cifra nada.
- Interfaces: se crean al arrancar, se ajustan en `restart`, se borran al parar o con
  IPsec deshabilitado; con IPsec o todos los túneles deshabilitados se para charon.
- Cortafuegos sin cambios: FORWARD IPv4 acepta y el MASQUERADE es `-o` WAN, así que lo que
  sale por `ipsecN` no se enmascara. La regla `-m policy --pol ipsec` del NAT se queda (sirve
  al modo transporte).
- De Nacho: librería `pem` en zlib (`include/pem_n.h`, `pem_load/read/check/write/save`,
  valida con OpenSSL, claves siempre a PKCS#8, temporal con el modo final), también usada
  por syslog; PSK cifrada con `cry_pwd` (R.82), sin PSK por defecto; `dpd_action=restart`;
  parada con `--terminate --force` de `conn-tun1..3`; clave privada escrita en
  `private/tunN_local.key`; en CA, certificado propio + `cacerts=` en `x509ca/`.
- Resto de la revisión: temporal `/tmp/tunnelN.conf` con 0600; parsers con secciones con
  nombre y sin arrastrar datos entre túneles; `swanctl -i … -t 30 &` en segundo plano;
  charon con `execl`; log de charon a syslog nivel 1. Consola: `authpsk` sin `"` ni `\`,
  PSK mostrada `********`, crosscheck que impide guardar un túnel PSK habilitado sin PSK.

**En placa (2026-10-06)**: un túnel PSK iniciado desde el Routex **sube** (el primer
intento fallaba por configuración del extremo, no del código). En el log: `tunnel1.conf` y
`strongswan.conf` reescritos, charon arranca, carga `conn-tun1` y la PSK, inicia, y
`frr.conf` se regenera. Visto también: la conexión se inicia dos veces (`start_action=start`
al cargar + el `swanctl -i` en segundo plano; charon lo junta en el mismo IKE_SA); un
`error writing to socket: Operation not permitted` puntual mientras `apply.sh` reinicia el
cortafuegos; el plugin `resolve` de charon escribiría `/etc/resolv.conf` si el extremo
mandara DNS (no se piden).

**Probado en placa por Claude (2026-10-07, pruebas de pathvisor)**: túnel PSK placa↔VM
Ubuntu 24 (172.16.0.1↔172.16.0.2 por la SFP) con `local_subnet 192.168.13.0/24` y
`remote_subnet 10.30.0.0/24`: `child-tun1` INSTALLED con `if_id 0x1` en los dos sentidos,
ruta por `ipsec1` (`ip route 10.30.0.0/24 ipsec1` en `frr.conf`), ping LAN↔red remota OK,
y relanzado desde la placa (`autostart on`) tras un corte. **Ojo con el origen**: un ping
desde la propia placa sin `-I <IP de la red local>` sale con 192.168.10.1 (de `lan0`) y no
pasa. Con `local_access off` la placa ofrece solo su IP WAN (/32) como selector local.
Detalle en [[project-pathvisor]].

**Pruebas entre dos Routex (Nacho, 2026-10-29):** PSK bien; RSA bien; DPD bien (al volver a
conectar la fibra el túnel se restableció solo). **CA aplazada hasta que vuelva Nacho**:
falló con `AUTH_FAILED` porque se cargaron los certificados del escenario anterior
(Routex↔VM Ubuntu: `CN=routex-client` y `CN=ubuntu-server`, CA `CN=RSYSLOG-CA`). En el log
del Routex respondedor la validación del otro extremo por la CA era correcta y el rechazo
llegaba del iniciador. Para repetirla: CA nueva y un certificado por equipo con el ID
también en el SAN (IP y DNS); en cada Routex solo la CA y lo suyo, **sin el certificado del
otro extremo** (ese día estaba cargado como certificado de confianza: con él el túnel podría
subir sin que la CA intervenga). Si la web en modo CA obliga a cargar el certificado del otro
extremo, es un fallo nuestro: mirar el `tunnelN.conf` generado.

**CA probada entre dos Routex (Nacho, 2026-12-01; informe en
`notas/tests-nacho/INFORME_PRUEBA_IPSEC_CA.md`)**: imagen con kernel CIP 6.12, `sfp0` a
`sfp0` (192.168.50.1 ↔ .2), LAN 192.168.10.0/24 ↔ 192.168.20.0/24, CA de prueba propia
(`CN=Noxium Test CA`) e IDs `routera.test`/`routerb.test` en el certificado, configurado
**solo desde la web**. IKE_SA y CHILD_SA con autenticación mutua por certificado
(`using trusted ca certificate`), ping LAN↔LAN en los dos sentidos con la IP real, solo
ESP por el SFP, web remota por el túnel y recuperación tras desconectar el SFP (unos 14 s
tras volver el enlace; en el peor caso, unos 75 s por el ciclo de reintentos de IKE). Sin
tocar el cortafuegos. Fragmentación IKE con RSA bien (1520 bytes en 2 fragmentos). Quedan
validados en equipo los cambios de la librería `pem` (clave en PKCS#8 con `0600`, CA
referenciada en modo CA). Sin revocación (la CA de prueba no publica CRL ni OCSP).
**Siguen en curso**: MTU y rendimiento, robustez (SFP en caliente, reinicios,
persistencia) y negativas (ID incorrecto, otra CA, cifrados distintos). Detalles vistos:
- El túnel se inicia dos veces a la vez y strongSwan descarta el duplicado
  (`not establishing CHILD_SA ... due to existing duplicate`): sobra uno de los inicios
  (el `swanctl -i` o el `start_action`); revisar en `netmng/ipsec.c`.
- wanvisor da `sfp0 is up` sin enlace físico: mira el estado administrativo y la IP, no el
  link.
- Al arrancar, FRR no puede instalar la ruta por `ipsec1` porque aún no existe; luego la
  instala. Sin impacto.

**Pendiente de verificar en placa — lo hace Nacho**: `swanctl --list-sas` con una sola
CHILD_SA y `if_id` (si hay dos, quitar el `swanctl -i`); `ip -d link show ipsec1`
(`xfrm if_id 0x1`, MTU 1400: confirma `ip link add … type xfrm` sin `dev`); ruta por
`ipsec1` con `proto static` y ping LAN↔LAN; extremo remoto por políticas; `netmng ipsec
stop` sin `ipsec1`, ruta ni charon; `conf.d` en `-rw-------` y nada en `/tmp`; DPD; PSK
cifrada; RSA/CA con `swanctl --list-creds`; túnel creado desde la web.

**Guardado de la página probado (2026-10-07)**, como CGI en placa con POST simulados del
formulario y `uci revert` tras cada caso (no se aplicó nada): sin cambios → nada en UCI;
DPD 30 s + Route Distance 25 + Monitor `none` → solo esos cambios; 5 valores no válidos
(nombre vacío, red /33, DPD 0, monitor, distancia 300) → errores y nada en UCI; túnel 2
nuevo → sección completa con PSK **cifrada** (no aparece en claro); PSK nueva en el túnel 1
→ solo `auth_psk`, cifrada, y `cry pwd decipher` devuelve la escrita (con espacios);
Delete → borra la sección. Falta el modo RSA/CA (carga de PEM, obligatorios).

**Página web IPsec — fusionada (PR #9, `149cfa6`, 2026-10-06).**
Último commit (`cab6cae`): "Monitoring" pasa a llamarse **DPD** (consola `dpd on|off`, que
sigue aceptando `monitorization none|dpd` sin listarlo; webif con checkbox); en UCI no
cambia. "Monitor" queda para pathvisor: `option monitor` en el túnel lo reinicia al caer
(rama `pathvisor`, ver [[project-pathvisor]]). Contenido de la rama `webif-ipsec`:
página VPN > IPsec (`vpn-ipsec.sh`) sobre el paquete `ipsec` de la consola, hasta 3 túneles;
PSK cifrada con el patrón `_old`; certificados y clave cargados desde fichero PEM y nunca
enviados al navegador; tipos nuevos de `revalidate` (`ipsec-name`, `ipsec-remotehost`,
`ipsec-psk`, `ipsec-id`, `ipsec-cipher`, `pem`) con los `chk_is_ipsec_*` de `chk_n.h`;
`apply.sh` con el caso `ipsec` (netmng ipsec + firewall) y sin `ikev2`; Estado > VPN con
`swanctl --list-sas`. Fuera `vpn-ikev2.sh`. Consola: máximo 3 túneles (antes 4, y con un
cuarto netmng no arrancaba ninguno), `cipher <num>` sin desbordar, `monitorization` solo
none|dpd, y `mod_crosscheck` con las mismas reglas que la web (red remota en modo túnel,
host remoto con autostart, red local con localaccess, ID/certificados/clave en RSA/CA).
Los túneles se renumeran al borrar uno (orden de las secciones), igual que en la consola.

**Pendiente**: `syslog_restart.c` no reinicia syslog si solo cambian los PEM (`pem_save` no
dice si reescribió); reglas de INPUT para lo que llega por `ipsecN` al router (necesarias
para OSPF/BGP por IPsec).

**Revisión** (2026-10-01 y 2026-10-05): documento de Claude Docs «Revisión de
netmng/ipsec.c», https://claude.ai/artifact/EXXbDiKeaLiphXf5xsX3t9 , con la lista «Cómo
probarlo».
