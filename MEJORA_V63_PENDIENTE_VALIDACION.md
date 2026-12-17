# AssetDesk v63 — UX móvil, informes, calendario y QR

## Cambios incluidos
- Splash: se muestra al iniciar la sesión de la app, con progreso real visual y animación que termina en 3,2 s; sin repetirse al navegar entre pantallas.
- Menú lateral: compacto por defecto, se expande al pasar el cursor/foco y vuelve a ocultarse al salir; el botón fija/activa el auto-ocultado. En móvil se mantiene la navegación inferior.
- Bajas: justificación técnica obligatoria (20 caracteres), persistencia de campos de análisis y generación de PDF agrupado en secciones por tipo de dispositivo; eliminé Excel de informes de mantenimiento y bajas.
- Mantenimiento: calendario mensual touch-friendly por técnico, plan anual/semestral/trimestral, próximo mantenimiento al marcar finalizado, filtros de técnico, grupos y servicios, asignación propia/tecnología desde usuarios y posibilidad de aplicar un plan a varios activos registrados.
- Análisis: encabezado, métricas, paneles y gráficos reespaciados para pantallas pequeñas y grandes; controles grandes para tocar.
- Alta de equipo: serial y responsable dejan de bloquear el registro rápido; placa y tipo siguen obligatorios, y la ficha avanzada queda plegada.
- Acciones de inventario: iconos de QR/editar/baja más grandes, botones táctiles y etiquetas accesibles.
- Teléfonos: ya no debe aparecer el overlay por ausencia de la tabla; se muestra un aviso que pide aplicar migración. La captura correspondía exactamente a `public.phone_devices` ausente del esquema de Supabase.
- QR de activos/teléfonos: SQL con RPC limitadas. QR de activos solo revela tipo, marca/modelo, procesador, RAM, disco, sistema y estado; la ficha pública oculta identificación personal, serial, red, ubicación e historial.

## Requiere desplegar la migración en Supabase
Aplicar `supabase/migrations/20261111220000_phone_public_qr_annual_maintenance_and_baja_reports.sql` en **el mismo proyecto Supabase conectado por `.env.local`** (Dashboard → SQL Editor, o la CLI del proyecto). La migración es aditiva e idempotente; no borra registros. No se incluye ni se copia `.env.local`. Después de aplicarla, recarga la app.

La vista por otra red necesita además que AssetDesk esté desplegado en una URL HTTPS pública que el celular pueda abrir, y configurar `NEXT_PUBLIC_SITE_URL` con esa URL, reconstruyendo/republicando después. Ningún QR puede dar acceso si la web está apagada o si la URL es `localhost`/LAN no alcanzable. El teléfono visitante requiere internet para Supabase; la página no puede mostrar una ficha offline universalmente sin caché del sitio y de datos previamente descargados.

## Validación que falta
Este paquete fue revisado estructuralmente, pero en este entorno no están disponibles `node`/`npm`; no se pudo ejecutar `npm run type-check`, `npm run build`, abrir la app, aplicar SQL ni hacer prueba del QR. No debe darse por verificado hasta esas pruebas. Mantener copia del proyecto Windows; conservar `.env.local` y `android/`.

### Pruebas sugeridas al instalar
1. `npm run type-check`, luego `npm run build`.
2. Iniciar con `npm run dev`; revisar splash, hover/foco del menú, registro mínimo de un activo (no guardar una baja de prueba).
3. Aplicar la migración primero en Supabase. Confirmar sin editar datos que la pestaña Teléfonos ya no muestra el error.
4. Calendario: crear una cita de prueba solo con dispositivo aprobado; confirmar que técnico/grupo/servicio se ven, exportar el PDF y revisar que el Excel de mantenimiento ya no está.
5. Baja: no registrar bajas reales solo para probar; revisar export con las bajas existentes y confirmar grupos y justificación guardada.
6. QR: usar un equipo de prueba con `has_qr = true`, URL pública HTTPS y activar publicación de datos solo tras revisar su privacidad.
