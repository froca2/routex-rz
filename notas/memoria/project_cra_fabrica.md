---
name: project-cra-fabrica
description: CRA hilo 7, registro y vuelta a fábrica — fase 1 (vuelta a fábrica real por botón, consola y web; botón con tiempos y LED; system.button) probada en placa y apps #52 fusionada y meta-noxium #23 (2026-12-17), con tres arreglos de la prueba (salud de la ranura sin WAN, mTLS tras importar, aviso de importar); fase 2a (log guardado en trozos cifrados, retención, volcado al apagar, historial de ranuras) probada en placa y apps #53 y meta-noxium #24 fusionadas (2026-12-18); siguen 2b (formato y SIEM) y 2c (eventos)
metadata:
  type: project
---

**Estado (2026-12-18): fase 2a cerrada**: apps #53 fusionada (`main` `042af2a`) y meta-noxium
#24 (`logging`, K19syslog-store + SRCREV `042af2a`, `branch=main`) fusionada en `routex-apps`
(`044d0ef`). Siguiente: **2b (formato y SIEM: L9-L11, L13-L15; P1 = número de serie como
HOSTNAME, P3 = `anon` con aviso)** y luego **2c (eventos: L12, L16 con lecturas, L17)**.
Fase 1 cerrada el 2026-12-17 (apps #52, meta-noxium #23, `05ef3df`).
Hilo 7 de [[project-cra]] (letras b, l, m; R.159-165, R.184). Propuesta aprobada el
2026-12-15 (P1-P13; el detalle quedó en las notas compartidas de la sesión, `hilo7-diseno.md`,
`hilo7-prueba-en-placa.md` y `hilo7-prs.md`). Los logs de cuentas están en
[[project-cra-roles]].

## Fase 1: qué hace

- **Orden** (`parameters factory-reset <origen>`): registra `FACTORY_RESET` (LOG_WARNING,
  también al syslog remoto), deja `/data/.factory-reset` y quien llama reinicia. Canales:
  botón 20-30 s (`button`), consola `factory-reset` y web System > Shutdown > factory
  (`console:`/`web:<usuario>@<ip>`; solo admin, tecleando `ERASE`; operator rechazado).
- **Borrado en el arranque** (`parameters wipe` desde `routex-parameters.init`, antes de los
  demonios; idempotente, si se va la luz se repite): lista blanca de `/data` (`registry`
  siempre 0600, `factory.xml`, `upgrade/{floor,svn-A,svn-B,fixes.done}`, `rauc`, `urandom`,
  `timestamp`, dropbear y el certificado web si es el autofirmado); `cry.key` y clave SFTP
  nuevas (borrado criptográfico); `nox/` y `dhcpcd/` vacíos; `upgrade/history` e `in/`
  fuera; ficheros con secretos de la raíz en las dos ranuras; cuentas de usuario
  bloqueadas; FITRIM. Después `startup` = `factory.xml` y `oem.xml` de la imagen.
- **P2 (usuario)**: se conserva la clave de host de dropbear (no invalida `provision done`);
  el certificado web solo se regenera si era importado.
- **Constancia**: `/data/factory-reset.last` (sin secretos); el arranque lo pasa al log y
  `provision status` dice `factory-reset <origen y horas>` o `never`.
- **Botón** (`zcrond/source/button.c`): <5 s nada, 5-10 s OEM, 10-20 s nada, 20-30 s fábrica
  real, >30 s cancela; aviso por LED (`sys.button_stage`, zled). El prototipo solo tiene el
  LED RUN verde. Suelta tras 300 ms seguidos sin pulsar: un rebote cortaba la medida (30 s
  medidos como 8,6 s y cargó la OEM). Fuera la consola serie del botón.
- **`system.button on|oem|off`** (R.184): consola `device`, web System > Settings (Front
  Button) y XML; se lee en cada pulsación (no hace falta relanzar zcrond). Sin la opción, `on`.

## Arreglos que salieron en la prueba (en la #52)

- **Salud de la ranura A/B sin WAN** (zinit): una configuración sin APN (la de fábrica o una
  OEM sin APN) hacía fallar wanvisor cada ~4 min, zinit no marcaba nunca la ranura y los
  reinicios agotaban `BOOT_x_LEFT`: vuelta a la otra ranura (pasó dos veces). Ahora la caída
  de wanvisor con `pshmem->wan.restarts > 0` no cuenta ("not counted for the A/B slot
  health"); reinicios iguales. Probado: ranura marcada a los 10 min sin APN.
- **mTLS tras importar** (websess + zinit): websess leía `mtls` de UCI en cada petición y
  lighttpd solo pide certificado al relanzarse; importar un `.nox` con mTLS tras la vuelta a
  fábrica cerraba la sesión y no dejaba entrar hasta reiniciar por otra vía. Ahora zinit
  escribe `/run/websess-mtls` (`off|cn|upn`) al configurar lighttpd (arranque y "Apply" de la
  web) y websess usa ese.
- **Aviso tras importar** (webif `command.sh`): "Save Configuration and Reboot" parecía un
  botón; ahora dice dónde está cada acción y corrige "efect".

## Para recordar

- Importar por web no reinicia: cuentas y lighttpd (CA de clientes) se aplican al arrancar.
  Tras importar hay que guardar y reiniciar.
- Tras la OEM solo existe el usuario `routex`.
- Firefox recuerda el certificado de cliente elegido y no deja cambiar de usuario (Edge
  pregunta): desmarcar "Remember this decision", limpiar "Active logins" o ventana privada.

## Menores sin decidir

1. `wiped=1970-01-01T00:00:0xZ(unsynced)`: en S05 aún no hay hora; usar `/data/timestamp`
   o quitar la hora del borrado.
2. La otra ranura conserva los nombres de usuario en `passwd` (bloqueados, sin /home):
   ¿quitar las entradas?
3. `routex` bloqueado en la otra ranura: comprobar que se regenera al arrancar de ella.
4. En la imagen dev, `dev` lee `cry.key` (0600); comprobar en producción.
5. "no daemon failures for 600 secs" es inexacto cuando hubo caídas de wanvisor no contadas.
6. Una línea en la ayuda sobre Firefox y el certificado de cliente.

## Fase 2a (registro, letra l; R.159, R.161, R.163, R.164): qué hace

Diseño L1-L19 / P1-P8 aprobado el 2026-12-17 en las notas compartidas de la sesión
(`hilo7-fase2-diseno.md`, `hilo7-fase2-prueba.md`, `hilo7-fase2-prs.md`, `pfmeter.md`).
Tres PR seguidas: 2a persistencia + historial, 2b formato y SIEM, 2c eventos.

- **Trozos cifrados** `sys.NNNNNN.log` (AES-256-GCM, clave del equipo, 0600) en
  `/data/nox/log`: cada rotación de rsyslog (64 KB, `rotation.sizeLimitCommand` =
  `syslogstore rotate`) y cada volcado van a un trozo nuevo; `first`/`seq` detectan huecos
  (`LOG_GAP` al arrancar). Si no se puede guardar, `LOG_STORE_FAIL` y rsyslog sigue (si el
  comando falla, rsyslog desactiva la acción: por eso `syslogstore` siempre vacía el fichero).
- **Retención**: `syslog.local.retention` 48-2160 h (168) y `max_size` 1-256 MB (32);
  por tiempo solo con hora fiable. Consola (`retention`, `max-size`), web y XML. Migración
  `level -> log_level`, fuera `log_size` (se apunta en cada arranque hasta guardar
  `startup.xml`: migra en memoria).
- **Volcado** en `sys_reboot`, `sys_halt`, POWER_FAIL (la hora primero) y `K19syslog-store`
  (rc0/rc6, antes de K20syslog; meta-noxium), con marca `clean` del motivo:
  `SYS_BOOT slot= fw= previous_shutdown=reboot|halt|power_fail|shutdown|unclean emmc_life=
  emmc_pre_eol=` (zinit; `EMMC_WEAR` si sube PRE_EOL).
- **Historial de ranuras** (`/data/upgrade/booted`): `switch` (cambio sin pending, con
  BOOT_ORDER y contadores) y `marked` (primera marca sin pending); `FW_<evento>` en el syslog.
- **`syslogread`** `-b`, `-h <n>`, `-s` (sale con 1 si hay huecos o fallos), `-f`/`-F`;
  web Logs > Syslog con rango boot/day/all. Fuera `syslogsave/restore/clear` y
  `syslog-compact`.
- **Supercondensador** (TPS3840DL40, umbral 4,0 V; herramienta `pfmeter`): 2,4 s útiles en
  reposo y 1,36 s con carga; 64 KB + fsync en 28-61 ms. En placa, con carga, la última línea
  se guarda 13 ms antes del POWER_FAIL y llega a guardarse la parada.
- **Desgaste de la eMMC** (Kioxia 4 GB, medido): `/data` ~32 MB/día, casi todo de
  `/data/timestamp` (cada ~2 min). **`timestamp` cada hora** (decidido el 2026-12-18):
  `set_hw_clock_periodic()` en la sincronización NTP y la de red móvil solo lo reescribe si
  la última escritura tiene más de una hora (mtime) o está en el futuro; reinicio, apagado,
  POWER_FAIL y la hora de la web siempre. Probado en placa (zcrond; wanvisor solo
  compilado). Apps #54 (`main` `f82a47e`) y meta-noxium #25 (`srcrev-timestamp`) fusionadas.

Probado en placa el 2026-12-18 (pasos 0-12; el 5, apagado sucio, solo en el primer arranque:
sin sysrq y el watchdog actual tarda más de 14 min). Tres arreglos de la prueba: rsyslog con
la configuración de serie en una ranura recién instalada (se reinicia en el arranque si cambia
la base), `int` y no `integer` en `revalidate`, y `syslogread` sin el aviso genérico de `cry`.
Para la 2b, vistos: la web de syslog ofrece `cert` pero el código espera `certvalid`; guarda
remote sin `enable`; la MIB SNMP usa `syslog.@setting[0]`, que no existe; `mod_status.c`
busca `syslogd`.

## Fase 2: hallazgos de la prueba de la fase 1 (resueltos en la 2a)

- **`upgradefw history`**: `marked` sin `pending` no deja línea, y un cambio de ranura no
  pedido (vuelta a la otra por intentos agotados) no se registra. Decidido arreglarlo aquí.
- **`sys.log`**: la rotación de rsyslog (8 KB, `rotateScript` = `cry file cipher`)
  **sobrescribe** `sys.log`, así que `syslogread` guarda unos 16 KB y lo que va entre la
  última rotación y un reinicio se pierde (se perdieron los logs de la OEM y de la
  importación). Propuesta: varios trozos y volcar antes de los reinicios deliberados
  (`sys_reboot`, botón, factory-reset).
