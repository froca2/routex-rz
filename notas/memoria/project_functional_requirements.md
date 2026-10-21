---
name: project-functional-requirements
description: "Lista de requisitos del cliente (ENEL) para el Routex RZ/G2UL (R.49..R.195) — red, QoS, seguridad, AAA, operación, logs, endurecimiento y criptografía; estado solo de lo verificado"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-22T15:06:04.812Z
---

Requisitos funcionales básicos que debe cumplir el equipo (entregados por el usuario el
2026-09-22). Estado: solo se anota lo verificado en sesión; el resto **no está auditado**.

**6.2.1 Network protocols**
- R.49 IPv4 e IPv6.
- R.50 L2TPv3 (encapsulado de tráfico L2 sobre IP).
- R.51 GRE.
- R.52 IEEE 802.1Q.
- R.53 Virtual Bridged LANs.
- R.54 OSPF para IPv4 e IPv6.
- R.55 BGPv4 para IPv4 e IPv6.
- R.56 DHCP IPv4 e IPv6, como servidor, relay o cliente.
- R.57 NTPv4 con autenticación — **hecho y probado** (claves simétricas SHA1/MD5 del ntpd
  de busybox), ver [[project-ntp-auth]].
- R.58 ICMP IPv4 e IPv6.
- R.59 SNMPv3 para monitorización y configuración.
- R.60 Segmentación: varias tablas de rutado separadas (VPN/VRF) con espacios de direcciones
  solapados en el mismo equipo.

