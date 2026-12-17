# AssetDesk — tema visual, informes y gestión de teléfonos/IP/QR

## Incluido en esta entrega
- Selector visual nuevo: seis temas completos (Azul, Índigo nocturno, Esmeralda, Violeta, Cian técnico y Claro), ajusta superficies, fondos, texto, bordes y color acento; se guarda solo en el navegador/dispositivo local.
- Informes PDF/XLSX existentes con mejor diseño; Excel incluye Resumen, Detalle técnico y Listado con autofiltros, títulos legibles, anchos, colores y bandas de filas. Se añade informe PDF/XLSX del inventario de teléfonos.
- Nueva pestaña Teléfonos + QR en Gestión de Red, con nombre, placa, marca/modelo, operador, línea/extensión, serial, IMEI, MAC, OS, responsable, área/sede/ubicación, IP, asignación, máscara, gateway, DNS, estado y observaciones. Buscar, editar, retirar y exportar.
- La IP se puede escoger de la lista registrada como disponible o entrar como nueva; valida IPv4 y evita asignar registros ocupados. Al guardar, sincroniza el teléfono con la tabla de IP y almacena la relación `phone_id`. Al cambiar o retirar, intenta liberar solo el registro IP enlazado. La asignación no hace ping ni verifica que la IP responda; confirmar disponibilidad en infraestructura.
- Cada teléfono tiene `qr_token` aleatorio; QR abre `/phone/?id=...`. La consulta usa RPC por token, no lectura pública de toda la tabla. La ficha no publica IMEI, número de línea, serial ni persona responsable. El QR requiere habilitar explícitamente `details_public` por dispositivo; de fábrica queda deshabilitado, y solo con consentimiento muestra IP, MAC, sistema y ubicación.
- URL base QR configurable en la pestaña; aplica a QR de teléfonos y los generadores que usan helper compartido. localhost/localhost:4028 solo abre en el computador local, no al escanear desde otro teléfono. Debe usarse host LAN accesible en la misma red o URL pública HTTPS; la app debe poder llegar a Supabase por su red.

## Supabase requerido antes de guardar teléfonos
La migración está en `supabase/migrations/20261111090000_phone_devices_ip_qr.sql`. **No se aplicó automáticamente ni se tocó la base real.** Crea `phone_devices`, añade `phone_id` a IP, RLS autenticado y función RPC `get_phone_qr_public` de consulta por token, condicionada a `details_public = true`. Revisar en el proyecto Supabase correcto, política y campos públicos con TI; hacer backup/aplicar solo mediante proceso aprobado. Sin la migración, la nueva pestaña no podrá guardar/consultar, pero lo restante no afecta los registros existentes.

## Revisión antes de integración
- No se pudo ejecutar `npm run type-check` ni `npm run build` aquí porque no hay Node/npm ni dependencias instaladas en este entorno. La compilación, navegación QR en producción, exportación en Excel/Android, permisos Supabase y alta/cambio/retiro de teléfonos siguen sin verificarse.
- Mantener `.env.local` y `android/` propios. Mantener desactivada la ruta dinámica `src/app/api/assets/[id]/pdf/route.ts` como `route.ts.disabled...` porque el proyecto usa `output: 'export'`.
- Las etiquetas QR son públicas para quien tenga el enlace; confirmar que IP/MAC/ubicación/extensión pueden mostrarse en QR. Omitir lo que las políticas internas consideren sensible antes de imprimir y distribuir.
