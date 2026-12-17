# v65.2 — al terminar mantenimiento, reactivar estado operativo

## Comportamiento

- Al completar un mantenimiento relacionado con un dispositivo `asset`, AssetDesk busca ese activo en Supabase.
- Solo cambia el estado si el activo sigue exactamente en `maintenance`: lo deja en `operational` y crea un evento `maintenance_completed` en el historial.
- No modifica impresoras ni cámaras/DVR, no cambia activos críticos/de baja ni toca direcciones IP.
- Si la tarea se completa sin conexión, la promoción ocurre al sincronizarse su fila de mantenimiento. La copia local del equipo también se actualiza para reflejar el resultado.
- No requiere migración SQL; usa las columnas existentes de `assets`, `maintenance_schedules` y `asset_history`.

## Instalar en el proyecto que ya tienes

1. Detén el servidor/compilación actual. Conserva `.env.local` y `android/`.
2. Extrae el ZIP del parche a una carpeta temporal.
3. Copia encima del proyecto existente, respetando estas rutas exactas:
   - `src\app\mantenimientos\page.tsx`
   - `src\lib\services\assetService.ts`
   - `src\lib\mobile\syncEngine.ts`
4. En PowerShell, dentro de `C:\Users\kamil\OneDrive\Escritorio\assetdesk-project`, ejecuta:
   `npm run type-check`
5. Si pasa, ejecuta:
   `npm run build`
6. Si vas a actualizar la APK, después ejecuta:
   `npm run android:build`
7. Instala la APK nueva sobre la anterior.

## Prueba controlada

Usa un activo institucional autorizado que ya esté en estado Mantenimiento y tenga asignada una tarea de mantenimiento. Completa la tarea por el control verde, espera la confirmación y revisa Inventario y el historial: debe quedar Operativo con el evento. No uses un equipo de baja vigente ni una tarea de impresora/cámara como prueba de esta regla.

Si el equipo está fuera de mantenimiento, no se lo fuerza a Operativo. La operación de completar una tarea ya puede quedar guardada aunque falle el cambio del estado del activo; el aviso señala esa situación y no conviene repetir a ciegas: revisa primero tarea y activo.

## Validación de esta entrega

Se revisó sintaxis de los 3 archivos TypeScript/TSX modificados. Este entorno no tiene Node/npm ni Supabase del usuario: type-check, build, APK y prueba real deben confirmarse en el Windows del proyecto.
