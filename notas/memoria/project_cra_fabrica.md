---
name: project-cra-fabrica
description: CRA hilo 7, registro y vuelta a fábrica — entradas que salen del hilo 1: botón de zcrond (pulsación corta que libera la serie, larga que carga oem.xml), condiciones para que la vuelta a fábrica cumpla (letras b y m) y propuesta; sin empezar
metadata:
  type: project
---

**Estado (2026-10-26): sin empezar; solo entradas.** Hilo 7 de [[project-cra]] (letras l, m;
R.159-165). Sale del hilo 1 ([[project-cra-credenciales]]). Los logs de cuentas están en
[[project-cra-roles]].

## Botón (`zcrond/source/button.c`)

- Pulsación de 0,3 a 2,5 s: libera el puerto serie para la consola. Herencia de los módems sin
  Ethernet; en el W5 la consola es siempre SSH y `ttySC0` es interno: **quitarla en este
  producto**.
- De 5 a 10 s: carga `oem.xml` (`parameters manufacturer`) y reinicia.

## Vuelta a fábrica

Aceptable, y el CRA la espera (letra b, volver al estado original), si:
- Lleva a la contraseña de la etiqueta (el hash de `routex` del `registry`, que no se borra) y
  nunca a una común; `support` y root quedan bloqueados. Hoy ya es así con `netmng users`:
  `routex` sin hash en UCI usa el del `registry`.
- No reabre el acceso de producción: `provisioned` está en el `registry`.
- Borra secretos, claves, cuentas creadas y logs (letra m).
- Riesgo que queda: disponibilidad, con acceso físico. Propuesta: pulsación de 10 s o más con
  aviso por LED; mandar el evento al syslog remoto antes de borrar; opcional, botón
  configurable por el administrador (habilitado, solo reinicio o deshabilitado).

## Vuelta a fábrica real (usuario, 2026-12-15)

Hasta ahora "factory" es volver a la configuración `oem`. Falta llevar el equipo a
`factory.xml` borrando los secretos de usuario, logs, etc. Idea del usuario: una pulsación
extra prolongada del botón de gestión, y de paso quitar la parte de consola serie del botón,
que no tiene sentido en el W5. Con la fase 6 del hilo 6 ([[project-cra-servicios]]) los
secretos van con `cry.key` del equipo (`/data/ssl-private`): decidir si la vuelta a fábrica
real la regenera (deja ilegible todo lo anterior) y qué pasa con la frase guardada de los
`.nox` y el `oem-source` de `provision oem`.
