---
name: project-versioning
description: Versiones del RZ/G2UL (W5) con Semantic Versioning 2.0.0, solo en cada release oficial (salida a cliente), no por PR; 0.1.0 es el RZ/G2UL y 6.2.1 el i.MX287
metadata:
  type: project
---

**Criterio (usuario, 2026-10-08)**: el proyecto adopta **Semantic Versioning 2.0.0**. La
versión **solo sube en cada release oficial**, cuando un equipo sale a cliente para su
instalación. Entre releases **no se toca por PR**.

**Dónde está la versión** (apps, `xom.mk`, según `SDK_SUBNAME`):
- `rzg2ul` (RZ/G2UL, W5): `BUILD_VERSION=0.1.0`, `BUILD_K_VERSION=0.1.0`, `BUILD_HWID=6`,
  `BUILD_SWID=4`. Producto nuevo.
- `imx287` (Routex antiguo): `BUILD_VERSION=6.2.1`.
- Los XML de configuración por defecto llevan la versión en el nombre
  (`config/source/<BUILD_VERSION>_factory.xml` y `_oem_<OEM>.xml`, ver `config/Makefile`):
  **los del W5 son los `0.1.0_*`**; los `6.2.1_*` y `v6.*` son del i.MX287.
- Al subir la versión hay que renombrar esos XML (o desacoplar su nombre de
  `BUILD_VERSION`).

**Una sola versión para todo el W5** (CRA hilo 4, 2026-11-13, rama `routex-apps` de
meta-noxium): `DISTRO_VERSION` de `meta-routex/conf/distro/routex.conf` = `BUILD_VERSION` de
`xom.mk` = versión del paquete RAUC; la receta `routex-apps` falla si no coinciden. Al subir de
versión se cambian las dos a la vez ([[project-cra-actualizacion]], sección 10). La versión del
equipo se lee de `/etc/routex-version` (la instala `config`), **no del `registry`**; sin
`k-version` ni `BUILD_K_VERSION` (apps PR #35, fusionada el 2026-11-17).

**Cómo aplicarlo**
- Mientras sea `0.y.z` (desarrollo inicial), un cambio incompatible (formato UCI,
  consola, SNMP, webif) sube el MINOR en la siguiente release; `1.0.0` cuando la
  configuración y las interfaces queden estables frente al cliente.
- Ejemplo: la QoS nueva ([[project-qos]]) rompe el paquete `qos` y quita la QoS por VLAN:
  en la próxima release, `0.2.0` como mínimo.
- Al preparar una release, revisar lo fusionado desde la anterior para decidir
  MAJOR/MINOR/PATCH.

**i.MX287**: el código del W5 partió del de i.MX287 y el repo de apps sigue compilando
para los dos (`SDK_SUBNAME`), pero **la última release oficial del i.MX287 tiene su propio
repositorio**: lo de aquí no afecta a lo instalado. Unificarlos sería bueno pero no es necesario y es difícil
(i.MX287 en Yocto kirkstone con kernel 5.15). Los cambios del W5 pueden romper la compilación
i.MX287 de este repo (p.ej. la QoS por VLAN se quita para los dos) sin que importe; sus XML
no se tocan. **El i.MX287 no condiciona al W5** (usuario, 2026-11-13; su release está en luna,
`yocto-routex` y `sbox`): la prioridad es el W5 con el CRA, y después se decidirá si se deja
de fabricar en favor del W5 o se le pasa lo hecho.
