---
name: project-yubikey-dev
description: YubiKey 5C NFC de desarrollo (serie 40761513) con las claves de release, correcciones e índice de la CA dev; firma por PKCS#11 en la VM sbox-rz y release e índice probados en placa el 2026-12-09; ojo: el keyring de routex-image es la CA dev hasta la ceremonia; pendiente la segunda llave
metadata:
  type: project
---

# YubiKey de desarrollo (CRA hilo 4, fase 5)

Anexo I parte I c y f; R.192, R.193. Sale de la fase 5 de [[project-cra-actualizacion]] (§19),
que se había probado solo con SoftHSM2. Procedimiento de referencia: `fotas/pki/LEEME` de apps.

## La llave (2026-12-09)

- **YubiKey 5C NFC, serie 40761513, firmware 5.8.0** (admite Ed25519 en PIV: sirve también para
  la clave de reparación del reto `noxrepair-v1` si se quiere). No es FIPS: para producción sigue
  sin decidir entre la 5 FIPS y la 5 NFC (lo que pida ENEL). Viene otra en camino.
- Vive en **FOX-PC-05** (mesa de trabajo), no en luna (armario de servidores): con
  `--touch-policy ALWAYS` cada firma exige tocarla donde esté enchufada.
- Preparación: USB solo FIDO y CCID (OTP fuera), NFC desactivado entero; PIV con PIN y PUK
  cambiados, clave de gestión AES192 generada y protegida por el PIN (`--generate --protect`);
  PIN de FIDO2 puesto. Los PIN, en el gestor de contraseñas del usuario.
- `ykman` en Windows: paquete winget **`Yubico.YubiKeyManagerCLI`** (5.9.x). `Yubico.YubikeyManager`
  es la GUI vieja 1.2.6, sin `ykman` en el PATH: no usar.

## Claves y certificados

ECCP256, `--pin-policy ALWAYS --touch-policy ALWAYS`, generadas en la llave. CSR con `ykman piv
certificates request -s "CN=...,O=Noxium"` (formato RFC 4514; el `/O=.../CN=...` del LEEME no se ha
probado con `ykman`). Firmados con `mkcert.sh` y la CA de desarrollo (3 años, hasta 2029-12-08):

| Slot | ID PKCS#11 | CN | EKU |
|---|---|---|---|
| 9c | `%02` | Routex W5 release DESARROLLO yk40761513 | codeSigning + `.50.100.2` |
| 82 | `%05` | Routex W5 corrections DESARROLLO yk40761513 | codeSigning + `.50.100.3` |
| 83 | `%06` | Routex W5 index DESARROLLO yk40761513 | `.50.100.1` |

CSR y certificados en luna `/home/noxium/rauc-claves-dev/yk40761513/`; certificados también en
`/home/noxium/rauc-pruebas/yk40761513/` y en FOX-PC-05 `%USERPROFILE%\yubikey-dev`. No cambia nada
en meta-noxium: `routex-image-dev` ya confía en la CA de desarrollo y bitbake sigue firmando con
`dev-firma-2` (el bundle del hilo 6 fase 4, `20261209132748`, no se ve afectado).

## Firma en la VM sbox-rz

- La llave se pasa a la VM solo mientras se firma (Windows deja de verla):
  `VBoxManage controlvm sbox-rz usbattach 2d38f08f-77df-4926-a9f9-2449dff999d4` y `usbdetach`
  (UUID de `VBoxManage list usbhost`; VirtualBox 7.2 sin Extension Pack, EHCI de la VM basta).
- En la VM (Ubuntu 24.04): `rauc` 1.11.3, `pcscd`, `ykcs11`, `opensc`, `libengine-pkcs11-openssl`.
- **polkit**: pcscd rechaza a quien entra por `ssh` ("NOT authorized for action: access_pcsc").
  Regla `/etc/polkit-1/rules.d/50-pcscd-noxium.rules` que permite `org.debian.pcsc-lite.access_pcsc`
  y `access_card` solo a `noxium`.