**6.2.2 QoS**
- R.63 Mínimo 4 clases de servicio con marcado DSCP o 802.1p. **Verificado en placa
  2026-10-09** (4 clases por DSCP, PR #15), ver [[project-qos]].
- R.64 Una cola de prioridad y tres WFQ. **Verificado en placa 2026-10-09**: reparto
  medido 49,6/30,1/19,5 % frente a 50/30/20 y prioridad con tope; ver [[project-qos]].
- R.65 QoS multi-bearer en 4G/LTE/5G según 3GPP (varios bearers simultáneos).

**6.3 Security**
- R.66 Firewall por parámetros de capa de red y/o transporte.
- R.67 Túneles IPsec con ESPv3. R.68 IKEv2. R.69 Autenticación IPsec por PSK y certificados.
- R.70 Cifrado plano de usuario y control: al menos AES-128, AES-256 o superior.
- R.71 Autenticación: al menos SHA256, SHA384, SHA512 o superior.
- R.72 Root of trust hardware para autenticidad de hardware y software.
- R.74 Monitor de túnel/interfaz (latencia, disponibilidad extremo a extremo) con acciones
  por umbral, p.ej. cambiar el tráfico de camino. **Verificado en placa 2026-10-07**
  (pathvisor, PR #10-#13): disponibilidad por icmp/tcp/BFD, latencia y pérdida con
  umbrales, cambio de camino por estáticas y por rutas de túnel IPsec, reinicio de IPsec.
  Ver [[project-pathvisor]].
- R.67-R.69: un túnel IPsec IKEv2 con PSK verificado de punta a punta en placa
  (2026-10-07, interfaces XFRM); certificados sin verificar. Ver [[project-ipsec]].
- R.75 IEEE 802.1X en puertos de acceso.
- R.76 Filtros IPv4/IPv6 con ACL. R.77 Filtros de control de acceso de gestión.
- R.78 Gestión in-band y out-of-band.
- R.79 Perfiles de usuario, control estricto de login y ámbito de comandos.
- R.80 SSHv2. R.81 SFTP o similar.
- R.82 Seguridad "state of the art" (genérico).

**6.4 Configuración y operación** (R.83-85, R.87 y R.89-92 entregados el 2026-10-21)
- R.83 Aprovisionamiento casi sin intervención (*near zero-touch*) con el plano de gestión:
  instalación con la configuración mínima o con un arranque inicial (*bootstrap*) desde
  fábrica, que al encender y conectar abra la comunicación con el plano de gestión,
  preferiblemente con IP dinámica. El operario de campo, sin formación, solo inserta la SIM,
  inserta una memoria USB y enciende.
- R.84 Con la SIM puesta y el equipo encendido, se conecta a la red por la que se hace toda
  la configuración inicial y la puesta en marcha.
- R.85 Gestionable por SNMP desde el NMS actual del cliente: diagnóstico, gestión remota de
  la configuración y de versiones, por equipo o por grupos de equipos.
- R.86 Si el AAA central no responde, login local con usuario y contraseña.
- R.87 (Valorable; solo parámetros básicos) Programabilidad abierta con protocolos
  estándar para automatizar: NETCONF, RESTCONF, YANG del IETF.
- R.88 Cliente AAA: RADIUS o TACACS+.
- R.89 Los objetos MIB para la gestión remota completa por SNMP se acuerdan con ENEL en el
  suministro (aclaración: solo parámetros básicos).
- R.90 Manual de instalación sencillo (papel o enlace): métodos de instalación,
  interconexiones, significado de los LED y cómo comprobar que funciona.
- R.91 Equipo preparado para instalarse con las menos herramientas posibles.
- R.92 (Valorable) Entorno para alojar con seguridad aplicaciones ligeras de terceros sobre
  docker, con acceso a los recursos de red del equipo.

**8.2.1 Identificación, autenticación y autorización** (entregado el 2026-10-21)
- R.155 Integración con el proveedor central de autenticación de ENEL o su consola de
  gestión, a través de su AAA central (alta, baja, gestión de contraseñas...), con al menos
  autenticación por contraseña para todas las cuentas (personales, no personales y de
  administración).
- R.156 Política de contraseñas configurable para la autenticación local:
  1. Longitud mínima configurable de al menos 12 caracteres en cuentas personales y 14 en
     las de administración.
  2. Complejidad: mayúsculas, minúsculas, números y caracteres especiales.
  3. Historial: impedir reutilizar contraseñas.
  4. Validez: caducidad configurable.
- R.157 Bloqueo temporal de cuentas locales tras N intentos fallidos seguidos, configurable:
  umbral (por ejemplo ≤ 10), ventana de observación (por ejemplo ≤ 15 min) y duración del
  bloqueo (por ejemplo ≥ 15 min).
- R.158 Las sesiones interactivas se cortan solas tras un tiempo de inactividad
  configurable (por ejemplo 30 min).

**8.2.2 Gestión de logs** (entregado el 2026-10-21)
- R.159 Logs de seguridad y auditoría, al menos de: reinicios y apagados; errores o fallos
  del sistema; arranque y parada de servicios y procesos; acceso, borrado o edición de logs
  y de la configuración; instalación, cambio de versión o desinstalación de software o
  firmware; autenticación y accesos no autorizados.
- R.160 Formato estándar compatible con syslog, con al menos: hora (UTC), usuario o nombre
  de la aplicación, dirección de red de origen y de destino, MSGID, actividad (login,
  logoff...) y su detalle o resultado (permitido, denegado).
- R.161 Proteger los registros frente a modificación o borrado no autorizados.
- R.162 No incluir en los logs información sensible: credenciales, tokens de acceso o de
  sesión, datos personales (salvo el identificador de usuario necesario para la seguridad)
  ni claves o secretos.
- R.163 Retención y nivel de detalle de los logs configurables (por ejemplo, de 48 horas a
  una semana).
- R.164 Proteger los logs en tránsito con protocolos seguros y no obsoletos y, si el equipo
  lo permite, también en reposo.
- R.165 Enviar eventos de seguridad, directamente o por colectores intermedios, al SIEM de
  ENEL, al menos: falta de comunicación, intentos de login inválidos y accesos no
  autorizados, y fallo del propio registro de seguridad.

**8.2.6 Endurecimiento** (entregado el 2026-10-21)
- R.182 Entregar a ENEL los procedimientos y actividades de endurecimiento hechos o
  previstos para lo suministrado.
- R.183 Quitar físicamente el hardware innecesario (por ejemplo, puertos de depuración); si
  no se puede, desactivarlo por software.
- R.184 Poder desactivar o no activar cualquier función, servicio o componente que no haga
  falta: servicios de gestión no usados, servicios y protocolos de red no usados,
  interfaces de comunicación no usadas (lógicas o físicas) y paquetes opcionales.
- R.185 Poder desactivar o borrar todas las cuentas locales predefinidas.

**8.2.7 Criptografía** (entregado el 2026-10-21)
- R.188 Algoritmos y protocolos criptográficos no obsoletos en el momento del suministro.
- R.189 Autenticación del servidor en toda conexión (TLS y conexiones con los sistemas
  centrales) con certificados de una PKI de ENEL o contratada por ENEL.
- R.190 Autenticación mutua al menos en el acceso remoto de administración (por ejemplo
  mTLS).
- R.191 Protocolos y algoritmos de cifrado estándar.
- R.192 Gestión segura de las claves: confidencialidad e integridad de todo secreto en
  reposo, en tránsito y en uso; integridad comprobada con MAC o firmas; secretos en claro
  solo el tiempo imprescindible y borrados de la RAM; nadie debe conocer en claro claves
  simétricas ni privadas; comprobar formato y origen antes de usar material de claves; hora
  fiable (UTC) en los datos firmados; validar las claves públicas (prueba de posesión o
  PKI); generador aleatorio aprobado y certificado con al menos los bits de seguridad de la
  clave.
- R.193 Certificados y claves emitidos, gestionados y validados con protocolos estándar
  (EST, CRL...) y guardados de forma segura (TPM, HSM).
- R.194 Módulos y protocolos para integrarse con una PKI.
- R.195 Certificados X.509 v3 o superior.

**Why:** es la lista contra la que se valida el producto; los números R.xx son como se
referencia cada requisito con el cliente.

**How to apply:** al trabajar en una funcionalidad, citar el R.xx que cubre y actualizar aquí
su estado solo cuando esté verificado. R.83-85, R.87 y R.89-R.195 llegaron el 2026-10-21
(se habían quedado fuera por error); R.73 sigue sin estar, y hay más huecos en la
numeración (R.93-R.154, R.166-R.181, R.186-R.187). Reparto de los de seguridad entre los
hilos del CRA en [[project-cra]].
