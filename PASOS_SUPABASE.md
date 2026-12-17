# Dónde ejecutar las migraciones de Supabase

Hazlo desde el navegador. No compartas el contenido de `.env.local`, claves, tokens ni capturas donde aparezcan secretos.

1. Entra a [Supabase Dashboard](https://supabase.com/dashboard) e inicia sesión con la cuenta que administra AssetDesk.
2. Abre el proyecto Supabase que utiliza AssetDesk. Si aparecen varios proyectos y no sabes cuál es, no ejecutes nada todavía. La URL `NEXT_PUBLIC_SUPABASE_URL` de tu archivo local `.env.local` permite identificarlo, pero no copies ni envíes ninguna clave. Si necesitas cotejarla, compara solo el nombre/identificador del proyecto.
3. En el menú izquierdo del proyecto, entra a **SQL Editor**.
4. En Windows abre el Explorador de archivos y ve a:
   `C:\Users\kamil\OneDrive\Escritorio\assetdesk-project\supabase\migrations`
5. Abre con el Bloc de notas el archivo `20261111220000_phone_public_qr_annual_maintenance_and_baja_reports.sql`. Presiona Ctrl+A y Ctrl+C.
6. Vuelve a **SQL Editor**, crea una consulta nueva, pega el contenido y pulsa **Run**. Espera el resultado. Si aparece un error rojo, detente y copia el mensaje, no sigas con la siguiente migración.
7. Si la primera terminó correctamente, repite los pasos 5 y 6 con `20261118133000_baja_transaction_audit_and_reactivation.sql`.
8. Solo cuando ambas terminen sin errores, continúa con `npm run type-check` y después `npm run build` en PowerShell.

No uses **Table Editor** para esto: las migraciones se ejecutan en **SQL Editor**. No pruebes el envío de una baja real antes de que las dos migraciones y ambos comandos pasen.
