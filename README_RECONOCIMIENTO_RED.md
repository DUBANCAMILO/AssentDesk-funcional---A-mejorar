# Reconocimiento de red en AssetDesk

## Alcance de esta versión
- Calcula red, máscara, broadcast, rango y hosts utilizables desde un CIDR IPv4.
- Clasifica IP privada, loopback, APIPA, CGNAT, multicast y casos especiales conocidos.
- Compara el CIDR indicado con el catálogo de `ip_addresses` y reporta coincidencias inventariadas.
- Busca una IP y muestra el equipo que coincide en el catálogo.
- No envía pings, no barre la LAN ni afirma que un IP esté activo; un registro disponible/ocupado es solo el estado guardado en AssetDesk.

## Para la siguiente fase de detección real
La detección de hosts debe correr en un agente local autorizado dentro de la red (por ejemplo, un servicio instalado en un equipo de TI), no en el navegador del teléfono/PC ni en una Edge Function de Supabase que está fuera de la LAN.

El agente propuesto deberá:
1. Ser instalado/configurado voluntariamente por TI en una subred de su propiedad.
2. Tener CIDR permitido previamente, lista blanca de interfaces y límite de tasa, con lectura solamente (ARP/ICMP/DNS/consulta DHCP o API de switch/router autorizada).
3. Nunca hacer cambios de configuración en routers/switches ni intentar autenticación por fuerza bruta.
4. Enviar hallazgos a un endpoint protegido usando identidad del agente, nunca una service-role key dentro del frontend.
5. Guardar hallazgos separados del inventario; proponer coincidencia por IP/MAC/nombre y exigir confirmación humana antes de vincular o cambiar datos de un activo.
6. Mostrar fecha de última observación, origen del dato y nivel de confianza; ausencia de respuesta no equivale a IP libre.

## Base de datos
La migración `supabase/migrations/20261108000000_network_ranges_and_recognition.sql` añade catálogo de subredes e historial/resultados de detecciones. Está preparada en código, pero NO se ha aplicado en el proyecto Supabase real. Revisar roles/RLS y ejecutar solo tras una revisión administrativa.
