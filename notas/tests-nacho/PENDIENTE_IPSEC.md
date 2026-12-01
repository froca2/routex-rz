# IPsec: lo que queda por probar

Para Nacho, 2026-12-01. Lo ya probado está en `INFORME_PRUEBA_IPSEC_CA.md` (CA) y en las
pruebas del 2026-10-29 (PSK, RSA y DPD). Requisitos: R.67-R.71 y R.82; la revocación, R.193.

Sirve el mismo montaje de la prueba con CA (dos Routex de `sfp0` a `sfp0`, LAN
192.168.10.0/24 y 192.168.20.0/24). Para cada bloque, anota OK/fallo y pega el trozo de log o
la salida del comando cuando algo no cuadre.

## 1. Comprobaciones rápidas con el túnel arriba

En los dos equipos:

| Qué | Cómo | Esperado |
|---|---|---|
| Una sola CHILD_SA | `swanctl --list-sas` | una IKE_SA y **una** CHILD_SA, con `if_id 0x1` |
| Doble inicio | `logread \| grep -i duplicate` tras arrancar | en la prueba con CA salió `not establishing CHILD_SA ... due to existing duplicate`: confirma si pasa **siempre** al arrancar, o solo en el iniciador |
| Interfaz XFRM | `ip -d link show ipsec1` | `xfrm if_id 0x1`, MTU 1400 |
| Credenciales | `swanctl --list-creds` y `swanctl --list-certs` | solo la clave propia, el certificado propio y la CA; **no** el certificado del otro extremo |
| Ficheros | `ls -l /etc/swanctl/conf.d/` y `ls /tmp` | `conf.d` en `-rw-------`; nada de IPsec en `/tmp` |
| PSK cifrada | en un túnel PSK, mirar la opción `auth_psk` en la configuración guardada (UCI) y en un `.nox` exportado | la PSK no aparece en claro |

## 2. Robustez

| Prueba | Esperado |
|---|---|
| Sacar y meter el SFP en caliente, varias veces seguidas | el túnel vuelve solo; anota cuánto tarda cada vez (en la prueba fueron unos 14 s; el peor caso esperado es unos 75 s) |
| Reiniciar el respondedor | al volver, el túnel sube sin tocar nada |
| Reiniciar el iniciador | lo mismo |
| Reiniciar los dos a la vez | lo mismo |
| Persistencia: apagar y encender | la configuración sigue igual y el túnel sube solo |
| Renegociar a mano en el iniciador: `swanctl --rekey --child child-tun1` y después `swanctl --rekey --ike conn-tun1` | después sigue habiendo **una** CHILD_SA y el ping no se corta, o se corta un momento |
| Tráfico largo: ping continuo de PC a PC durante 1-2 h | sin cortes; las renegociaciones automáticas no tiran el túnel |
| `netmng ipsec stop` | desaparecen `ipsec1`, la ruta por `ipsec1` y el proceso `charon` |
| `netmng ipsec start` después | todo vuelve como estaba |
| `wanvisor` con el SFP desenchufado | en la prueba con CA dijo `sfp0 is up` sin enlace; confirma qué dice y desde cuándo |

## 3. MTU y rendimiento

- `iperf3` de PC a PC por el túnel, en los dos sentidos (`-R`), con TCP y con UDP. Para
  comparar, la misma medida sin túnel, solo por el SFP.
- Ping de PC a PC con `-M do` (Linux) o `-f` (Windows) y tamaños crecientes: anota el mayor
  que pasa sin fragmentar. Con MTU 1400 en `ipsec1` deberían pasar 1372 bytes de datos.
- Si el equipo lo permite, repetir por la WAN móvil: la MTU es menor y ahí importan la
  fragmentación IKE (con RSA ya vimos 2 fragmentos) y el MSS de TCP.

## 4. Pruebas negativas (el túnel **no** debe subir)

En cada una, anota el error del log (`logread | grep charon`) en los dos extremos.

| Prueba | Esperado |
|---|---|
| ID remoto incorrecto (`remoteid` distinto del CN o SAN del otro extremo) | `AUTH_FAILED`, sin túnel |
| Certificado emitido por otra CA | no se valida la cadena, sin túnel |
| Certificado caducado o aún no válido (otra CA de prueba con esas fechas) | rechazo por fechas |
| PSK distinta en cada lado | `AUTH_FAILED` |
| Cifrado distinto en cada lado (por ejemplo `cipher 1` en un extremo y `cipher 4` en el otro) | `NO_PROPOSAL_CHOSEN` |
| Subredes que no casan (`remotesubnet` de un lado distinto de `localsubnet` del otro) | `TS_UNACCEPTABLE`, sin CHILD_SA |
| Túnel deshabilitado desde la web (`enable off`) | se cae y no se reintenta |

## 5. Variantes de configuración que aún no se han probado

- Los otros cifrados: `cipher 2` (aes256-sha512-curve25519), `3` (aes128-sha256-modp3072) y
  `4` (aes256-sha512-modp4096).
- `autostart off` en los dos lados: el túnel no sube hasta que haya tráfico o se arranque a
  mano.
- Modo transporte (`transport on`).
- `localaccess off`: solo debería ofrecer la IP WAN /32 como selector local.
- Dos o tres túneles a la vez (máximo 3): cada uno con su `ipsecN` y su ruta.
- Varias subredes remotas en `remotesubnet` (lista separada por comas).
- Con `monitor` y `distance` (pathvisor): que al caer el túnel la ruta pase al respaldo y
  vuelva al recuperarse.
- Extremo que no sea un Routex (una VM con strongSwan, o un router de otra marca, con
  políticas en vez de interfaz XFRM).
- Revocación (R.193), si da tiempo: una CA de prueba que publique una CRL, revocar el
  certificado de un extremo y comprobar que el túnel deja de subir.

## 6. Al terminar

Deja el resultado en `notas/tests-nacho/` (un informe como el de la CA, o añade una sección a
ese) y avisa. Los fallos de netmng, wanvisor o la web van a una rama propia en el repo de apps.
