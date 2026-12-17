ASSETDESK V64 — ACTUALIZACIÓN Y AUDITORÍA DE BAJAS (WINDOWS / POWERSHELL)

Antes de empezar: detén `npm run dev` con Ctrl+C. No compartas `.env.local`. No borres `node_modules`, `.env.local` ni `android/`.

1) Respalda el proyecto (la carpeta de respaldo debe ser nueva):
robocopy "C:\Users\kamil\OneDrive\Escritorio\assetdesk-project" "C:\Users\kamil\OneDrive\Escritorio\assetdesk-project-backup-20261118-v64" /E /XD node_modules .next android /XF .env.local

2) Descomprime el ZIP en una carpeta temporal vacía:
Remove-Item -LiteralPath "C:\Users\kamil\AppData\Local\Temp\AssetDesk-v64" -Recurse -Force -ErrorAction SilentlyContinue
Expand-Archive -LiteralPath "C:\Users\kamil\Downloads\AssetDesk-v64-auditoria-bajas.zip" -DestinationPath "C:\Users\kamil\AppData\Local\Temp\AssetDesk-v64" -Force

3) Copia la entrega sobre el proyecto. Esto excluye Android, dependencias, build y secretos locales:
robocopy "C:\Users\kamil\AppData\Local\Temp\AssetDesk-v64\assetdesk-project" "C:\Users\kamil\OneDrive\Escritorio\assetdesk-project" /E /XD android node_modules .next /XF .env.local

4) En Supabase Dashboard > SQL Editor, confirma que estás en el mismo proyecto referenciado por `.env.local`. Ejecuta en este orden y espera confirmación sin errores para cada archivo:
- `supabase\migrations\20261111220000_phone_public_qr_annual_maintenance_and_baja_reports.sql` (si ya estaba aplicado, vuelve a ejecutar esta versión actualizada; es aditiva/idempotente).
- `supabase\migrations\20261118133000_baja_transaction_audit_and_reactivation.sql` (nueva en v64; necesaria para bajas atómicas, proteger actas y reactivar sin borrar el historial).
No ejecutes estas migraciones en otro proyecto ni intentes una baja mientras alguna falle.

5) Valida desde PowerShell, en este orden:
Set-Location "C:\Users\kamil\OneDrive\Escritorio\assetdesk-project"
npm run type-check
npm run build

Si alguno falla, detente y comparte el error completo. Si ambos pasan, abre `npm run dev` y entra a http://localhost:4028. Primero revisa las pantallas y formularios sin registrar ni borrar equipos. La primera prueba real de baja solo cuando el error anterior se haya explicado y el procedimiento institucional esté aprobado.

La migración v64 es aditiva y conserva los registros existentes. La versión nueva guarda el acta, la justificación, los factores, la liberación de IP, el estado del activo, la auditoría y la notificación en una transacción; o confirma todo o no cambia nada. La reactivación marca el acta como reactivada y conserva su histórico.

Estado de validación de este paquete: revisión de sintaxis TypeScript/TSX y SQL; inspección del ZIP. Este entorno no dispone de Node/npm, así que no se ejecutó `npm run type-check` ni `npm run build`. No declares la app probada hasta que esos dos comandos pasen en tu Windows.
