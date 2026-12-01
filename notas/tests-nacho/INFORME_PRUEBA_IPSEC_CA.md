**Informe: prueba de túnel IPsec con autenticación CA por SFP**  
**Fecha:** 01/12/2026 · **Estado:** pruebas funcionales superadas; pruebas de robustez y negativas en curso.  
**Resumen**  
Se ha establecido un túnel **IPsec IKEv2 con autenticación por certificados (CA)** entre dos equipos conectados directamente por SFP. El tráfico entre las dos LAN pasa cifrado por el túnel: hay ping en los dos sentidos y se accede a la web del equipo remoto a través del túnel. Todo se ha configurado **solo desde la web**, sin comandos adicionales ni cambios manuales en el cortafuegos. El log del equipo iniciador confirma el establecimiento y la autenticación mutua con certificados.  
**Entorno**  
```  
 PC ─LAN─ Router A                                       Router B ─LAN─ PC  
           LAN 192.168.10.1          SFP (WAN Ethernet)   LAN 192.168.20.2  
           sfp0 192.168.50.1  ══════════════════════════  sfp0 192.168.50.2  
           [ipsec1] ─────────── túnel IKEv2 (CA) ──────── [ipsec1]  
           iniciador                                      respondedor  
   
```  
- **Equipos:** Routex RZ/G2UL con strongSwan 5.9.14 y kernel 6.12.  
- **Enlace:** SFP a SFP a 1 Gb/s, configurado como WAN Ethernet con IP estática y sin gateway.  
- **Autenticación:** CA de prueba propia. Cada equipo tiene su certificado y su clave; las identidades IKE (`routera.test`, `routerb.test`) van en el certificado.  
- **Modo:** túnel, con interfaz XFRM `ipsec1` y ruta a la red remota por esa interfaz. Cifrado `aes128-sha256-curve25519` con DPD cada 20 s.  
**Resultados**  
  
