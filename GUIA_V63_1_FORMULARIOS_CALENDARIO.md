# AssetDesk v63.1 — guía breve

## Qué significan los puntos del calendario
- Las flechas cambian el mes.
- El menú filtra por técnico.
- Toca cualquier fecha para que aparezca abajo la agenda de ese día.
- Toca el nombre de una tarea para editarla. El botón con el visto verde la marca como completada.
- Para programar desde una fecha, toca primero el día y después «Programar mantenimiento»; el formulario toma esa fecha.
- En el formulario solo son esenciales: dispositivo, tipo, fecha y técnico. «Opciones adicionales» guarda prioridad, estado, fecha realizada, grupo, repetición y notas. La repetición crea el siguiente evento cuando se marca como completado.
- En la vista Lista puedes revisar todos los registros y sus acciones.

## Formularios simplificados
- Equipo de cómputo: placa y tipo son esenciales; marca, modelo, serial, usuario y ficha técnica son opcionales.
- Impresora: nombre y estado en la primera vista; datos de placa, modelo, red, ubicación y garantía dentro de «Datos opcionales».
- Cámara/DVR: nombre, tipo y estado arriba; los detalles técnicos quedan plegados.
- IP: dirección IP primero; hostname/área y datos finos de red son opcionales.
- Teléfono + IP: nombre e IP primero; número de línea, IMEI y otros detalles quedan en el panel opcional.
- Baja: motivo y valoración técnica explicada en lenguaje sencillo; campos adicionales plegables. Si Supabase rechaza la operación, el mensaje completo aparece en el formulario y no se cierra.

## El error de la captura
La captura se tomó con una versión que solo mostraba «No se pudo registrar la baja» y escondía la respuesta real de Supabase. El flujo se corrigió para insertar primero las columnas históricas, guardar después valoración/factores y revertir el registro preliminar si falla esa segunda parte. El formulario ahora debe conservar los datos y mostrar la causa específica. La migración incluye las columnas adicionales. No repitas la baja hasta que la migración esté aplicada y el error aclarado.


## Auditoría v64 — flujo de bajas
- El registro oficial ahora se ejecuta en una sola función transaccional de Supabase: acta, campos técnicos, liberación segura de IP, estado de activo, historial y notificación se confirman juntas o se revierten juntas.
- Se impide una segunda baja si el activo ya aparece retirado, y se muestra una instrucción clara si falta instalar la nueva función.
- El modal evita doble envío, prepara la pestaña del PDF durante el gesto del usuario y muestra los rechazos de Supabase sin borrar el formulario.
- Reactivar ya no elimina el acta: deja la fila histórica marcada como reactivada y anota el evento. Solo administradores ven y ejecutan esta acción.
- El módulo muestra errores de carga en vez de fingir que no existen bajas, permite buscar por acta/justificación, filtra vigentes/reactivadas y cambia a tarjetas móviles.
- Es una revisión estática: no se hicieron pruebas contra el Supabase real ni movimientos de activos. Antes de probar, ejecutar la migración nueva en el proyecto correcto; después, `npm run type-check` y `npm run build`.


La auditoría del flujo y los límites de validación están en `INFORME_AUDITORIA_V64.md`. Para el procedimiento de instalación v64, sigue `INSTRUCCIONES_ACTUALIZAR_V63.md`.
