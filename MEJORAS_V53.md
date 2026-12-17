# AssetDesk v53 — formulario y etiqueta térmica

## Formulario de activos

- Pantalla inicial reducida a ocho datos clave: placa, tipo, marca, modelo, serial, responsable, área y ubicación.
- Los campos técnicos extensos quedan bajo “Agregar datos técnicos, red, garantía y foto”.
- Se conserva el formulario avanzado y sus campos existentes; los datos se mantienen en el mismo objeto y esquema de Supabase.
- Diseño adaptado como panel inferior en Android y modal centrado en pantallas grandes.
- Campos táctiles con mayor altura, espaciado y validación de los datos obligatorios.

## Etiqueta térmica

- Al abrir “Imprimir Ticket” se puede subir un logo PNG/JPG/WEBP y cambiar el nombre institucional y el texto inferior.
- Ajustes guardados localmente para reutilizarlos en ese navegador o instalación móvil.
- Vista previa del QR y los datos del activo antes de imprimir.
- Conserva los tamaños de etiqueta existentes.
- En web abre la ventana de impresión desde la acción directa del usuario para mejorar compatibilidad con bloqueadores de ventanas.
- En Android prepara una imagen PNG y abre el menú nativo para compartirla con la aplicación de impresión térmica (por ejemplo, Eleph-label).
- El registro de activos desde la pantalla Técnico también utiliza los ajustes guardados; en Android comparte el PNG.

## Uso

1. Abre Inventario o Escanear y elige “Registrar activo”.
2. Completa los datos rápidos y, si hacen falta, despliega los campos técnicos.
3. Guarda el activo.
4. Abre su ficha y pulsa “Imprimir Ticket”.
5. Cambia el logo, el nombre o el texto inferior, revisa la vista previa y selecciona el tamaño.
6. En Android elige Eleph-label u otra aplicación de impresión desde el menú compartir.

## Alcance y verificación

El código mantiene Supabase PostgreSQL como base central y SQLite como apoyo móvil. Estas mejoras de formulario e impresión son independientes de la cola offline.

**Estado: preparado, no verificado en dispositivos reales.** La vista previa y el flujo de código requieren pruebas con el build web, el APK Android, el modelo de impresora y los tamaños de papel reales. La impresión Android comparte un PNG; la impresión directa Bluetooth/USB depende del soporte de la aplicación/controlador térmico instalado.
