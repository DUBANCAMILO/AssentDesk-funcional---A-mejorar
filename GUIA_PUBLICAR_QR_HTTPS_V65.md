# Publicar AssetDesk y hacer que los QR abran desde cualquier dispositivo

## Lo que hace falta

Un QR solo contiene un enlace. Para abrirlo desde datos móviles o cualquier red, AssetDesk debe estar publicado en una URL pública HTTPS. `localhost`, una IP privada `192.168.x.x` o una dirección accesible solo por WiFi no sirve desde cualquier red.

Esta versión genera un sitio estático: `npm run build` crea la carpeta `out/`. El proveedor de hosting debe servir esa carpeta por HTTPS y permitir las rutas estáticas. Referencia oficial: [Exportación estática de Next.js](https://nextjs.org/docs/app/guides/static-exports). Supabase sigue siendo la base central; el hosting web no necesita una clave secreta de Supabase.

## Publicar y configurar los QR

1. Define el dominio HTTPS institucional y la cuenta de hosting donde se publicará AssetDesk. Si todavía no tienes dominio propio, puedes empezar con el dominio temporal del proveedor; si luego migras, los QR impresos con la URL anterior deberán renovarse.
2. En el proyecto local, conserva tu `.env.local` y ábrelo en Bloc de notas. **No lo reemplaces entero ni compartas su contenido.** Añade o cambia solo `NEXT_PUBLIC_SITE_URL` para que tenga el origen HTTPS real asignado por el hosting, sin ruta ni parámetros. Ejemplo de formato: `NEXT_PUBLIC_SITE_URL=https://tu-dominio-publico.example`.
3. Antes de compilar, confirma que esa URL abre AssetDesk desde un navegador externo. En PowerShell corre `npm run build`. Se generará `out/`.
4. Publica el contenido de `out/` en el hosting HTTPS. No subas `.env.local`, `android/`, `node_modules/` ni respaldos.
5. Desde un teléfono con datos móviles, abre el dominio y comprueba que carga el sitio. Luego escanea un QR recién generado.
6. Los QR antiguos no cambian solos. Si se imprimieron con localhost o una IP privada, vuelve a imprimirlos después de fijar el dominio.

## APK Android

Para mantener los archivos de la aplicación dentro del APK y poder abrir la interfaz sin internet, compila en modo incluido: conserva `NEXT_PUBLIC_SITE_URL` en `.env.local` y **no configures `CAPACITOR_SERVER_URL`** a menos que aceptes que la app dependa del sitio remoto. Los QR creados desde el APK usarán el mismo dominio HTTPS público. En Windows, `npm run android:build` requiere que el JDK y Android SDK ya estén configurados. La entrega no incluye tu carpeta local `android/`, `.env.local` ni credenciales.

## Prueba de aceptación

- Escanea un QR de activo desde un teléfono que no tenga AssetDesk instalado y esté usando datos móviles. Debe abrir `https://tu-dominio-publico.example/asset/?id=...`.
- Verifica que la ficha pública del activo solo entregue los datos técnicos limitados esperados; no debe exponer serial, responsable, IP, MAC, ubicación ni historial.
- La ficha QR de teléfono solo abre si se autorizó públicamente. Cualquier persona con el código/enlace puede acceder a los campos autorizados; no publiques datos que no deban circular fuera de la institución.
- Si el dominio abre pero la ficha no, revisa conexión y las RPC seguras de Supabase; no desactives RLS ni hagas pública la tabla completa.

## Web y móvil trabajando a la vez

- Con conexión, ambos clientes consultan el mismo Supabase. El inventario web ya escucha cambios Realtime.
- Sin conexión, el cliente conserva algunas operaciones en su cola local; este parche añade reintentos limitados, reintento al volver a abrir la app/ventana y un botón manual de sincronización.
- La sincronización offline todavía no resuelve conflictos campo por campo si otra persona cambió el mismo registro en web mientras un cliente estaba desconectado. Para cambios críticos, espera a ver **Sincronizado**; no uses desconexión para bajas, cambios de IP ni información urgente. No es correcto prometer edición offline multiusuario sin una política explícita de conflictos y pruebas de datos.

## Validación pendiente

Los cambios de v65 no se compilaron aquí: este entorno no tiene Node/npm ni el Android SDK del equipo. En Windows ejecuta `npm run type-check`, luego `npm run build` y, si vas a actualizar el APK, `npm run android:build`. La URL solo se considera accesible desde cualquier dispositivo después de una prueba real desde una red externa.
