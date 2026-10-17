---
name: project-webif-help
description: Ayuda de cada página de la webif en Markdown (help/<página>.md), cargada bajo demanda en un panel lateral; mecanismo + QoS fusionados (PR #18), resto de páginas en rama webif-help-pages; todo probado en placa 2026-10-17; base del manual
metadata:
  type: project
---

**Estado (2026-10-17):** mecanismo + piloto QoS **fusionados** (PR #18, merge `7030f63`).
El resto de páginas en la rama `webif-help-pages` (`dd839ed`, desde `7030f63`), **PR por
abrir**. Las dos partes **probadas en placa** por el usuario (se ve y funciona bien). No la
pide ningún R.xx: es usabilidad y la base del manual del equipo.

Páginas con ayuda: `qos-settings`, `log-syslog`, `log-kernel`, `network-dhcp6`,
`network-wan` (solo Ethernet, lo único que tenía texto), `protocols-pathvisor`,
`protocols-routing`, `vpn-gre` y `vpn-ipsec`. `command.sh` no cuenta: su `<p>` es un
mensaje de estado. En la migración, rutas estáticas y GRE pasaron a decir DOWN **o
DEGRADED** (el texto viejo era anterior a la PR #12 de pathvisor).

**Objetivo (usuario):** páginas limpias y minimalistas, sin texto explicativo; la ayuda
solo se descarga si se pide, y en Markdown para servir de base al manual.

## Cómo funciona

- Texto en `webif/files/www/help/<página>.md`, mismo nombre que el CGI
  (`qos-settings.sh` → `qos-settings.md`). Va en el paquete por el `cp -a files/.` del
  Makefile.
- `header()` (`usr/lib/webif/webif.sh`) mira si existe `/www/help/<página>.md` (a partir de
  `SCRIPT_NAME`) y, solo entonces, añade un `<li class="help-link">` "Help" a la derecha del
  submenú y una función mínima `help_open()`. Sin `.md`, la página no cambia.
- Al pulsar, `help_open()` carga `/js/help.js` (una vez) y este pide el `.md` con
  `fetch(..., {cache: 'no-cache'})` (ETag: luego basta un 304) y lo pinta en un
  `<aside id="help-panel">`. Esc o el propio enlace lo cierran. Pantalla ancha
  (≥ 64em): la página se aparta (`body.help-on #container` con margen); estrecha: el
  panel la tapa. Sin JavaScript, el enlace abre el `.md` en crudo.
- `help.js` lleva su propio Markdown reducido (sin librerías): `#`..`####` (con
  `id="help-<slug>"`), párrafos, listas `-`/`*`/`1.` de un nivel (las líneas sangradas
  siguen el elemento), tablas con `|`, bloques ```` ``` ````, notas `>`, `**negrita**`,
  `*cursiva*`/`_cursiva_` (no toca `lan_0` ni `snake_case`), `` `código` ``, enlaces e
  imágenes. Escapa todo el HTML del texto y neutraliza `javascript:`/`data:` en enlaces.
- Estilos del panel en `www/themes/active/webif.css` (bloque "page help").
- `lighttpd.conf`: `.md` → `text/markdown; charset=utf-8` (comprimido por `mod_deflate`,
  que coge `text/`). **Tras instalar, reiniciar lighttpd.**

## Al escribir la ayuda de una página

- Encabezados `##` iguales a los `<h3>` de la página (QoS, Classes, WAN Queues, Rules...),
  en inglés como la interfaz; cada campo en lista con su nombre en negrita, rangos y
  valores por defecto, sacados del código (`revalidate`, `placeholder`) o de las notas
  del tema; no afirmar lo que no se vea ahí.
- **Sin listas anidadas**: `help.js` toma la línea sangrada como continuación del
  elemento anterior. Para opciones de un campo, frase con *cursivas* o lista aparte.
- Quitar de la página los `<p>` explicativos y las coletillas entre paréntesis junto a
  los campos; dejar solo unidades en las cabeceras ("Upload (kbit/s)").
- Ejemplo de referencia: `www/help/qos-settings.md`.

## Pendiente

- Fusionar `webif-help-pages` (lo decide el usuario).
- Ayuda de las páginas que no tenían texto (el resto de WAN, LAN, cortafuegos...), a
  medida que se toquen.
- `common.awk`/`form.awk` aún generan el `blockquote.settings-help` viejo (`helpitem`,
  `helplink`, `end_form()`); ninguna página lo usa y sus estilos ya se quitaron. Se puede
  borrar.
- Manual: unir los `.md` en el orden del menú (`##WEBIF:name:...` de cada CGI) y sacar
  PDF/Word con pandoc.
- En el móvil el panel sale cortado por la derecha: la propia webif es más ancha que la
  pantalla (tablas). Problema previo de la webif, no del panel.
