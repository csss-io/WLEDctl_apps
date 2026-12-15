# WLEDctl: descargas

WLEDctl controla matrices LED con [WLED](https://kno.wled.ge) (paneles de 16×16, solos o varios juntos formando una
pantalla) desde el navegador del ordenador o del móvil: textos que cruzan la pantalla, efectos, imágenes y GIF,
escenas y animaciones que se programan a una hora.

Aquí están **las apps para Windows y Mac**, gratis. El código fuente no es público.

## Descargar

En [Releases](../../releases/latest), la última versión:

| Sistema | Fichero |
|---|---|
| Windows 10 u 11 (64 bits) | `wledctl-X.Y.Z-windows-x64-instalador.exe` (recomendado) o `wledctl-X.Y.Z-windows-x64.zip` (sin instalar) |
| Mac con Apple Silicon (M1 o posterior) | `wledctl-X.Y.Z-mac-arm64.dmg` |
| Mac con procesador Intel | `wledctl-X.Y.Z-mac-x86_64.dmg` |

## Instalar

**Windows.** Abre el instalador. No pide administrador: se instala solo para tu usuario. Como aún no está firmado
con un certificado de Microsoft, la primera vez Windows avisa con «Windows protegió su PC»: pulsa **Más
información → Ejecutar de todas formas**. La app se actualiza sola desde la web (Ajustes → Estado) cuando sale una
versión nueva.

**Mac.** Abre el `.dmg` y arrastra wledctl a Aplicaciones. Como aún no está firmada por Apple, la primera vez macOS
dice que «no ha podido verificar que wledctl no contenga software malicioso»:

1. Pulsa **Aceptar** (no «Trasladar a la papelera»).
2. Ve a **Ajustes del Sistema → Privacidad y seguridad** y baja hasta «Seguridad»: sale «Se ha bloqueado el uso de
   wledctl». Pulsa **Abrir igualmente** y pon tu contraseña.
3. Vuelve a abrir wledctl y, en el aviso, pulsa **Abrir igualmente**.

Solo hace falta la primera vez. Después, la app se actualiza sola desde la web (Ajustes → Estado) cuando sale una
versión nueva, sin volver a pasar por Privacidad y seguridad, siempre que esté en **Aplicaciones** (si la abres
directamente desde el `.dmg` o desde Descargas, solo avisa).

Al abrirla aparece un icono junto al reloj (Windows) o en la barra de menús (Mac) y se abre en su propia ventana
(con Edge, que viene en Windows, o Chrome; si no hay ninguno, en el navegador). La
primera vez pide crear tu usuario. Desde el menú del icono sale la dirección para entrar desde el móvil (en la
misma wifi).

¿Has olvidado la contraseña? En el menú del icono, **Restablecer usuarios…**: se borran los usuarios (tus escenas,
animaciones, pantallas e imágenes se quedan) y la app vuelve a pedirte que crees el tuyo, solo desde ese ordenador.

Para montar los paneles: grábales WLED desde [install.wled.me](https://install.wled.me) (Chrome o Edge, por USB),
dales la wifi de casa y añádelos en la web de wledctl (Ajustes → Paneles → ➕ Añadir matriz).

## Comprobar las descargas

Cada versión lleva `SHA256SUMS` (la huella de cada fichero) y `SHA256SUMS.sig` (la firma de esa lista). La firma
se comprueba con la clave pública de este repositorio, [`wledctl-firma.pem`](wledctl-firma.pem). Las
actualizaciones automáticas ya lo hacen solas; esto es para quien quiera comprobarlo a mano.

En Mac o Linux, con los ficheros descargados en la misma carpeta. Hace falta OpenSSL 3 o posterior: Linux ya lo
trae; en el Mac, el que viene de serie (LibreSSL) no sirve: `brew install openssl` y usa
`$(brew --prefix openssl)/bin/openssl` en lugar de `openssl`.

```bash
# 1. La lista de huellas la firmó WLEDctl (debe decir «Signature Verified Successfully»)
base64 -d < SHA256SUMS.sig > SHA256SUMS.bin
openssl pkeyutl -verify -pubin -inkey wledctl-firma.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.bin

# 2. Lo descargado coincide con la lista (debe decir «OK»)
shasum -a 256 -c --ignore-missing SHA256SUMS
```

En Windows (PowerShell), para comparar la huella con la de `SHA256SUMS`:

```powershell
Get-FileHash .\wledctl-X.Y.Z-windows-x64-instalador.exe -Algorithm SHA256
```

## Condiciones de uso

WLEDctl es **gratuito y de uso libre**, en casa o donde quieras, en tantos equipos y con tantos paneles como
quieras. Las condiciones completas están en [LICENCIA.md](LICENCIA.md); en resumen:

- Puedes descargarlo, instalarlo, usarlo y compartir el enlace a este repositorio.
- No puedes venderlo, ni distribuir instaladores modificados o haciéndolos pasar por tuyos.
- Se ofrece tal cual, sin garantía.

WLEDctl no está relacionado con el proyecto WLED; solo usa su interfaz estándar, sin modificar el firmware.

## Problemas y sugerencias

En [Issues](../../issues).
