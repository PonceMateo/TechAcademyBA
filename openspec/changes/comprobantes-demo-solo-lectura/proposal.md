# Proposal

## Why

La base relacional migró de Supabase a Neon (D91), pero los comprobantes de los alumnos siguen
viviendo en Supabase Storage: en producción `STORAGE_BACKEND=local` se rechaza y el único backend
válido es `supabase`. Para mostrar la aplicación sin depender de ese bucket (y sin que una demo
parezca un comprobante real), hace falta un modo demo de solo lectura: archivos ficticios para
descargar/revisar y subida deshabilitada.

Este change es **aparte** del de la base: no se mezcla con la migración de Neon ni cambia el
comportamiento cuando el backend configurado es `local` o `supabase`.

## What Changes

- Se agrega `STORAGE_BACKEND=demo` con una implementación de solo lectura en
  `app/core/storage.py` (`AlmacenamientoDemo`).
- `leer(clave)` devuelve siempre el mismo contenido ficticio válido (un PDF mínimo con la leyenda
  de demo), sin leer disco ni red; `url_descarga()` devuelve `None`, así que la descarga sigue
  pasando por el endpoint autenticado existente, con los permisos de HU 52/54 intactos.
- La subida queda deshabilitada de forma explícita: `guardar()` y `destino_de_carga()` fallan y
  los endpoints de envío (`POST /alumno/comprobantes`, `POST .../reenviar`,
  `PUT .../archivo`, `POST .../confirmar`) responden `503` sin crear filas en carga.
  `eliminar()` es no-op: en demo no hay objetos que borrar.
- Sin fallback: `demo` solo se usa si se configura explícitamente. Un `STORAGE_BACKEND=supabase`
  mal configurado sigue fallando como hoy; `demo` nunca se activa por ausencia de configuración.
- El frontend deshabilita la acción de enviar comprobantes cuando el backend responde el `503`
  de demo y muestra el mensaje; no se toca el flujo de subida real (`local`/`supabase`).
- Sin migración Alembic: el esquema actual alcanza; los comprobantes ya cargados conservan su
  `archivo_clave`, `archivo_mime` y `archivo_sha256`, pero su descarga devuelve el ficticio.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `comprobantes-alumno`: se suma el modo demo de solo lectura y la subida deshabilitada.

## Impact

- Backend: `app/core/storage.py`, `app/core/config.py` (solo el valor admitido),
  `app/services/comprobantes.py` y `app/api/comprobantes.py` (tipos y traducción del `503`),
  `.env.example` y `docker-compose.yml` (documentar el valor).
- Frontend: pantalla de envío de comprobantes del alumno (acción deshabilitada ante el `503` de
  demo) y sus tests.
- Contratos: los endpoints de envío responden `503` en demo; lectura/descarga no cambian.
- Datos: no se crean ni se borran filas; los comprobantes existentes se muestran con el archivo
  ficticio.
