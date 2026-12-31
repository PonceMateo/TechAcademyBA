# Tasks

## 1. Backend: almacenamiento demo

- [ ] 1.1 Agregar `AlmacenamientoDemo` en `app/core/storage.py`: PDF ficticio constante en
      `leer()`, `url_descarga()` en `None`, `guardar()`/`destino_de_carga()` con
      `AlmacenamientoNoDisponible` y `eliminar()` sin efecto.
- [ ] 1.2 Aceptar `demo` en `construir_almacenamiento` y sumar el tipo a las uniones de
      `app/services/comprobantes.py` y `app/api/comprobantes.py`. Sin fallback automático.

## 2. Backend: pruebas

- [ ] 2.1 Cubrir que en demo la descarga devuelve el ficticio para el dueño y para Secretaría, y
      `404` para otro alumno (permisos sin cambios).
- [ ] 2.2 Cubrir que iniciar, reenviar, guardar y confirmar responden `503` en demo y no dejan
      filas `PENDIENTE_CARGA` ni objetos.
- [ ] 2.3 Cubrir que `supabase` sin configuración sigue fallando como hoy (sin caer a demo).

## 3. Frontend

- [ ] 3.1 Ante el `503` de demo, deshabilitar la acción de enviar y mostrar el mensaje del backend
      en la pantalla de comprobantes del alumno; el flujo `local`/`supabase` no cambia.
- [ ] 3.2 Cubrir el estado deshabilitado y el mensaje con el test de la pantalla.

## 4. Documentación y validación

- [ ] 4.1 Documentar `STORAGE_BACKEND=demo` en `.env.example`, `docker-compose.yml` y `README.md`;
      registrar la decisión en `docs/decisions.md`.
- [ ] 4.2 Ejecutar tests de backend y frontend, lint y build; validar OpenSpec en modo estricto.
