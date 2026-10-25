---
name: feedback-idioma-codigo
description: "Comentarios del codigo en castellano (sin acentos); lo que ve el usuario (logs, ayuda, mensajes de consola y web) en ingles"
metadata:
  type: feedback
---

Norma general en las apps (y en lo que se proponga para Yocto):
- **Comentarios del código: en castellano**, sin acentos.
- **Todo lo que llega al usuario: en inglés**: mensajes de log (`syslogn`, `pam_syslog`),
  ayuda de la consola y de la webif, avisos y errores de la consola, prompts (por ejemplo
  `Challenge:` / `Response:` de `pam_noxrepair`), textos de la web.

**Why:** lo dijo el usuario el 2026-10-25, al revisar `pam_noxrepair`: había pasado los
mensajes de la plantilla a inglés y dejado los comentarios en castellano.

**How to apply:** en plantillas, propuestas y edits, escribir así desde el principio; en
revisiones, señalar los mensajes al usuario en castellano y los comentarios en inglés. Las
notas de `notas/` siguen en castellano.
