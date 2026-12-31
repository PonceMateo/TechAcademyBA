# Spec Delta

## ADDED Requirements

### Requirement: Modo demo de solo lectura para comprobantes

Con `STORAGE_BACKEND=demo`, el sistema SHALL servir un archivo ficticio fijo para cualquier
comprobante existente, a través del endpoint autenticado de descarga y con los permisos vigentes
(el alumno solo el suyo; Secretaría, cualquiera en revisión). La descarga SHALL NOT exponer URLs
públicas ni leer objetos de Supabase Storage o del disco local. La subida SHALL estar
deshabilitada: iniciar un envío, reenviar, guardar el archivo o confirmar SHALL responder `503`
sin crear filas ni objetos. El modo demo SHALL activarse solo por configuración explícita y
SHALL NOT usarse como fallback ante una configuración faltante o inválida de otro backend.

#### Scenario: Descargar un comprobante en demo
- **WHEN** el dueño o un administrador descarga el archivo de un comprobante existente con `STORAGE_BACKEND=demo`
- **THEN** el sistema devuelve el contenido ficticio de demo con el `archivo_mime` registrado, sin contactar Supabase Storage

#### Scenario: Otro alumno no ve el ficticio ajeno
- **WHEN** un alumno pide el archivo de un comprobante de otro alumno en demo
- **THEN** el sistema responde `404`, igual que fuera de demo

#### Scenario: Subir en demo
- **WHEN** un alumno intenta iniciar, reenviar, guardar o confirmar un comprobante con `STORAGE_BACKEND=demo`
- **THEN** el sistema responde `503` indicando que la subida está deshabilitada y no crea ninguna fila `PENDIENTE_CARGA`

#### Scenario: Sin fallback silencioso
- **WHEN** `STORAGE_BACKEND=supabase` no tiene `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` o `STORAGE_BUCKET`
- **THEN** el sistema sigue respondiendo `503` por falta de configuración, sin pasar automáticamente al contenido ficticio
