---
name: project-cra
description: CRA (Reglamento UE 2024/2847) — W5 como router clase I desde 2027; análisis de huecos del Anexo I parte I con el inventario técnico del 2026-10-19 y los hilos de trabajo que salen de él
metadata:
  type: project
---

**Estado: análisis general abierto (2026-10-19).** Este es el hilo madre: de la tabla de
abajo salen hilos de trabajo, cada uno con su nota. Los requisitos funcionales (R.xx)
quedan en pausa mientras se ve la seguridad.

## Encaje decidido (usuario, 2026-10-19)

- **Se comercializa como router** → producto importante **clase I**, Anexo III punto 12
  (routers) y también punto 5 (VPN). Al no venderse como cortafuegos se evita la clase II.
- **A la venta a partir de 2027.** Si sale **antes del 11-12-2027** aplica RED-DA
  (EN 18031-1); si sale después, el CRA. Se diseña para el CRA, que en la práctica cubre
  lo de la EN 18031-1.
- **Vía de conformidad:** con la clase I solo vale la autoevaluación (módulo A) si se aplican
  completas normas armonizadas; si no, organismo notificado (B+C o H). Vigilar las normas
  verticales para routers.
- **Fuera de este análisis, ya en marcha en la empresa:** procesos (ISO 27001), gestión de
  vulnerabilidades, notificación a ENISA y documentación (Anexo I parte II, art. 13-14).
  Aquí solo se trata la **parte I del Anexo I** (el producto) y lo técnico que necesite la
  parte II (SBOM, CVE).
- **i.MX287 se descontinúa**: el W5 es su sustituto. Sin trabajo CRA para él aquí.
- **HW definitivo con la variante segura del SoC** (el usuario dice "TrustZone"; la tienen
  todos los Cortex-A55, lo que importa es el arranque seguro con OTP y el motor
  criptográfico). **SoC (usuario, 2026-10-20)**: los 5 prototipos del W5 llevan
  **R9A07G043U11GBG**. Para la serie, probablemente **R9A07G043U15GBG**, con OTP y
  coprocesador criptográfico: de él depende R.72 (hilo 5). Falta confirmarlo.
- **Pack de seguridad de Renesas** en `doc/renesas-seguridad/RTK0EF0121Z00000ZJ-02-6.12-v2.0.zip`
  (BSP Plus kernel 6.12 v2.0, oct. 2025): TF-A 2.10, OP-TEE 3.19, `meta-rz-features` (capa
  `meta-rz-security`), Security Configurator (BSD-3), Manifest Generation Tool, guía de
  arranque (R11AN1000), manual de usuario (R11AN1002) y claves UFPK **de ejemplo**, que no
  sirven para producción. Sin marcas de NDA (se descarga con cuenta de Renesas). Según la
  tabla 4 del manual, **el U11 es la variante "normal": no admite las funciones de
  seguridad**; sí las admiten U15 y U16. Con los 5 prototipos no se puede probar el
  arranque seguro: hacen falta muestras con U15. Funciones: arranque seguro con cadena de
  certificados y RoT PK en OTP, imágenes cifradas, anti-rollback (`SECBTOPTION0`), JTAG
  con autenticación o bloqueado (`OTPJAM`), claves envueltas con la HUK (Secure IP) y
  `SECBTOPTION1` para desactivar la descarga por SCIF.

## Inventario técnico (2026-10-19, solo lectura)

