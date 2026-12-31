# Design

## Contexto

Hoy hay dos implementaciones de almacenamiento (`local` y `supabase`) detrás de la misma
interfaz (`destino_de_carga`, `guardar`, `leer`, `eliminar`, `url_descarga`), y
`construir_almacenamiento` falla sin configuración válida (HU 52: sin fallback insegura). En una
demo sobre Neon/Vercel el disco no persiste y Supabase Storage es exactamente la dependencia que
se quiere evitar.

## Decisiones

- **Tercera implementación, misma interfaz.** `AlmacenamientoDemo` cumple la interfaz actual, así
  que `services/comprobantes.py` y la API no necesitan ramas por entorno: solo cambia el tipo de
  la unión `Almacenamiento`.
- **Contenido ficticio único y válido.** `leer()` devuelve constantes en el módulo: un PDF mínimo
  (`%PDF-` … `%%EOF`, para pasar `detectar_tipo` si algún flujo lo valida) cuyo texto visible dice
  que es un comprobante ficticio de demo, sin datos de personas. No depende de `clave`: en demo no
  hay archivos reales por clave, y fabricar un contenido por alumno sería inventar datos.
- **Descarga por el endpoint, no por URL.** `url_descarga()` devuelve `None`, igual que
  `AlmacenamientoLocal`: `obtener_archivo` sirve los bytes con `Response`, después de autorizar
  (dueño o Secretaría). Ningún archivo ficticio queda en una ruta pública.
- **Subida deshabilitada en el origen.** `destino_de_carga()` y `guardar()` lanzan
  `AlmacenamientoNoDisponible`, que la capa de API ya traduce a `503`. Como `iniciar` llama a
  `destino_de_carga()` antes de confirmar la fila en carga y hace rollback si falla, en demo no
  queda ninguna fila `PENDIENTE_CARGA` huérfana; `confirmar` nunca llega a leer un archivo real.
- **`eliminar()` no-op.** En demo no se escribió nada: borrar en silencio evita que un reintento
  o una limpieza de contingencia se conviertan en un error visible.
- **Explícito, nunca fallback.** `demo` se activa solo con `STORAGE_BACKEND=demo`. Si falta
  configuración de `supabase`, el error actual se conserva; jamás se cae a demo en silencio.
  shortcut: `demo` se admite también con `APP_ENV=production`, porque una demo desplegada lo es;
  el riesgo se acota exigiendo el valor explícito y dejando la subida deshabilitada. Si alguna
  vez `demo` llegara a producción real por error, el síntoma visible es "no se pueden enviar
  comprobantes" (503), no una pérdida silenciosa de archivos.

## Fuera de alcance

- Elegir el almacenamiento definitivo de producción (reemplazo de Supabase Storage).
- Migrar o borrar los objetos que hoy viven en el bucket de Supabase.
- Mostrar en la UI un cartel "modo demo" permanente: alcanza con el mensaje del `503` al intentar
  enviar; si la demo lo necesita, se agrega en este change solo para la pantalla de envío.
