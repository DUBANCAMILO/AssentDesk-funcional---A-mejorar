# AssetDesk v64 — auditoría técnica orientada a bajas y formularios

## Hallazgo que explica el fallo de baja
La versión anterior registraba el acta en una operación y luego hacía un `UPDATE` aparte para los nuevos campos (`reporte_no`, justificación y factores). Si faltaba una columna en Supabase, el primer `INSERT` podía quedar guardado, pero el resto del flujo fallaba. El cliente recibía un mensaje genérico y era peligroso volver a enviarlo porque podía duplicar registros o dejar el activo activo junto a un acta parcial.

## Cambios preparados
- Una RPC transaccional registra acta y campos técnicos, libera únicamente una IP realmente enlazada al activo, cambia el activo a dado de baja y registra historial/notificación en una transacción. Error significa rollback completo.
- La función se niega a crear otra baja si el activo ya está dado de baja y devuelve motivos claros para falta de permisos, activo no encontrado y justificación corta.
- El formulario muestra el detalle de Supabase sin borrar el texto, evita doble envío, valida los 20 caracteres útiles y prepara la ventana PDF durante el gesto de envío para evitar bloqueadores de ventanas emergentes.
- La reactivación ahora marca el acta como reactivada, conserva la evidencia y añade un evento de historial. El control se ofrece únicamente al rol administrador y pide confirmación.
- RLS/privilegios de `bajas`: retirado el acceso `public` heredado; lectura solo autenticada con perfil administrador o técnico y cambios solo por las funciones auditadas.
- La pantalla de Bajas deja de mostrar un listado vacío si la consulta falla; añade manejo del error, búsqueda por acta y justificación, estados vigentes/reactivados, datos de factores en PDF y tarjetas para móvil.
- Formularios de impresora/cámara/IP/WiFi se revisaron para mostrar mensajes de guardado más concretos. Calendario: el error de completar queda visible y la acción no se repite mientras se procesa.

## Puntos observados fuera del flujo de baja
En las migraciones previas hay políticas amplias de `TO public`/`USING (true)` para activos, historial, IP, notificaciones, impresoras, cámaras, mantenimientos, tickets, WiFi y otros módulos. No se cambiaron en esta entrega porque afectan rutas y permisos globales y podrían bloquear operaciones existentes. Deben revisarse con la matriz de roles institucional antes de cerrarlas. Las actas de baja sí se restringen en la nueva migración.

## Migraciones requeridas
1. `20261111220000_phone_public_qr_annual_maintenance_and_baja_reports.sql`
2. `20261118133000_baja_transaction_audit_and_reactivation.sql`

Ejecutar en orden, en el proyecto Supabase que usa la instalación. Ambas son aditivas; la segunda conserva actas existentes. No se realizó una baja de prueba.

## Validación realizada aquí
- Sintaxis TypeScript/TSX: 71 archivos parseados, cero errores de sintaxis.
- Sintaxis SQL de ambas migraciones: parseadas correctamente.
- ZIP: se valida en su creación; no incluir `.env.local` ni `android/`.
- **No validado:** `npm run type-check`, `npm run build`, navegador, credenciales del proyecto, ejecución de migración remota, funciones/RLS ejecutadas en PostgreSQL, ni impresión PDF. El entorno no tiene Node/npm ni acceso al Supabase del usuario.

## Qué falta después de integrar
Aplicar las dos migraciones y ejecutar `npm run type-check` seguido de `npm run build` en Windows. Solo si pasan, revisar pantallas sin modificar registros. El problema original se confirma arreglado cuando la migración tiene éxito y el formulario de baja real autorizado termina una sola vez, con acta y activo consistentes.
