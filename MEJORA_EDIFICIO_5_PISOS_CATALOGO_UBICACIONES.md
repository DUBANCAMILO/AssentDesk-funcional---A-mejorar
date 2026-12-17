# AssetDesk — edificio de cinco pisos y catálogo de espacios

## Alcance aplicado

- Un único edificio con cinco niveles (Piso 1 al Piso 5), según el alcance confirmado por el usuario.
- El visor muestra solo la forma esquemática general del edificio y los cinco pisos. No incluye planos internos, habitaciones, consultorios, servicios o nombres tomados de los PDF.
- El catálogo de consultorios, servicios, oficinas y cualquier otro espacio empieza vacío y queda administrable desde **Configuración → Edificio y catálogo de espacios** por la cuenta Administradora.
- Al registrar un activo, `Área / Unidad` y `Ubicación` ofrecen sugerencias del catálogo, pero permiten escribir manualmente y conservan cualquier valor anterior.
- La ubicación sugerida respeta el piso y, si se ha elegido área/categoría, muestra solo espacios de esa categoría.
- Se incorpora el lector de transferencias `ASSETDESK-PC:3`, además de formatos QR PC v1/v2; el código de barras Code 128 seguirá llegando al flujo normal de búsqueda por serial.

## Archivos

El ZIP es un parche de actualización. Extrae su contenido sobre la raíz del proyecto AssetDesk y permite reemplazar solo los archivos incluidos. No incluye ni reemplaza `.env.local`, `android/`, `node_modules/` ni otros archivos de tu proyecto.

El visor deja de importar los componentes mock de la versión anterior. Puedes eliminar manualmente estos archivos antiguos si existen; ya no se usan:

- `src/app/3d-location-viewer/components/FloorPlanSVG.tsx`
- `src/app/3d-location-viewer/components/LocationSidebar.tsx`
- `src/app/3d-location-viewer/components/PhotoGalleryModal.tsx`

## Activación de la persistencia

El catálogo se guarda en `public.app_settings`. Aplica una sola vez la migración incluida:

1. Abre el proyecto Supabase que usa AssetDesk y entra a **SQL Editor**.
2. Abre `supabase/migrations/20261204090000_building_five_floors_location_catalog.sql`, copia su contenido completo, pégalo en una consulta nueva del SQL Editor y ejecútala.
3. **No pegues ese SQL en PowerShell**. La migración crea únicamente el valor inicial del catálogo vacío y no modifica activos existentes.

## Construcción

Desde PowerShell, en la carpeta raíz del proyecto:

1. `npm run type-check`
2. `npm run build`
3. Para instalar la actualización Android: `npm run android:build`

Instala el APK resultante encima de la versión anterior. En este entorno se revisó sintaxis TSX, pero no hay ejecución de Node/Android ni conexión al Supabase del usuario: la compilación y aplicación de la migración deben verificarse en el Windows/proyecto conectado.