- Módulo `RAUC_PKCS11_MODULE=/usr/lib/x86_64-linux-gnu/libykcs11.so` (el del LEEME; con
  `opensc-pkcs11.so` también firma). URI `pkcs11:id=%02;type=private` (release) y `id=%06` (índice).
- Con `pin-policy ALWAYS` cada firma vuelve a pedir el PIN ("Enter PKCS#11 key PIN for ...")
  aunque esté `RAUC_PKCS11_PIN`: hay que escribirlo y tocar la llave. **Si no se toca en unos 15 s,
  `ykcs11` devuelve "User not logged in"**: parece un problema de PIN y no lo es. El "expecting an
  rsa key" de OpenSSL es ruido.
- Script `firmar.sh [bundle] [serial] [directorio]` (en `/home/noxium/yk-prueba/` de la VM y copia
  en luna): lee el PIN con `read -s` y llama a `mkrelease.sh` con `-K dev-ca.cert.pem`.
- Ojo al escribir el PIN: si una pregunta no lee (OpenSC a veces no lo necesita), lo tecleado sale
  en pantalla y acaba en el shell.

## Probado (2026-12-09)

`mkrelease.sh` con la llave sobre el bundle dev de la fase 4: `routex-w5-0.1.0.raucb` firmado por
`release DESARROLLO yk40761513` (EKU `.2`, verificado con RAUC y `check-purpose=codesign` contra la
CA dev) e índice `routex-w5.index.p7` (serial 2026120901, firmante `index DESARROLLO yk40761513`,
EKU `.1`, CMS verificado); `SHA256SUMS` correcto. En luna `/home/noxium/rauc-pruebas/yk40761513/release/`.

**En placa (2026-12-09, usuario), OK** (equipo con suelo 2 de las pruebas de la fase 5):
- La 0.1.0 anterior (svn 0) rechazada por la web: "below the security floor 2"; el historial ya
  apunta el firmante (`signer="... yk40761513"`) también en los rechazos.
- Variante con `mkvariant.sh` de la fase 5 (0.1.1, svn 2, mismo build `20261209132748`; en luna
  `.../yk40761513/bundle-svn2.raucb`) refirmada con la llave (`release-svn2/`, índice serial
  2026120902): instalada por la web en la ranura B, arranque y marcada buena a los 10 min
  (`complete OK`); "Security level 2 (floor 2)".
- Índice firmado con el slot 83 en el SFTP de `boxserver`: `upgrade check` lo acepta ("update
  available: 0.1.1"; sale porque `mkvariant.sh` no toca `os-release` y el equipo dice 0.1.0, como
  en la fase 5).
- El rechazo con `routex-image` no se puede probar aún: su keyring es la CA de desarrollo (abajo).

## Keyring de producción = CA de desarrollo (bloquea la primera release)

`meta-noxium/meta-routex/recipes-core/rauc/files/ca.cert.pem` (keyring de `routex-image`) es hoy el
mismo certificado que `ca-dev.cert.pem` y `rauc-claves-dev/dev-ca.cert.pem` (`Routex W5 RAUC CA
DESARROLLO`, SHA-256 `4C468DFD…C19BBB`; comprobado el 2026-12-09): es el marcador hasta la ceremonia.
Mientras tanto `routex-image` acepta cualquier bundle firmado con claves de desarrollo (de fichero o
de esta llave). Antes de la primera release hay que sustituirlo por las dos CA raíz de la ceremonia
(principal y reserva) y comprobar en placa que `routex-image` rechaza un bundle dev.

## Falta

- Cambiar el PIN de PIV (pudo quedar a la vista en una salida del diagnóstico).
- LEEME de `fotas/pki` actualizado con todo lo anterior en la rama `leeme-yubikey` de apps
  (`287182a`, 2026-12-09; worktree en la VM `/home/noxium/sbox/apps-leeme`): PR abierta, falta
  fusionarla (y después `git worktree remove`).
- Segunda llave: igual con su número de serie en el CN. Decidir si es de desarrollo o de
  producción.
- Producción: decidir el modelo (5 FIPS o 5 NFC), la estación de firma y la ceremonia real con dos CA.
