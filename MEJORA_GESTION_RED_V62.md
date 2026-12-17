# AssetDesk v62 — mejora de Gestión de Red

## Vista IP
- Nuevo encabezado operativo con jerarquía visual, explicación breve y accesos principales.
- Métricas rediseñadas como accesos rápidos a filtros (total/ocupadas/disponibles/reservadas).
- Barra de utilización y panel de estado reestilizados; alerta accionable para IPs marcadas ocupadas pero sin dispositivo, activo ni teléfono identificado.
- Tabla renovada, encabezado pegajoso, estados compactos, feedback de foco/hover, botones de fila más accesibles y botón de copiar IP.
- Filtros rápidos por estado, por tipo de relación (teléfono/tablet, activo, sin vínculo, ocupada sin identificar), búsqueda incluye tipo de dispositivo, filtro CIDR conservado; opción para limpiar filtros cuando no hay resultados.
- Exportación CSV de resultados filtrados, UTF-8 con BOM, separador `;` y protección básica ante fórmulas al abrir valores introducidos como texto.
- Ajustes visuales responsivos para la barra de herramientas y filas en móvil.

## Lógica conservada
Se mantienen las llamadas Supabase existentes, suscripción realtime, estado de filas y CRUD de IP/WiFi/teléfonos. Los extras son filtros locales, copia al portapapeles, export CSV y alerta calculada desde los datos cargados; no se ejecutan escaneos activos de red ni nuevas escrituras automáticas.

## Validación
Revisión estática de los archivos y del ZIP. `npm run type-check` y `npm run build` no se ejecutaron en este entorno porque no tiene Node/npm ni dependencias. El paquete preserva la corrección previa de la ruta de ticket servidor/cliente y excluye `.env.local`, `android/` y la API dinámica incompatible con `output: 'export'`.