Fuentes: imagen `routex-image-routex-w5.rootfs-20261019092005` en luna (657 paquetes),
`.config` del kernel, entorno de u-boot, recetas de meta-renesas y meta-noxium, y el clon de
apps de luna. **Ojo**: ese clon estaba en `5cbd9d1` (PR #17), por detrás de `main`;
`upgradefw`, `cry` y la configuración de lighttpd no deberían haber cambiado, pero hay que
comprobarlo contra `main`.

Requisitos esenciales del Anexo I, parte I: el apartado 1 (nivel adecuado según el análisis
de riesgos) y las letras a–m del apartado 2.

| Req. | Qué pide | Lo que hay | Hueco |
|---|---|---|---|
| 1 | Seguridad según análisis de riesgos | Ningún análisis de riesgos del producto | Hacer el análisis de riesgos/amenazas del W5 (base de todo lo demás) |
| a | Sin vulnerabilidades explotables conocidas | Kernel 6.12.43-cip7 (fase B pendiente); busybox 1.36.1, dropbear 2022.83, strongswan 5.9.14, openssl 3.5.8. Ya se genera SPDX (`*.spdx.tar.zst`). `cve-check` nunca se ha pasado | Pasar `cve-check`/VEX en cada build; fase B del kernel; triar |
| b | Seguro por defecto, sin contraseñas por defecto, vuelta a fábrica | **`usrn.sh` pone a root, `routex`, `guest` y `at` un hash fijo común a todos los equipos** (hilo 1, [[project-cra-credenciales]]). `debug-tweaks`: root sin contraseña. `pam_unix nullok` en `common-auth`. getty de root en `ttySC0` (y en `tty1` sin pantalla). `snmpd.conf` de serie con `public` (snmpd no arranca en rc5; ver qué genera la app) | Quitar `debug-tweaks` y decidir las credenciales de primer arranque (contraseña única por equipo o cambio obligatorio). Revisar SNMP y vuelta a fábrica |
| c | Actualizaciones de seguridad, automáticas por defecto (desactivables) | `upgradefw`: `tar -xpf` sobre `/` de un `.nox` cifrado con AES-256-GCM y **clave simétrica común** (`CRY_META_KEY_NOXIUM`), con scripts pre/post. Sin firma, sin A/B, sin vuelta atrás, sin bootloader/kernel. Imagen wic con una sola partición ext4 | Actualización firmada (clave privada fuera del equipo) y atómica con A/B y vuelta atrás (SWUpdate o RAUC); comprobación automática; aviso al usuario |
| d | Protección frente a acceso no autorizado | Webif con HTTP Basic + PAM sobre TLS (`auth.cache` 600 s). SSH con dropbear (defaults: `MAX_AUTH_TRIES` 10, sin bloqueo). PAM con radius/tacacs (`libnss-ato` mapea usuarios desconocidos a uno). u-boot con `bootdelay=2` interrumpible → consola de u-boot | Bloqueo o retardo por intentos fallidos; u-boot sin consola interactiva en producción; revisar sesiones de la web (Basic no tiene logout) |
| e | Confidencialidad (en tránsito y en reposo) | TLS en la web, SSH, IPsec, SNMPv3 (R.59). Secretos de UCI con `cry` (clave común). Rootfs en claro. NTP con MD5/SHA1 | Clave por equipo (ligada al HW seguro) para los secretos; ver el certificado de lighttpd (¿único por equipo?) |
| f | Integridad de software, datos y configuración | **Sin arranque seguro**: TF-A sin `TRUSTED_BOARD_BOOT`, u-boot sin FIT firmado, `Image.gz` sin firmar, `MODULE_SIG` desactivado, sin dm-verity ni IMA, rootfs ext4 rw. meta-renesas no trae OP-TEE | R.72: cadena firmada TF-A → u-boot → kernel → rootfs con la variante segura del SoC |
| g | Minimización de datos | Pocos datos personales (logs con IP) | Bajo; documentarlo |
| h | Disponibilidad y resistencia a DoS | Cortafuegos, pathvisor, keepalived; dropbear con límites por defecto | Revisar límites (SSH, web, SNMP); watchdog |
| i | No perjudicar a otras redes | — | Bajo; documentarlo (rate limits, sin amplificación) |
| j | Superficie de ataque mínima | Avahi/rpcbind ya fuera. **En la imagen hay herramientas de depuración**: `devmem2`, `stress-ng`, `iperf3`, `tcpdump`, `minicom`, `sshpass`, `i2c-tools`, `lrzsz`, `openssl-ossl-module-legacy`, `lighttpd-module-dirlisting`. Kernel con `DEBUG_FS`, `KEXEC`, `MAGIC_SYSRQ`, `IKCONFIG_PROC`, `DEVMEM` | Perfil de producción sin depuración (imagen o packagegroup aparte); recortar el kernel |
| k | Mitigaciones de explotación | Kernel con KASLR, PAC, BTI, `STACKPROTECTOR_STRONG`, `STRICT_*_RWX`, `INIT_STACK_ALL_ZERO`. **Faltan** `FORTIFY_SOURCE`, `HARDENED_USERCOPY`, `INIT_ON_ALLOC_DEFAULT_ON`, `SLAB_FREELIST_RANDOM`, `LOCKDOWN_LSM`, `YAMA`, `BPF_JIT_ALWAYS_ON`. Apps: el `Makefile` solo añade `-std=c99`; las banderas vienen del SDK, que pone `-fstack-protector-strong`, `-D_FORTIFY_SOURCE=2`, `-mbranch-protection=standard` y `-z relro -z now` (visto al compilar, 2026-10-21) | Fragmento de kernel de endurecimiento; falta `checksec` sobre los binarios |
| l | Registro de eventos de seguridad (desactivable) | rsyslog y syslog remoto (MIB); busybox sin syslogd/klogd/logger/logread (2026-10-21), `logread` y `syslogread` propios en la rama de Nacho | Ver qué se registra: logins correctos/fallidos, cambios de configuración, actualizaciones |
| m | Borrado seguro de datos y configuración | Sin comprobar | Vuelta a fábrica que borre secretos, claves y logs |

## Hilos que salen de aquí (propuesta, por orden)

1. **Credenciales por defecto y accesos de depuración** (b, d, j) — **diseño propuesto
   (2026-10-19), sin aplicar**: `memoria/project_cra_credenciales.md`. `debug-tweaks`, `nullok`,
   getty de `tty1`, u-boot interrumpible, perfil de producción sin herramientas de depuración.
   Revisa la decisión anterior de mantener `debug-tweaks` (`pendiente.md` §2).
2. **SBOM y CVE** (a): `cve-check`/VEX en el build, informe por release, triaje.
3. **Kernel**: fase B (`meta-renesas`) más un fragmento de endurecimiento (a, j, k).
4. **Actualización firmada y A/B** (c, f): sustituir o envolver `upgradefw`.
5. **Arranque seguro y root of trust** (f, e; R.72): necesita muestras con U15. Incluye el
   u-boot propio en eMMC (hoy arranca desde SD con el u-boot de Aries del SOM MSRZG2UL)
   sin consola ni pausa: entrada en `project_cra_credenciales.md`, apartado u-boot y diff 6.
6. **Endurecimiento de servicios** (d, h, e): dropbear, lighttpd/webif, SNMP, bloqueo por
   intentos, certificado TLS por equipo. **Clave SSH de cliente por equipo** para `remote`
   (SFTP al servidor del cliente; hoy una privada común en `factory.xml`): par Ed25519
   generado en el equipo en el primer arranque, guardado junto al `registry` en 0600 (no lo
   cambia la vuelta a fábrica), pública visible en consola y web y recogida por la B4J
   (lista al cliente y QR en la etiqueta); el equipo verifica la clave de host o la CA del
   servidor (R.189); valorar CA de SSH del cliente si el cliente SFTP lo admite. Detalle en
   [[project-cra-credenciales]] (decisiones de la fase 1).
7. **Registro de seguridad y vuelta a fábrica** (l, m).
8. **Análisis de riesgos del producto** (1): documento que justifica todo lo anterior.

## Requisitos de ENEL por hilo (llegados el 2026-10-21)

| Hilo | Requisitos |
|---|---|
| 1. Credenciales y depuración | R.155-158 (AAA, política de contraseñas, bloqueo, inactividad), R.183-185 (puertos de depuración, desactivar lo no usado, cuentas predefinidas), R.190 en cuanto a cuentas; impacto en `project_cra_credenciales.md` |
| 2. SBOM y CVE | R.182 (procedimientos de endurecimiento entregables), R.188 (nada obsoleto al suministrar) |
| 4. Actualización firmada | R.85 (gestión de versiones desde el NMS), R.159 (registrar cambios de firmware) |
| 5. Arranque seguro | R.183 (JTAG y consola de u-boot), R.192-193 (claves protegidas en HW, TRNG) |
| 6. Endurecimiento de servicios | R.184, R.188-195 (cripto, PKI, mTLS, X.509), R.83-84 (aprovisionamiento con servidor autenticado), R.87 (NETCONF/RESTCONF) |
| 7. Registro y vuelta a fábrica | R.159-165 (logs de seguridad, formato, protección, retención, TLS, SIEM) |
| Fuera del CRA (funcional) | R.85, R.89 (MIB), R.90-91 (manual e instalación), R.92 (docker) |

## Pendiente de recibir del usuario

Confirmar el SoC de serie (U15) y conseguir muestras con él. Falta también lo que
recopile de la empresa (RED-DA de otros productos, pliego completo con R.73, R.83-85 y R.87).
