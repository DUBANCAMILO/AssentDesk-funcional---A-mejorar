# AssetDesk — mapa de ubicación en planos + estado EDR

## Qué se incluye

- Visor interactivo basado en los cinco PDF aportados: Piso 1 `02_UMI_DA_PL1`, Piso 2 `03_UMI_DA_PL2`, Piso 3 `04_UMI_DA_PL3`, Piso 4 `05_UMI_DA_PL4` y Piso 5 del último PDF. Planos rasterizados como WebP optimizado, sin alterar su dibujo.
- Selección entre los cinco pisos y colocación de marcadores sobre la posición aproximada de cada activo. Solo la Administradora coloca, mueve y quita marcadores; los técnicos pueden consultar el mapa. Las posiciones se guardan en el catálogo `location_catalog` de `app_settings`, vinculadas al ID de cada activo.
- No se crean en la base de datos servicios, consultorios ni cuartos a partir de textos de los planos. La Administradora escribe y edita esas opciones en **Configuración → Edificio, servicios y consultorios**, indicando piso, tipo, nombre y opcionalmente el médico, jefe o responsable. Esos nombres se sugieren en el registro de activos. Los rótulos que ya aparecen impresos en el plano siguen visibles porque la imagen es el plano original.
- EDR: únicamente una casilla por activo «EDR instalado» (Sí/No), con conteos. No consulta herramientas ni consolas de EDR.
- QR PC v1/v2/v3 continúa aceptado; el campo EDR no se infiere desde la máquina, lo registra el usuario.

## Aplicación

1. Extrae los archivos del ZIP sobre la raíz de `assetdesk-project`, reemplazando solo los homónimos incluidos. Las cinco imágenes van a `public/floor-plans`. Se conserva `.env.local`, `android/` y todo archivo que no venga en el parche.
2. En el proyecto Supabase de AssetDesk, abre SQL Editor y ejecuta una vez `supabase/migrations/20261204175300_asset_location_maps_edr_flag.sql` (en la ruta del parche). Crea `assets.edr_instalado` con valor inicial No para los activos existentes y crea el catálogo vacío de ubicación si todavía no existe. No borra ni modifica otros datos de activos.
3. Ejecuta desde la raíz del proyecto en PowerShell: `npm run type-check`, luego `npm run build` y `npm run android:build`. Instala el APK generado sobre la aplicación actual.
4. En el móvil abre **Más → Mapa de ubicación**; en desktop está en el menú lateral bajo Inventario. En Configuración puedes crear nombres de espacios y sus responsables.

La imagen del plano es base de referencia; el punto se coloca manualmente y debe confirmarse visualmente en la escala del plano. Se muestran activos del inventario con permiso de lectura; la persistencia requiere sesión/conectividad a Supabase.

## Validación en el entorno de preparación

Las sintaxis TS/TSX de los diez archivos modificados pasaron análisis sintáctico. También se comprobó que los cinco WebP se generaron y el archivo SQL tiene la forma esperada. No hay Node/npm en este entorno para correr `npm run type-check`, `npm run build` o `npm run android:build`, ni acceso para ejecutar la migración en el Supabase del usuario.

## Ubicación al momento de registrar

El modal de registro rápido muestra un selector de piso y el plano real correspondiente. La Administradora o Técnico puede tocar el plano para guardar coordenadas normalizadas x/y junto con el piso; al guardar, `AssetTableSection` o el flujo Técnico crea primero el activo y liga su ID al marcador en `app_settings.location_catalog`. Al editar un equipo se recupera la posición existente. Cambiar o borrar la posición desde el formulario se aplica al guardar el activo. El punto es aproximado y ajustable en el mapa.

El estilo del selector de plano incorpora tratamiento claro inspirado en la imagen de referencia: botones por piso, un marcador con pulso y ruta punteada animada. Mantiene el plano arquitectónico real como fondo.
