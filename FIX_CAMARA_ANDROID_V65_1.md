# Corrección del permiso de cámara en Android

La captura de AssetDesk Field muestra que el escáner no recibe la cámara y que Android no tiene un permiso visible para otorgar. Para usar `getUserMedia` dentro de Capacitor, el APK debe incluir `android.permission.CAMERA` en el manifiesto; el WebChromeClient de Capacitor es quien solicita ese permiso cuando el escáner lo usa.

## Qué cambia esta corrección

- Antes de sincronizar/compilar Android, el comando `npm run android:build` agrega de forma idempotente `CAMERA` y una declaración opcional de cámara al manifiesto existente del proyecto local `android/`.
- Se conserva el mismo identificador de aplicación (`com.dubancamilo.assetdesk.field`) para que Android trate la compilación como actualización.
- El mensaje de error del escáner ahora diferencia mejor un permiso Android/navegador no concedido.

## Instalar el APK corregido

1. Copia estos archivos corregidos encima del proyecto, reemplazando `package.json` y `src/app/tecnico/page.tsx`, y agrega el script `scripts/ensure-android-camera-permission.js`. **No borres ni reemplaces tu carpeta `android/` ni `.env.local`.**
2. En PowerShell, desde la carpeta del proyecto, ejecuta:
   `npm run type-check`
3. Si termina sin errores, ejecuta:
   `npm run android:build`
4. Verifica que la terminal confirme `Se agregó CAMERA al manifiesto Android` o `El manifiesto Android ya declara cámara`, y que `BUILD SUCCESSFUL` aparezca al final.
5. Copia el nuevo `android\app\build\outputs\apk\debug\app-debug.apk` al teléfono e instálalo como actualización. Abre Técnico y toca **Activar Escáner QR**; debe aparecer el diálogo de Android para conceder cámara.
6. Si Android no pregunta, abre **Información de la aplicación > Permisos**. Con el manifiesto reparado debe aparecer **Cámara**; concédelo allí. Si no aparece, el APK nuevo no se instaló o el paso del script no se ejecutó; comparte el error de compilación.

No se pide permiso de micrófono, fotos ni ubicación. La documentación oficial de Capacitor indica cómo gestiona los permisos en su WebChromeClient: https://github.com/ionic-team/capacitor/blob/main/android/capacitor/src/main/java/com/getcapacitor/BridgeWebChromeClient.java

## Validación honesta

Este entorno no tiene Android SDK/JDK/Node para generar ni probar el APK. El cambio de fuente debe compilarse y comprobarse en el Windows del proyecto; no instalar un APK anterior esperando que incluya el permiso.
