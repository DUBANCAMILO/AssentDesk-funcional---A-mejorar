# AssetDesk v67 — transferencia local desde el PC por QR

## Cambios preparados

- El escáner de Técnico usa ZXing Browser en un ciclo de lectura limitado para códigos QR y formatos de barras habituales (EAN/UPC, Code 128, Code 39, y otros que admita ZXing). La imagen se reduce a 640 px y no se apilan lecturas de cámara; se busca mejor respuesta sin quemar CPU del móvil.
- Si un código leído no corresponde a un activo registrado, aparece **Registrar equipo con este código como serial**. Abre el formulario con ese valor precargado, sin crear nada automáticamente; el técnico lo revisa antes de guardar.
- Registro rápido incorpora un panel para pegar JSON producido por el script local. El importador reconoce un esquema versionado, llena solo los campos vacíos o que siguen en su valor predeterminado y conserva lo que el usuario ya haya diligenciado. Prepara un QR local de la información técnica para escanearlo con otro teléfono y precargar allí el formulario; no registra el activo automáticamente ni envía datos al servidor.
- El script PowerShell lee especificaciones básicas con CIM y copia el JSON al portapapeles. No requiere permisos de administrador y no lee IP/MAC, usuarios, contraseñas, licencias, archivos ni software instalado.
- Un código exacto no encontrado deja de causar cuatro consultas adicionales al servidor, reduciendo la espera al escanear etiquetas que no están registradas.

## Capturar información desde un computador Windows y cargarla con el móvil

1. Extrae los tres archivos del paquete externo `AssetDesk-PC-QR-standalone.zip` en el PC que vas a inventariar (o usa los archivos dentro de `scripts/` del proyecto). Deben quedar juntos el `.ps1` y `qrcode.min.js`.
2. Abre PowerShell en esa carpeta y ejecuta: `powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\assetdesk-inventario-pc.ps1"`. `Bypass` se aplica a esa ejecución y no cambia permanentemente la directiva.
3. El script muestra `AssetDesk-PC-QR.html` en el navegador del PC. No copies JSON ni archivos al teléfono.
4. En AssetDesk Field actualizado, abre **Técnico → Activar Escáner QR** desde el móvil y escanea el código de la pantalla del PC.
5. La app abre el formulario de nuevo registro con los datos técnicos precargados. Revisa y completa placa institucional, área, ubicación, responsable y otra información no detectable; guarda manualmente.
6. Cierra y elimina el HTML al terminar: contiene serial y especificaciones.

El script va incluido como `scripts/assetdesk-inventario-pc.ps1`; en la carpeta debe estar también `scripts/qrcode.min.js`. No requiere administrador, Node ni Python. El generador QR está incluido y trabaja localmente; no transmite la ficha a un servicio QR.

## Usar el escáner

1. Abre Técnico y pulsa **Activar Escáner QR**.
2. Autoriza cámara si Android/navegador la solicita. Enfoca el QR o el código de barras dentro del marco.
3. Si encuentra placa, serial o etiqueta registrada, abre su ficha. Si no encuentra el valor, la opción para registrar abre el formulario con el código como serial; verifica que realmente sea el serial antes de guardar.
4. También se conserva la búsqueda manual: lectores físicos USB/Bluetooth que escriben como teclado pueden pegar/escribir el código en el campo de búsqueda y pulsar Buscar.

La disponibilidad de formatos 1D depende de la calidad, simetría, contraste y resolución de la etiqueta, además del soporte de cámara del teléfono. ZXing implementa lectura en software; para etiquetas pequeñas acércate, ilumina y mantén el código enfocado. EAN/UPC no contienen todos los datos del activo; normalmente permiten lookup o precargar el serial, no deducen el modelo completo.

## Instalación y compilación

La dependencia `@zxing/browser` se agregó a `package.json`. Como el proyecto no llevaba lockfile en los paquetes anteriores, al copiar el ZIP ejecuta en PowerShell desde la raíz:

```powershell
npm install
npm run type-check
npm run build
```

Si se va a actualizar Android:

```powershell
npm run android:build
```

El comando Android existente incorpora la comprobación/idempotencia del permiso CAMERA añadida anteriormente. Conserva `.env.local`, `android/` y `NEXT_PUBLIC_SITE_URL`. Instala el APK nuevo sobre el actual después de `BUILD SUCCESSFUL`.

## Siguientes ideas de más valor (no incluidas aún)

- Checklist de pruebas por tipo de mantenimiento (red, impresión, energía, cámara, etc.) y evidencia fotográfica obligatoria antes de permitir que un equipo quede operativo.
- Identificador institucional universal con placa QR y código de barras impreso en la misma etiqueta, con validación de duplicados en base central.
- Conflictos offline visibles con comparación de versiones/autor/timestamp antes de decidir qué cambio conservar. No habilitar escritura concurrente offline de bajas ni cambios críticos hasta tener reglas y pruebas.
- Panel de salud de sincronización con cola, último éxito, tamaño del caché, errores por registro y exportación diagnóstica sin secretos.
- Política central de acceso a QR públicos, revocación/rotación de tokens de teléfono y expiración, sin hacer públicas tablas.

## Validación honesta

La sintaxis de los archivos TS/TSX tocados se revisó, pero aquí no hay Node/npm, Android SDK ni el Supabase institucional. Debes confirmar `npm install`, `npm run type-check`, `npm run build`, APK y prueba real en teléfono. No se hizo lectura/escritura al inventario de producción.


### Transferencia por red

Esta entrega transfiere datos directamente con un QR visible en el PC y escaneado desde la aplicación móvil. No publica un receptor HTTP en el computador ni envía inventario a Supabase de forma automática. El envío LAN requiere autenticación de usuario, emparejamiento del dispositivo receptor y un token de un solo uso con caducidad; no se habilitó un endpoint abierto para evitar exponer inventario hospitalario.
