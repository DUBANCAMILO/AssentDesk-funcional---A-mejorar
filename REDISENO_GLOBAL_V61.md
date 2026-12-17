# AssetDesk v61 — rediseño global de interfaz

Se amplía la personalización anterior para cambiar el diseño global sin alterar la lógica ni los datos.

## Selector de diseño
- Seis temas completos con paleta, variables de superficie y tipografía, redondeo, densidad y estilo de paneles.
- Panel de personalización para elegir colores de fondo, tarjetas, secundarios, texto, bordes y acentos. Cambios aplicados de inmediato y guardados en el navegador/dispositivo.
- Controles independientes para redondeo, densidad compacta/cómoda, fuente IBM Plex/sistema, resplandor y superficies cristal/sólidas/suaves. Restablecimiento a Azul AssetDesk.

## Rediseño transversal
- Barra superior con jerarquía de producto/módulo, título más visible y superficie adaptada al tema.
- Navegación lateral con marca, estado activo más claro y superficies relacionadas con el color del tema.
- Navegación y menú móvil con mejor separación, contraste, safe areas y panel inferior más cómodo.
- Variables globales, estados de hover, transiciones y soporte de movimiento reducido.
- Incluye los cambios entregados en v60: teléfonos/IP/QR, informes y migración.

La personalización actual es local por navegador/instalación; no cambia el tema de otros usuarios o dispositivos. El diseño no cambia de manera dinámica qué módulos hay ni sus datos, pero sí controla el estilo general de las páginas.

## Validación
No se ha ejecutado el build en esta sesión porque el entorno no tiene Node/npm ni `node_modules`. En Windows, mantener `.env.local` y `android/`, ejecutar `npm run type-check` y `npm run build`, y revisar tema Claro, compacto, personalización y Android antes de considerar probado. La ruta API dinámica de PDF sigue excluida para respetar `output: 'export'`; queda incorporada la ruta de tickets en wrapper servidor y cliente como en el build previamente aprobado.
