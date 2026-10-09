---
name: project-functional-requirements
description: "Lista de requisitos funcionales del cliente para el equipo Routex RZ/G2UL (R.49..R.88) — red, QoS, seguridad y AAA; estado solo de lo verificado"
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

**6.4 Configuración y operación**
- R.86 Si el AAA central no responde, login local con usuario y contraseña.
- R.88 Cliente AAA: RADIUS o TACACS+.

**Why:** es la lista contra la que se valida el producto; los números R.xx son como se
referencia cada requisito con el cliente.

**How to apply:** al trabajar en una funcionalidad, citar el R.xx que cubre y actualizar aquí
su estado solo cuando esté verificado. Notar que R.73, R.83-85 y R.87 no están en la lista
recibida (hay huecos en la numeración).
