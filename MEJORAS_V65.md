# AssetDesk v65 — sincronización y QR

## Cambios incluidos
- La URL pública HTTPS configurada en `NEXT_PUBLIC_SITE_URL` se convierte en la dirección canónica para códigos QR de web y APK, por encima de una URL local guardada en un navegador.
- Se valida la URL QR guardada desde la interfaz: solo acepta HTTPS y rechaza localhost, direcciones IP y rutas.
- Teléfonos + QR muestra si la dirección actual parece lista para acceso externo y explica que la URL de build unifica web, APK y etiquetas.
- El sincronizador local hace reintentos limitados, se activa cuando la app/ventana vuelve al frente y ofrece reintentar manualmente con elementos pendientes.
- Se actualizó la versión de caché del service worker para no conservar recursos antiguos del shell.
- No se modifica el esquema Supabase ni se eliminan o alteran datos.

## Auditoría del diseño actual
- Android usa SQLite local; el navegador usa caché/cola local; Supabase es la base central.
- Cuando hay conexión, los clientes web y móvil usan la misma base central; ya existen suscripciones Realtime para inventario y algunas pantallas.
- No hay todavía conciliación colaborativa de modificaciones offline concurrentes por campo. Espera el indicador **Sincronizado** antes de cambios críticos y no uses el modo offline para bajas, cambios de IP o datos urgentes.
- Los QR de activos consultan una RPC con campos limitados. Los QR de teléfonos dependen de `details_public`; cualquiera que tenga el enlace puede abrir los campos autorizados.
- Para que un QR abra desde otra red, hace falta publicar el sitio HTTPS y compilar con `NEXT_PUBLIC_SITE_URL` fijado. Un QR no publica el sitio por sí mismo.

## Validación
- Los 71 archivos TypeScript/TSX se analizaron para sintaxis: 0 errores.
- No se ejecutaron `npm run type-check`, `npm run build`, pruebas en Android, consultas al Supabase remoto ni escaneos desde redes externas en este entorno. Esta entrega no se declara compilada ni publicada.