|  |  |  |  
| - | - | - |  
| **Bloque** |  **Pruebas** |  **Resultado** |  
| Enlace SFP |  Link, IP en `sfp0`, ping entre los dos SFP |  ✅ OK |  
| Configuración generada por netmng |  `tunnel1.conf`, certificados, CA y clave privada en su sitio y con los permisos correctos |  ✅ OK |  
| strongSwan |  Plugins cargados; conexión y certificados cargados |  ✅ OK |  
| Interfaz y rutas |  `ipsec1` creada y ruta a la red remota por ella |  ✅ OK |  
| Establecimiento del túnel |  IKE_SA establecida y CHILD_SA instalada; la negociación va por `sfp0` |  ✅ OK |  
| Tráfico |  Ping LAN ↔ LAN en los dos sentidos, sin reglas extra en el cortafuegos |  ✅ OK |  
| Sin NAT dentro del túnel |  El tráfico llega con la IP real del PC de origen |  ✅ OK |  
| Cifrado |  Por el SFP solo circula tráfico IPsec; los contadores de las SA suben |  ✅ OK |  
| Web remota |  Acceso a la web del equipo remoto a través del túnel |  ✅ OK |  
| Recuperación tras desconectar el SFP |  El iniciador reintenta sin parar y el túnel se establece unos 14 s después de volver el enlace (ver log) |  ✅ OK (preliminar) |  
| MTU / rendimiento |  — |  ⏳ Pendiente |  
| Robustez restante (SFP en caliente, reinicios, persistencia) |  — |  ⏳ En curso |  
| Negativas (ID incorrecto, otra CA, cifrados distintos, etc.) |  — |  ⏳ Pendiente |  
  
   
**Evidencia en el log (router A, iniciador)**  
El log empieza con el SFP desconectado a propósito (prueba de robustez).  
**1. Arranque.** strongSwan carga los plugins necesarios (`pem`, `openssl`, `pkcs8`, `x509`, `curve25519`...), el certificado propio, el de la CA y la clave privada:  
```  
charon: loaded certificate 'CN=routera.test'  
 charon: loaded certificate 'CN=Noxium Test CA'  
 charon: loaded RSA private key  
 charon: added vici connection: conn-tun1  
   
```  
**2. Sin enlace.** El iniciador reintenta indefinidamente (`keyingtries=0`), sin bloquearse ni rendirse:  
```  
charon: giving up after 5 retransmits  
 charon: peer not responding, trying again (5/0)  
   
```  
**3. Vuelve el enlace (19:03:51) y se establece el túnel (19:04:05).** Autenticación mutua con certificados emitidos por la CA, y selectores LAN ↔ LAN:  
```  
zebra:  if_zebra_speed_update: sfp0 old speed: 4294967295 new speed: 1000  
 charon: selected proposal: IKE:AES_CBC_128/HMAC_SHA2_256_128/PRF_HMAC_SHA2_256/CURVE_25519  
 charon: received cert request for "CN=Noxium Test CA"  
 charon: authentication of 'routera.test' (myself) with RSA_EMSA_PKCS1_SHA2_256 successful  
 charon: received end entity cert "CN=routerb.test"  
 charon:   using trusted ca certificate "CN=Noxium Test CA"  
 charon: authentication of 'routerb.test' with RSA_EMSA_PKCS1_SHA2_256 successful  
 charon: IKE_SA conn-tun1[1] established between 192.168.50.1[routera.test]...192.168.50.2[routerb.test]  
 charon: selected proposal: ESP:AES_CBC_128/HMAC_SHA2_256_128/NO_EXT_SEQ  
 charon: CHILD_SA child-tun1{1} established with SPIs c860ac0e_i c9b26604_o and TS 192.168.10.0/24 === 192.168.20.0/24  
   
```  
**4. Túnel estable.** Llegan las comprobaciones DPD del otro extremo cada 20 s y se responden. El ping entre PCs no queda en el log: se comprobó en los propios PCs.  
```  
charon: parsed INFORMATIONAL request 0 [ ]  
 charon: generating INFORMATIONAL response 0 [ ]  
   
```  
**Observaciones**  
- **Cortafuegos:** no hizo falta tocarlo. El servicio abre los puertos de IKE (UDP 500/4500) al arrancar, y el ping funcionó en los dos sentidos solo con la configuración web. En el análisis previo se había anticipado que el ESP sin encapsular podía quedar bloqueado; en la práctica no ha ocurrido.  
- **Fragmentación IKE:** con certificados RSA, el mensaje de autenticación (1520 bytes) se partió en 2 fragmentos y se reensambló correctamente. Esto es relevante para redes móviles con MTU reducida.  
- **Recuperación:** tras un corte, el tiempo hasta reconectar depende del ciclo de reintentos de IKE. En el peor caso puede llegar a unos 75 s después de que vuelva el enlace; en esta prueba fueron unos 14 s.  
- **Reloj del equipo:** el equipo marcaba noviembre (sin NTP). Los certificados de prueba tienen validez desde 2020 precisamente para que esto no afecte. En campo conviene tener NTP.  
- **Sin comprobación de revocación** (`certificate status is not available`): es lo esperado, porque la CA de prueba no publica CRL ni OCSP.  
- **Librería PEM:** con esta prueba quedan validados en equipo los cambios de la librería PEM:  
  - la clave privada se escribe en formato estándar (PKCS#8) y con permisos `0600`;  
  - el certificado de la CA se guarda y se referencia correctamente en modo CA, el fallo que se corrigió.  
- **Detalles menores en el log, sin impacto:**  
  - Al arrancar, FRR avisa de que no puede instalar la ruta 192.168.20.0/24 porque `ipsec1` aún no existe; luego se instala sin problema.  
  - El túnel se inicia dos veces a la vez y strongSwan descarta el duplicado (`not establishing CHILD_SA ... due to existing duplicate`).  
  - wanvisor informa `sfp0 is up` aunque no haya enlace físico: se basa en el estado administrativo y la IP, no en el link.  
