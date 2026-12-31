# Decisiones técnicas

Registro de las decisiones técnicas **no funcionales** del proyecto. Cada
entrada tiene **fecha y autor**. Cuando la decisión es además una decisión de
OpenSpec —alcance, contrato, modelo— el detalle largo queda en el change y acá
va el índice.

El razonamiento completo está en
`openspec/changes/bootstrap-initial-scaffold/design.md`; este archivo es el
índice de **por qué**, no el lugar donde se discuten las alternativas.

**Cómo se agrega una entrada:** se registra **antes** de aplicar el cambio, no
después. Si además se corrige la causa raíz de un error, la corrección se
registra acá con su entrada propia.

---

## Bootstrap inicial (change `bootstrap-initial-scaffold`)

Las decisiones D1 a D21 son decisiones de diseño de este change, tomadas por el
equipo antes de escribir código. Los identificadores `D1`..`D21` son los mismos
que usa `design.md`, para poder citarlos desde cualquier lado sin ambigüedad.

### D1 — Backend por capas, con una responsabilidad por directorio

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `app/core` (configuración, seguridad, dependencias), `app/models`
  (SQLAlchemy), `app/schemas` (Pydantic v2), `app/api` (rutas) y `app/services`
  (reglas de negocio). La lógica de negocio vive en `services`, nunca en las
  rutas.
- **Por qué:** las historias #23 y #27 son reglas con criterios de aceptación
  densos. En los routers terminarían duplicadas cuando lleguen las HU que las
  consumen.
- **Alternativa descartada:** arquitectura por feature vertical, un directorio
  por HU. Con un equipo de tres genera muchos archivos chicos y esconde el
  dominio.

### D2 — JWT stateless y dependencias de autorización reutilizables

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** login por email y contraseña contra hash bcrypt, JWT con el `rol`
  como claim y una dependencia `require_roles(...)` reutilizable. Sin estado de
  sesión en servidor.
- **Por qué:** el token tiene que viajar al frontend. Acá no hay logout global,
  no hay revocación por token, y `must_change_password` se lee de la base en
  cada login.
- **Alternativa descartada:** sesiones con cookie, que obligarían a configurar
  CORS con credenciales y a manejar cookies desde Vite sin ganancia.

### D3 — Tres roles: Administración, Docente, Alumno

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** un rol por sección. Administración y Secretaría son **un mismo
  rol**, `ADMIN`, que la UI etiqueta "Secretaría".
- **Por qué:** en la entrevista quedan tres secciones (alumnos, profesores,
  secretaría). No hay un cuarto rol para el personal contable que la
  transcripción menciona al pasar. El prototipo lo refuerza con el pie
  `Secretaria BA`.

### D4 — `Usuario` como identidad única, con vínculos opcionales

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `usuario` tiene `rol`, `email` único, `password_hash`,
  `must_change_password`, `is_active` y dos FKs nulas: `docente_id` y
  `alumno_id`. Un CHECK valida la correspondencia: `ADMIN` no tiene ninguno;
  `DOCENTE` tiene docente y no alumno; `ALUMNO` tiene alumno y no docente.
- **Por qué:** el login es por email y tanto el alta de docente (#9) como la de
  alumno (#13) generan credenciales. Dos tablas de identidad obligarían a
  duplicar el login o a agregar una tabla puente igual de compleja.

### D5 — Unicidad de email global, unicidad de documento por padrón

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `usuario.email`, `docente.email` y `alumno.email` son únicos
  cada uno, lo que da unicidad global de email. `docente.dni` es único en el
  padrón de docentes y `alumno.documento` en el de alumnos; los documentos **no**
  son únicos de forma cruzada.
- **Por qué:** un mismo DNI puede aparecer como docente y como alumno (un
  profesor que cursa), y las historias #9 y #13 hablan de unicidad "del
  docente" y "del alumno", no del sistema.
- **Consecuencia:** si el cliente confirma que nadie puede ser docente y alumno
  a la vez, es una migración de una línea.

### D6 — Columnas normalizadas para las unicidades tolerantes a formato

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `curso` guarda `codigo` y `nombre` (lo que se muestra) más
  `codigo_norm` y `nombre_norm` con índice único. La normalización es
  mayúsculas, sin acentos y solo alfanuméricos. Igual para `empresa.cuit_norm`
  y para los documentos, que se guardan solo con dígitos y se formatean al
  presentar.
- **Por qué:** la historia #1 exige que `CUR-101` y `CUR101` colisionen, y el
  Excel tiene exactamente ese duplicado. Un índice único sobre la columna cruda
  no lo logra, y guardar solo el valor normalizado haría perder lo que el
  operador escribe, que es lo que hay que mostrar.
- **Alternativa descartada:** índice único funcional sobre
  `upper(regexp_replace(...))`. Funciona en PostgreSQL pero es opaco, no se
  reutiliza entre tablas y no se consulta desde el ORM con facilidad.

### D7 — `Imputacion` con destino único, preparada para `Cuota`

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `imputacion` tiene `cobranza_id`, `monto` y dos FKs nulas:
  `inscripcion_id` y `empresa_id`, con CHECK
  `num_nonnulls(inscripcion_id, empresa_id) = 1`.
- **Por qué:** una cobranza se reparte entre varios alumnos y también puede
  imputarse a una empresa (#23). Cuando llegue `Cuota` se agrega `cuota_id` nula
  y se relaja el CHECK: la adición no rompe datos ni referencias.
- **Alternativas descartadas:** una tabla por tipo de imputación (tres tablas y
  tres rutas de escritura para dos destinos) y polimorfismo
  `destino_tipo`/`destino_id` sin FK (pierde la integridad referencial).

### D8 — El saldo de una cobranza se valida en servicio, no en base

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la regla "la suma de imputaciones no supera el importe" se
  implementa en el servicio, dentro de una transacción, tomando la cobranza con
  `SELECT ... FOR UPDATE` antes de calcular el saldo.
- **Por qué:** no se puede expresar como CHECK en PostgreSQL porque abarca filas
  de otra tabla. El lock de fila serializa las imputaciones concurrentes de la
  misma cobranza.
- **Riesgo asumido:** si alguien escribe imputaciones por SQL directo, la
  garantía no aplica. Se cubre con test y el acceso a la base es del equipo.

### D9 — El estado de habilitación se calcula, nunca se guarda

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `inscripcion` **no** tiene columna de estado de habilitación. Lo
  que se guarda es `override_habilitacion`: estado forzado, motivo, usuario,
  fecha e indicador de vigencia.
- **Por qué:** la historia #27 exige recálculo automático y la #30 que quitar el
  forzado devuelva el estado al cálculo. Un estado persistido obliga a
  resincronizar sin parar y produce estados mentirosos: es exactamente el
  problema que ya sufre el Excel del cliente.
- **Consecuencia para el maquetado:** como no hay endpoint que calcule, el
  estado y la causa viajan literales en los datos de ejemplo. El maquetado **no
  calcula** nada.

### D10 — Cantidades derivadas, no columnas

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** no se persisten `vacantes`, ni el saldo no imputado de una
  cobranza, ni los totales de asistencia. Se derivan por consulta.
- **Por qué:** las historias #6 y #23 exigen explícitamente que no exista
  recálculo manual. Una columna persistida se desincroniza apenas alguien
  inscribe.
- **Trade-off:** recomputar en cada listado. A la escala declarada (8 alumnos,
  10 comisiones) es irrelevante; cuando no lo sea se agrega un índice o una
  vista materializada sin cambiar el contrato.

### D11 — `Cuota` queda fuera de la migración inicial

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** no se crea `cuota` ni ninguna tabla de esquema de cobro. Se
  registra como decisión pendiente.
- **Por qué:** el esquema de cobro se define con el cliente antes de implementar
  la historia #27. Fijarlo ahora sería adivinar, y desarmar una migración
  aplicada es más caro que esperar.
- **Consecuencias, y hay que ser honesto con esto:** la historia #27 **no es
  implementable** hasta que `Cuota` exista, porque su regla habla de "cuota
  vigente" y "cuota vencida"; y las causas "cuota vencida" y "saldo pendiente"
  del maquetado son **texto de ejemplo**, no reglas.

### D12 — `Cobranza` con tres estados

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** los estados de `cobranza` son `ACREDITADO`, `OBSERVADO` y
  `RECHAZADO`.
- **Por qué:** la historia #24 solo ensaya dos estados, pero la #27 y la #40
  nombran los tres. Con dos, habría que mapear `RECHAZADO` sobre `OBSERVADO` y
  se perdería una distinción que el cliente ya usa en su planilla.
- **Trade-off:** la transición `OBSERVADO → ACREDITADO` no tiene historia propia.
  Se registra el estado actual con usuario y fecha; el historial queda en
  `audit_log`.

### D13 — La capa `src/services/` es la única frontera de datos del frontend

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `src/services/` expone funciones asíncronas. Los datos viven en
  `src/mocks/`. Una fábrica resuelve implementación mock o real según variable
  de entorno. Los componentes no importan mocks ni conocen la fuente.
- **Por qué:** la diferencia entre un maquete que se tira y uno que se conserva
  está acá. Si los componentes leen mocks de forma síncrona, el día que haya API
  hay que reescribir cada componente. Con esta frontera, cambiar la fábrica
  cambia **un** archivo.
- **Trade-off:** ceremonia asíncrona en un maquetado sin backend. Es el costo
  que compra la reutilización.

### D14 — Solo el login es real; el resto usa datos de ejemplo

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el frontend hace exactamente una llamada de red: autenticar y
  leer la sesión.
- **Consecuencias:** el cliente HTTP de la API queda deliberadamente mínimo, no
  se valida todavía la configuración de CORS para el resto de las rutas, y la
  tabla de ruteo ya queda en su forma final.
- **Mitigación:** el servidor de desarrollo de Vite hace proxy de `/api` hacia
  el backend, de modo que más adelante no haya que cambiar de origen.

### D15 — Pruebas contra PostgreSQL real, nunca SQLite

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `pytest` corre contra la base de `docker compose` o contra el
  service de GitHub Actions. Fixtures con motor a nivel de sesión y rollback por
  test.
- **Por qué:** el modelo usa `num_nonnulls`, índices únicos sobre columnas
  normalizadas, CHECKs con `CURRENT_DATE` y columnas con zona horaria. SQLite no
  tiene nada de eso: una suite en SQLite pasaría y la migración fallaría
  después.
- **Alternativa descartada:** SQLite para tests rápidos. Rechazada explícitamente.

### D16 — Una migración inicial de Alembic, revisada a mano

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la migración inicial se autogenera desde los modelos y después se
  edita a mano, porque Alembic **no emite** CHECK constraints ni índices sobre
  columnas normalizadas.
- **Por qué dejarlo explícito:** es el paso donde más se cuelan errores
  silenciosos. Un `autogenerate` en verde no significa que la restricción de la
  historia #15 exista.

### D17 — `EmailService` con resultado explícito en lugar de excepción

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** interfaz con una implementación de desarrollo que loguea. El
  envío devuelve un resultado con éxito o fallo y **no** lanza excepción, para
  que la operación de negocio que lo originó no se revierta.
- **Por qué:** la historia #13 dice que si el alta se completó pero el mail
  falló, el alumno queda registrado y el administrador debe ser informado. Con
  excepciones, el `except` tendría que distinguir "falló el alta" de "falló el
  mail".
- **Decisión diferida:** el proveedor se elige por configuración en el change
  siguiente. La interfaz no cambia.

### D18 — El seed deja las tres cuentas demo sin cambio de contraseña pendiente

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el modelo dice que las cuentas de docente y alumno nacen con
  `must_change_password = true`. El seed **excepción**: deja en `false` las tres
  cuentas de demostración.
- **Por qué:** este change no implementa el cambio de contraseña. Si el seed
  marcara la cuenta como pendiente, el usuario caería en un flujo inexistente y
  no llegaría al shell. Es una concesión del entorno de demostración, no del
  modelo.
- **Consecuencia:** la regla "nace con pendiente" queda sin probar de punta a
  punta acá. Se cubre con las historias #11 o #13.

### D19 — Cambios de código en el mismo idioma que el código

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** reglas de nombres, UI en es-AR y entidades de dominio en español
  sin tildes (`Comision`, `Inscripcion`, `Cobranza`).
- **Por qué:** esos nombres son el lenguaje del cliente, no una traducción.
  Forzar nombres en inglés obliga a un diccionario mental permanente entre el
  código y la HU que lo origina, en un proyecto cuya fuente de verdad son 47
  historias en español. El glosario traduce hacia afuera.

### D20 — Los ítems Won't se muestran, no se esconden

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** cada historia Won't tiene un ítem de navegación deshabilitado con
  la etiqueta "Próximamente", sin contenido detrás.
- **Por qué:** el cliente necesita ver el alcance completo para decidir entre
  los dos caminos de MVP. Mostrar el hueco es más honesto que ocultarlo.
- **Alternativa descartada:** no renderizar el ítem, porque el prototipo y el
  backlog no coinciden al 100% y el ítem deshabilitado documenta la diferencia.

### D21 — Trazabilidad por referencia, no por cierre

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** cada HU maquetada se referencia con `Refs #N`. `Closes #N` se
  usa solo cuando la HU cumple **todos** sus criterios de aceptación.
- **Por qué:** este change maqueta. Si cerráramos issues, el backlog mentiría
  sobre el estado real del producto.

---

## Altas de catálogo y docentes (change `altas-catalogo-docentes`)

D32 a D36 son decisiones del change `altas-catalogo-docentes`, que rompe tres contratos
de `domain-schema`: el código del curso pasa a generarlo la base, el de la comisión pasa a
ser derivado y el CUIL del docente deja de ser obligatorio.

**Los identificadores D22 a D31 están citados en el código y en el `design.md` del bootstrap,
pero nunca llegaron a tener entrada acá.** El hueco queda a propósito: los números están
reservados para que las decisiones que los citan no cambien de dirección. Cuando esas
entradas se escriban, van en su lugar y no se renumeran las de acá.

### D32 — El código del curso lo genera el sistema, y los del Excel se descartan

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `curso.codigo` pasa a ser una **columna generada y almacenada por la base**,
  `GENERATED ALWAYS AS ('CUR' || lpad(id::text, greatest(3, length(id::text)), '0')) STORED`,
  y el número sale del **identificador de la fila**, que ya es autoincremental y nunca se
  reutiliza. El operador **no lo carga**: el alta de un curso admite solo el nombre y una
  descripción opcional, y un `INSERT` que informe `codigo` es rechazado por PostgreSQL. Se
  elimina `curso.codigo_norm` y el índice único pasa a `uq_curso_codigo`.
- **Por qué:** había dos verdadades —el `DEFAULT` de la migración y la lógica del servicio—
  que se desincronizaban sin que nada avisara. Con la columna generada, el valor es el de la
  fila por definición.
- **Los códigos que trae el Excel del cliente (`CUR101`, `CUR-101`, `103`, etc.) se
  descartan a propósito** y no se intenta preservarlos. Las variantes sucias del nombre
  (`"Curso Python"`, `"curso  de  python"`, `"Py 101"`) se resuelven con `nombre_norm`
  durante la migración del Excel, que todavía no está escrita. **El Excel es el problema, no
  la solución:** un código que el sistema genera no se preserva para acomodarse a una planilla
  que el proyecto quiere reemplazar.
- **Consecuencia anotada:** cuando se importe el Excel, **los códigos de las comisiones
  también se regeneran**, porque sus `curso_id` se resuelven por `nombre_norm` y su número
  sale del orden de aparición en la planilla. Si la planilla cruza comisiones con cursos por
  código, ese casamiento lo resuelve el importador, no el esquema.
- **`greatest` no es cosmético:** `lpad(texto, largo, relleno)` **trunca** cuando el texto ya
  es más largo que el largo pedido, así que `lpad('1000', 3, '0')` devuelve `'100'`. Sin
  `greatest`, el curso 1000 recibiría `CUR100`, que ya es del curso 100, y su alta fallaría
  por una colisión de código con un error que no señala la causa.
- **El CHECK `curso_codigo_obligatorio` se conserva** aunque la expresión no pueda producir
  una cadena vacía: forma parte del conjunto de obligatorios de M4 y `test_migration.py` lo
  verifica uno por uno. Sobrar no cuesta nada; faltaría, alguien lo sacaría de la lista sin
  darse cuenta de que estaba dejando la regla coja.
- **Dónde:** `app/models/catalogo.py` (`Curso.codigo`, `EXPRESION_CODIGO_CURSO`),
  `alembic/versions/0002_altas_catalogo.py`, `app/tests/test_codigo_curso.py`.

### D33 — El CUIL del docente pasa a ser opcional, y eso revierte D27

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `docente.cuil` deja de ser `NOT NULL` y se elimina el CHECK
  `docente_cuil_obligatorio`. **Alcance del revert, explícito: se revierte la
  obligatoriedad; no se borra la columna ni el índice**, y la fila de Rita Molina conserva su
  CUIL en `CUENTAS_DEMO`.
- **Por qué:** en esta fase los docentes **no son personas reales**, así que un CUIL
  inventado es peor que ningún CUIL. Un `27-34567890-7` fabricado no identifica a nadie para
  liquidar y después hay que ir a corregirlo. La columna queda porque el instituto liquida
  con el CUIL y va a hacer falta apenas haya docentes reales.
- **Alcance del revert respecto de D27:** D27 decía que el CUIL era obligatorio porque es el
  identificador con el que el instituto liquida. Ese razonamiento sigue siendo cierto y la
  columna no se borra; lo que cambia es que **esta fase no tiene docentes reales**, y el
  requisito lo satisfacen el DNI y el correo, que sí obligatorios.
- **`uq_docente_cuil` sobrevive a los nulos:** PostgreSQL admite varios nulos en un índice
  único, así que el índice no estorba mientras los docentes no tengan CUIL y sigue sosteniendo
  la unicidad en cuanto empiecen a tenerlo.
- **Consecuencia en el seed:** `_upsert_docente` buscaba al docente por `cuil`, que era único
  y obligatorio. Una columna que admite nulos no puede ser la clave natural del upsert, así que
  pasa a buscar por `dni_norm`, que sigue siendo única, obligatoria y la tiene la fila de
  ejemplo.
- **Origen del requisito:** el CUIL lo pidió **el equipo** al derivar el modelo, no el cliente:
  el CSV de historias nunca lo menciona. Por eso esto es una corrección de una decisión propia
  y no una negociación de alcance.
- **Dónde:** `app/models/padron.py` (`Docente.cuil`), `app/services/seed.py`
  (`_upsert_docente`), `alembic/versions/0002_altas_catalogo.py`.

### D34 — El código de la comisión es derivado, y lo único real es `(curso_id, numero)`

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** se elimina la columna `comision.codigo` con su índice único y su CHECK de
  obligatorio. Entra `numero: Integer NOT NULL` con `ck_comision_numero_positivo` y
  `uq_comision_curso_numero`, incremental **por curso**: el máximo de los números de ese curso
  más uno. El código pasa a ser un **valor derivado**, `{curso.codigo}-{numero}`
  (`CUR001-1`), armado en una propiedad del ORM y en el serializador de la API.
- **Por qué:** no es una columna porque no hay nada que el operador escriba ni nada que pueda
  quedar viejo —si el curso cambiara de código, el derivado cambiaría solo—. Y la numeración
  es una derivación por consulta, que es el criterio de D10: un contador persistido se
  desincroniza apenas alguien borre o migre una fila.
- **La carrera entre dos altas simultáneas la corta el índice único**, y la API la traduce a
  un 409. **Techo asumido:** a la escala declarada del proyecto (10 comisiones, D10) **no hace
  falta una secuencia por curso ni un lock**. Si el volumen de altas simultáneas llegara a
  importar, el arreglo es un `SELECT ... MAX(numero) ... FOR UPDATE` sobre el curso, y no toca
  el contrato. Atajo deliberado, no arquitectura.
- **Por qué `(curso_id, numero)` y no un único global:** el código derivado ya incluye el
  curso, así que dos cursos distintos pueden tener ambos el número 1 sin colisionar.
- **Por qué `numero` como columna y no una secuencia por curso:** una secuencia por curso es un
  objeto del esquema que hay que mantener alineado y que además no sobrevive bien a un
  borrado. El máximo por consulta es una consulta.
- **Dónde:** `app/models/catalogo.py` (`Comision.numero`, `Comision.codigo`),
  `alembic/versions/0002_altas_catalogo.py`.

### M33 — Las formas reales del primer contrato de API, y el fin de la provisoidad de M17

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el change `altas-catalogo-docentes` escribió los primeros endpoints reales y
  **confirma** los cuatro caminos de M17 sin cambios: `GET`/`POST /cursos`, `GET`/`POST
  /comisiones`, `GET`/`POST /docentes` y `GET /sedes`. Las formas de entrada y de salida
  quedan fijadas acá.
- **Por qué:** M17 dejó los caminos como provisionales y puso la condición de que el primer
  endpoint real los confirmara o los corrigiera. Confirmó: los nombres por recurso y por verbo
  que ya estaban escritos en `PATHS` son los correctos, así que el mapa no se tocó.
- **Formas de entrada.** El alta de curso admite **solo** `nombre` y `descripcion` opcional; el
  alta de docente admite `nombre`, `apellido`, `dni`, `email` y `telefono` opcional; el alta de
  comisión admite `curso_id`, `docente_id`, `dias_horarios`, `arancel`, `cupo_maximo`,
  `modalidad` y `sede_id` opcional. Los tres esquemas son `extra="forbid"`, así que un campo
  que no está en la lista —un `codigo` en el curso, un `cuil` en el docente— es un **422** y no
  un campo que se ignora en silencio.
- **Formas de salida.** El curso sale con `id`, `codigo`, `nombre`, `descripcion`. La comisión
  sale con `id`, `codigo` (el **derivado**, D34), `curso` anidado, `docente_id`,
  `docente_nombre`, `dias_horarios`, `cupo_maximo`, `arancel`, `modalidad`, `sede_id`,
  `sede_nombre` y `vacantes`. El docente sale con `id`, `nombre`, `apellido`, `dni`, `cuil`
  (puede venir `None`, D33), `email`, `telefono`, `activo` y `cantidad_comisiones`.
- **Códigos de error.** 401 sin token o con token inválido; 403 con un rol que no sea `ADMIN`;
  404 si el curso, el docente o la sede de un alta de comisión no existen; **409** si el nombre
  del curso, el DNI o el email ya están registrados, y también 409 en la carrera entre dos
  altas simultáneas, con un mensaje que en un caso pide corregir el formulario y en el otro
  reintentar; 422 si falta un campo obligatorio, si el cupo o el arancel no son positivos, si
  la comisión es virtual y trae sede, o si el email no tiene forma. El `sede_id` del alta de
  comisión es opcional en toda modalidad (M35).
- **`vacantes` en la respuesta de la comisión, y por qué no cierra la historia #6.** La tabla de
  Administración ya tenía esa columna, y dejarla en blanco sería una regresión visible, así que
  la respuesta la trae **derivada** por consulta, que es lo que D10 ya decidió. La #6 sigue
  abierta porque además necesita el caso de extremo a punta con una inscripción real.
- **Pendiente que queda:** los caminos de alumnos, empresas, cobranzas, habilitaciones, clases y
  los shells de docente y de alumno siguen sin endpoint y siguen siendo provisionales.
- **Dónde:** `backend/app/api/catalogo.py`, `backend/app/api/padron.py`,
  `backend/app/schemas/catalogo.py`, `backend/app/schemas/padron.py`,
  `backend/app/services/catalogo.py`, `backend/app/services/padron.py`.

### M34 — `get_db` no confirma, así que el primer servicio que escribe confirma

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `get_db` cierra la sesión sin confirmar, y lo hizo así porque hasta ahora la
  única ruta que escribía era el seed, que confirma por su cuenta. Los servicios de alta
  confirman: `flush()` para obtener el identificador y el valor generado, `commit()`, y después
  `refresh()`.
- **Por qué:** poner el `commit` en la ruta se lee como un detalle de transporte en una capa que
  no debería saber de transacciones (D1), y ponerlo en una dependencia obligaría a todos los
  endpoints a escribir, aunque leer no necesita confirmar nada. En el servicio, un
  `crear_curso` que se use desde un script o desde una tarea programada confirma igual.
- **El `refresh` posterior al `commit` no es opcional:** un `INSERT` no devuelve el valor de una
  columna generada, así que sin él la respuesta de `POST /cursos` devolvería `codigo = None`.
- **Dónde:** `backend/app/core/database.py`, `backend/app/services/catalogo.py`,
  `backend/app/services/padron.py`.

### M35 — La sede es opcional en toda modalidad, y el CHECK invierte su dirección

- **Fecha:** 2026-10-07
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `comision.sede_id` es **opcional en toda modalidad**. El CHECK
  `modalidad_presencial_requiere_sede` (`modalidad = 'VIRTUAL' OR sede_id IS NOT NULL`) se
  reemplaza por `modalidad_virtual_sin_sede` (`modalidad <> 'VIRTUAL' OR sede_id IS NULL`): deja de
  exigir sede y pasa a **prohibirla** en Virtual.
- **Por qué invierte y no desaparece.** "Dejar de exigir" y "no exigir nunca" no son lo mismo. De
  las cuatro combinaciones de modalidad por `sede_id`, el viejo rechazaba `(PRESENCIAL, NULL)` y el
  nuevo rechaza `(VIRTUAL, con sede)`: no son la negación el uno del otro, y por eso la migración no
  puede ser un `drop` y nada más. Se prohíbe en lugar de permitirla porque una comisión virtual con
  `sede_id` es el dato incoherente que el formulario no renderiza.
- **La regla vive en un solo lugar.** No hay `model_validator` en `ComisionCreate` ni validación en
  el frontend: son CHECK de la base, y una regla que se sostiene en dos lugares es una regla que se
  desincroniza (el docstring de `crear_comision` ya lo decía). El 422 de virtual con sede sale del
  `IntegrityError` que traduce `_regla_de_alta_rota`, igual que el del cupo y el del arancel, y su
  texto sigue siendo el crudo de PostgreSQL.
- **La migración `0003_sede_opcional_comision` pone en `NULL` la sede de las virtuales.** El CHECK
  anterior **permitía** virtual con sede, así que sobre cualquier base poblada el
  `create_check_constraint` a secas falla. Lo que se pierde con ese `UPDATE` es exactamente el dato
  que el CHECK nuevo prohíbe: no se destruye nada con significado. Es una migración que **reescribe
  filas**, así que se aplica antes de desplegar el backend nuevo.
- **El `downgrade` no repara los datos, falla.** Restaura el CHECK viejo y deja que la base lo
  rechace si quedan comisiones presenciales sin sede, con el mismo criterio que el `downgrade` del
  CUIL en `0002_altas_catalogo`: rellenar sedes inventadas mentiría sobre el estado del esquema.
- **Dónde:** `backend/app/models/catalogo.py`, `backend/alembic/versions/0003_sede_opcional_comision.py`,
  `backend/app/api/catalogo.py`, `backend/app/services/catalogo.py`, `backend/app/schemas/catalogo.py`,
  `frontend/src/admin/CoursesPage.jsx`.

### D35 — Todos los montos quedan en pesos argentinos

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el arancel de la comisión y todos los montos de cobranza están en **pesos
  argentinos**. No hay columna de moneda, no hay tipo que la admita y no hay conversión en el
  código: un monto es un `Numeric(14, 2)` y se muestra con el formato de es-AR.
- **Por qué:** cierra **P4**. El pendiente se abrió porque el Excel del cliente tenía al menos un
  cobro en dólares y el modelo asumía pesos, así que había que saber cuál de las dos cosas
  cambia. Cambia la suposición: los dólares del Excel son un dato de la planilla, no una
 exigencia del sistema.
- **No hay cambio de código por moneda.** `Comision.arancel` y `Cobranza.importe` ya usan
  `Numeric(14, 2)` —el alias `MONEY` de `models/catalogo.py`—, y el saldo no imputado ni siquiera
  es una columna porque se deriva (D10). La spec `domain-schema` ya decía que los montos son
  pesos. D35 escribe la decisión que el modelo y la spec ya asumían; no los cambia.
- **Consecuencia:** si algún día entra una cobranza en otra moneda, es **otro change**: o una
  columna de moneda con su tipo de cambio y su fecha, o una conversión explícita antes de
  escribir. Agregar la columna más adelante es barato; que dos montos de distinta moneda terminen
  restados en el mismo saldo sin que nadie lo note, no.
- **Dónde:** `docs/decisions.md` (P4), `backend/app/models/catalogo.py`,
  `backend/app/models/cobranza.py`.

### D36 — El modo por defecto de los datos pasa a ser la API, y lo que falta cae al ejemplo

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `resolveApiMode()` devuelve `api` salvo que la variable de entorno diga `mock`
  explícitamente. Esto **modifica D14**, que dejaba la pantalla sin datos reales detrás.
- **Por qué:** con el modo de ejemplo por omisión, el botón de "guardar curso" no guardaba nada y
  la secretaría se enteraba de eso el día que le sobraba una tarea. El problema no es que el
  ejemplo exista: es que fuera el camino por defecto de lo que sí se guarda.
- **Cómo se reparte lo que todavía no existe.** Las **lecturas** caen al ejemplo **solo con un
  404**. Un 404 es la ausencia de endpoint, que es el único caso en que el ejemplo es una
  respuesta honesta: no hay dato que mostrar. Un 500 o un error de red **no** caen, porque un
  ejemplo mostrado como si fuera un dato hace creer que la pantalla funciona.
- **Los POST nunca caen.** Es lo más importante de la decisión. Un alta que no llega a la base
  tiene que fallar y decir que no se guardó; si cayera, escribiría en un arreglo de memoria, la
  pantalla confirmaría un curso que no existe y el equipo se iría creyendo que el sistema guarda.
  La lista de métodos que escriben es explícita, y no un patrón de nombre, porque equivocarse
  ahí no da un test rojo: da una demo que miente.
- **Techo, y es el punto flojo de esta decisión.** La caída al ejemplo se borra cuando el shell
  tenga todos sus endpoints. Es un atajo deliberado para no dejar media pantalla vacía mientras
  faltan los endpoints de alumnos, empresas, cobranzas, habilitaciones y clases; no es una
  arquitectura. Un día que haya que depurar por qué una pantalla muestra datos de ejemplo, la
  primera pregunta es si ya llegó la hora de borrar `conEjemploEnAusencia`.
- **Dónde:** `frontend/src/services/dataSourceFactory.js`,
  `frontend/src/services/apiDataSource.js`, `docker-compose.yml`, `frontend/src/test/setup.js`.
- **Modificación (2026-10-15): se retira la caída al ejemplo.** El "techo" de arriba ya no es un
  pendiente. `resolveApiMode()` y `VITE_API_MODE` desaparecen: la fuente de ejecución es siempre la
  API real y un 404 se propaga como cualquier otro error. El atajo existía para no dejar media
  pantalla vacía mientras faltaban los endpoints; el equipo priorizó que ninguna pantalla muestre
  maqueta como si fuera un dato.
- **Dónde de la modificación:** `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/dataSourceFactory.js`, `.env.example`, `docker-compose.yml`.

---

## Correcciones al modelo de dominio

### M1 — La unicidad global de email se sostiene en base y en servicio, no solo en base

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** D5 declara que `usuario.email`, `docente.email` y `alumno.email`
  son únicos cada uno, "lo que garantiza unicidad global de email entre los tres
  padrones". **Eso no es cierto a nivel de base de datos**: un índice único es por
  tabla, así que tres índices únicos no impiden que una dirección esté en dos
  padrones a la vez. Lo que sí se sostiene:
  - cada padrón es único contra sí mismo, por índice único en base;
  - `usuario.email` es único de forma global, y es la tabla de identidad;
  - la unicidad **cruzada** entre `docente` y `alumno` la verifica
    `app/services/emails.py`, dentro de la transacción de alta, y lanza
    `EmailAlreadyRegistered`.
- **Por qué:** no se eligió una tabla `email_reservado` ni una clave foránea
  cruzada entre `docente` y `alumno` porque las dos cosas agregan estructura para
  sostener una restricción que además depende de una regla de negocio ("¿una persona
  puede ser docente y alumna a la vez?"), y esa pregunta sigue abierta en el
  diseño. Si el cliente la confirma, la función de servicio alcanza y la base no
  cambia.
- **Efecto colateral aceptado:** un `INSERT` directo a `docente` o a `alumno` con un
  email que ya existe en el otro padrón entra sin quejarse. El acceso directo a la
  base es del equipo, igual que el riesgo que ya asume D8 con el saldo de una
  cobranza.
- **Dónde:** `app/models/padron.py`, `app/services/emails.py`.

### M2 — `comision` no tiene columna `estado`

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la tabla de entidades de `design.md` lista `estado` en `comision`, pero
  el mismo documento, en *Gaps abiertos* #14, deja constancia de que los siete estados
  de comisión que tiene la planilla del cliente **no se modelan** porque ninguna
  historia Must ni Should los necesita. Modelar una columna de estado sin conjunto de
  valores definido sería dejar un enum libre, que es exactamente el problema del Excel
  que el proyecto quiere reemplazar. La baja lógica va con `activo`.
- **Por qué:** la lectura que respeta las dos afirmaciones es que `estado` no se
  modela. Si aparece una historia que lo necesite, se abre junto con ella.
- **Dónde:** `app/models/catalogo.py`.

### M3 — `nomina_empleado.tipo_contrato` existe para sostener una restricción

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `nomina_empleado` tiene una columna desnormalizada `tipo_contrato`, con
  clave foránea compuesta contra `contrato_corporativo(id, tipo)` y un CHECK
  `tipo_contrato = 'CURSO_FORMAL'`. La regla "una charla cerrada no genera nómina"
  (historia #19) queda así en la base y no solo en el servicio: un `INSERT` directo no
  la puede esquivar.
- **Por qué:** la alternativa era validar la regla en el servicio, que es lo que hace
  D8 con el saldo de una cobranza, pero ahí el riesgo asumido es acotado a "nadie
  escribe por SQL directo". Acá la alternativa era dejar el único rastro de la charla
  en el propio `audit_log`. Cuesta una columna.
- **Costo:** `contrato_corporativo` necesita `UNIQUE (id, tipo)`, que es redundante
  contra la clave primaria pero es lo que permite la clave foránea compuesta.
- **Dónde:** `app/models/inscripciones.py`.

### M4 — "Obligatorio" incluye la cadena vacía

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** los campos que la spec declara obligatorios llevan, además de
  `NOT NULL`, un CHECK `columna ~ '[^[:space:]]'`: `curso.codigo`, `curso.nombre`,
  `sede.nombre`, `comision.codigo`, `comision.dias_horarios`, `docente.cuil`,
  `docente.email`, `docente.nombre`, `docente.apellido`, `alumno.nombre`,
  `alumno.email`, `usuario.email`, `usuario.nombre`. De esa lista, `docente.cuil` ya no está:
  D33 lo volvió opcional y le sacó el CHECK.
- **Por qué:** `NOT NULL` solo rechaza la ausencia de valor. Una cadena vacía o de
  espacios es un campo obligatorio no informado, y la historia #1 pide que el sistema
  lo indique. La expresión es una clase de carácter y no `length(btrim(...))` porque
  `btrim` solo recorta espacios: un valor que sea un tabulador también está vacío.
- **Dónde:** `app/models/base.py` (`no_vacio`), y las tablas que las usan.

### M5 — La dependencia de autorización por rol vive en `app/api/deps.py`

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** D1 reserva `app/core` para configuración, seguridad y dependencias. La parte
  criptográfica de la autenticación —hash de contraseñas y firma del token— quedó en
  `app/core/security.py`, que es la base de la pirámide. Las dependencias de FastAPI que
  resuelven la **cuenta** (`get_current_user` y `require_roles(...)`) quedaron en
  `app/api/deps.py`, junto a las rutas que las usan.
- **Por qué:** `get_current_user` necesita `app.models.Usuario`, y `app/core` no puede
  importar `app.models`: la prueba de capas del work unit 3
  (`test_layers.py::test_las_capas_no_se_importan_entre_si_de_modo_inesperado`) lo verifica
  y lo considera un invariante, no una preferencia. La lectura que respeta D1 y ese
  invariante a la vez es que `core` aloja la seguridad y las dependencias que no dependen del
  dominio —`get_db` ya es una— y la capa de API aloja las que sí.
- **Alternativa descartada:** aflojar la prueba de capas para meter `require_roles` en
  `app/core`. Habría sido cambiar una decisión del work unit 3 para acomodar un archivo
  nuevo, y la prueba existe justo para que nadie lo haga por comodidad.
- **Consecuencia:** `require_roles` sigue siendo reutilizable por cualquier endpoint, que es
  lo que exige la spec: todas las rutas viven en `app/api`.
- **Dónde:** `app/core/security.py`, `app/api/deps.py`, `app/services/auth.py`.

### M6 — El correo de acceso de una cuenta es el mismo que su correo de padrón

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la carga inicial crea el `docente` y su `usuario` (o el `alumno` y su
  `usuario`) con **la misma dirección de correo**, y al validar la unicidad cruzada de M1
  excluye los registros de la propia persona con `exclude_docente_id` /
  `exclude_alumno_id` / `exclude_usuario_id`.
- **Por qué:** D4 hace de `usuario` la identidad única y el login es por correo, así que la
  misma persona tiene que tener la misma dirección en los dos lados. Los `exclude_*` ya
  existen para esto —están pensados para que "un docente pueda guardar su propio perfil sin
  que su propia fila lo bloquee"— y son el mecanismo correcto, no un parche. Además, la
  cuenta se busca **antes** de validar la unicidad: si se validara después, la segunda
  corrida de la carga encontraría su propia cuenta y se declararía en conflicto consigo misma,
  y la idempotencia de 6.2 se rompería.
- **Efecto aceptado:** la dirección de una persona queda escrita en dos tablas. Es
  intencional: es la misma persona y el índice único de cada padrón sigue sosteniendo la
  unicidad dentro de cada uno. La unicidad **cruzada** entre `docente` y `alumno` la sigue
  verificando el servicio, como en M1.
- **Dónde:** `app/services/seed.py`.

### M7 — El token afirma la identidad; la base manda sobre la cuenta

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `get_current_user` resuelve el `sub` del token contra `usuario` en **cada**
  request. El claim `rol` se lee pero no decide: el rol que manda es el de la fila. Una
  cuenta con `is_active = false`, o que ya no existe, produce el mismo `401` genérico que un
  token roto.
- **Por qué:** el token es stateless (D2), pero "sin estado de sesión" no significa "sin
  fuente de verdad". Con el claim solamente, una cuenta dada de baja seguiría operando
  hasta que venciera el token —hasta ocho horas— y `must_change_password` sería una foto del
  momento del login en lugar del valor vigente. El costo es una consulta por request sobre
  una tabla de identidad con índice por clave primaria.
- **Alternativa descartada:** confiar en el claim `rol` y no consultar la base. Es más rápido,
  y es exactamente el diseño que hace que revocar un acceso tarde horas.
- **Consecuencia:** un token falsificado con `rol: ADMIN` sobre una cuenta `ALUMNO` sigue
  siendo rechazado con 403 por la ruta de administración. Hay una prueba que lo comprueba.
- **Dónde:** `app/api/deps.py`.

### M8 — El costo de bcrypt es configurable, y la suite lo baja

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `BCRYPT_ROUNDS` (12 por defecto, mínimo 4) determina el costo de cómputo de
  bcrypt. `app/tests/__init__.py` lo baja a 4 antes de que se importe nada de la aplicación.
- **Por qué:** `design.md` lo anticipa en *Riesgos*: bcrypt es lento **por diseño** y con el
  costo de producción la suite de autenticación casi se duplica sin ganar nada. La mitigación
  es de la suite, no del entorno: la variable no está en `docker-compose.yml` ni en `.env`, así
  que el contenedor y la máquina del equipo siguen usando 12.
- **Pendiente:** `BCRYPT_ROUNDS` todavía no está documentado en `.env.example`, que es de la
  tarea 2.4 y está fuera del alcance de este work unit. Hay que agregarlo cuando alguien
  toque ese archivo.
- **Guardia:** `test_security.py::test_la_suite_no_paga_el_costo_de_produccion` falla si el
  ajuste de `app/tests/__init__.py` deja de aplicarse, en vez de dejar que la suite se ponga
  lenta en silencio.
- **Dónde:** `app/core/config.py`, `app/core/security.py`, `app/tests/__init__.py`.

### M9 — `POST /auth/login` acepta `email` y `password`, en inglés

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el cuerpo del login es `{"email": "...", "password": "..."}`. La spec de
  `auth-and-roles` escribe "acepte `email` y `contraseña`" en una oración en español; el
  nombre del campo del contrato se resolvió en inglés.
- **Por qué:** la convención del equipo es que los identificadores, el código y los paths van
  en inglés, y que solo las entidades de dominio van en español sin tildes (D19). `password`
  no es una entidad de dominio: es un campo del contrato de la API, del mismo lado que
  `access_token` o `must_change_password`, que la propia spec escribe en inglés.
- **Consecuencia:** el texto de la interfaz sigue siendo es-AR. Lo que el usuario lee en un
  422 de FastAPI es "Field required", que es el texto del framework, no del producto.
- **Dónde:** `app/schemas/auth.py`, `app/api/auth.py`.

## Frontend (work unit 5, grupo 7)

### M10 — La tabla de ruteo tiene una raíz por rol

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** las tres secciones cuelgan de `/admin`, `/docente` y `/alumno`. `/` redirige a
  la sección del rol que entra o al login, `/login` es la pantalla de acceso, `/403` es el
  rechazo por rol y `*` es el 404. El destino de entrada de cada rol vive en una tabla,
  `ROLE_HOME_PATHS` en `src/auth/roleRoutes.js`, y la usan la redirección de entrada, el
  logout y los enlaces de las pantallas de error.
- **Por qué:** D14 afirma que "la tabla de ruteo ya queda en su forma final", pero `design.md`
  **nunca la escribió**. Es un hueco de `design.md`, no una decisión que el documento tomara y
  omitiera. Sin una raíz acordada por rol, los grupos 9, 10 y 11 no tenían un prefijo donde
  colgar sus pantallas y cada uno iba a inventar el suyo. El prefijo identifica quién entra,
  no cómo se llama la sección: `ADMIN` se muestra como `Secretaría` (D3).
- **Alternativa descartada:** una raíz común (`/panel`) con la sección deducida del rol.
  Deja la URL igual para los tres roles y vuelve ambiguo cualquier enlace a una pantalla.
- **Consecuencia:** los grupos 9, 10 y 11 agregan rutas **debajo** de estas tres, sin mover la
  raíz. `/403` y `*` son públicas a propósito: una ruta inexistente tiene que poder responder
  404 sin sesión.
- **Dónde:** `frontend/src/App.jsx`, `frontend/src/auth/roleRoutes.js`.

### M11 — El token se guarda en `sessionStorage`

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el token que devuelve `POST /auth/login` se guarda en `sessionStorage`, con la
  clave `techacademy.token`. No se usa `localStorage`.
- **Por qué:** el token alcanza para actuar como la cuenta (D2) y la secretaría comparte la
  máquina —el pie del prototipo dice `Terminal Interna 04`. Con `sessionStorage`, recargar la
  página no cierra la sesión, pero cerrar el navegador sí, y el token no queda en disco para
  el próximo que use el equipo. Con `localStorage`, una cuenta abierta seguiría viva al día
  siguiente en una máquina compartida.
- **Lo que esto NO es:** una sesión confiable. El backend resuelve el token contra la base en
  cada request (M7), así que uno alterado, vencido o de una cuenta dada de baja no abre nada.
  Guardarlo es para no perder la sesión al recargar, no para decidir permisos.
- **Riesgo asumido:** con dos pestañas abiertas, cerrar sesión en una no cierra la otra. Es el
  comportamiento conocido de `sessionStorage` y es aceptable en un scaffold; si molesta, se
  pasa a una cookie de sesión y se revisa CORS.
- **Dónde:** `frontend/src/auth/tokenStorage.js`.

### M12 — El cliente de autenticación vive en `src/auth/`, no en `src/services/`

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el cliente HTTP del backend —las dos rutas de D14— vive en
  `src/auth/authClient.js`, junto con el contexto de sesión, la tabla de ruteo y la protección
  por rol. `src/services/` queda para los datos de las pantallas, que es lo que D13 describe.
- **Por qué:** D13 habla de la frontera de datos de **las pantallas**; D14 deja una sola
  llamada de red, el login, y dice que el cliente HTTP queda "deliberadamente mínimo". Meter
  el login en la fábrica de `src/services/` obligaría a que esa fábrica fuera real siempre, y
  `VITE_API_MODE` dejaría de describir lo que la aplicación hace.
- **Consecuencia:** el grupo 8 no toca `src/auth/`. La verificación de que ningún componente
  importa mocks sigue valiendo: los componentes leen del contexto, no de una capa de datos.
- **Dónde:** `frontend/src/auth/authClient.js`, `frontend/src/config/api.js`.

### M13 — El contexto de sesión es el dueño de la redirección

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `SessionProvider` navega: `signIn` lleva a la sección del rol y `signOut` al
  login. `RequireRole` manda al login a quien no tiene sesión y a `/403` al rol que no
  corresponde. El contexto queda **dentro** del router, así que los tests lo montan con
  `MemoryRouter`.
- **Por qué:** la redirección por rol es una regla del proyecto, no una decisión de cada
  pantalla. Si el contexto no la aplica, los tres shells de los grupos 9, 10 y 11 pueden
  cerrarse sin volver al login y ningún test lo nota hasta que alguien lo prueba a mano.
- **Alternativa descartada:** que `signIn` devuelva la ruta y la navegue cada pantalla. Es más
  puro y deja el mismo bug esperando en tres archivos.
- **Dónde:** `frontend/src/auth/SessionContext.jsx`, `frontend/src/auth/RequireRole.jsx`.

### M14 — Versiones del stack de frontend, y `npm ci` en la imagen

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** Node 22, React 19, React Router 8, Vite 8, Tailwind CSS 4 (por plugin de Vite,
  sin `tailwind.config.js`), ESLint 10 en configuración plana, Prettier 3, Vitest 5 y React
  Testing Library. Se versiona `package-lock.json` y `frontend/Dockerfile` instala con
  `npm ci` en lugar de `npm install`.
- **Por qué:** `design.md` fija Python y PostgreSQL pero **no** fija Node ni ninguna
  biblioteca del frontend, así que las versiones son una elección de este work unit y hay
  que confirmarlas. Tailwind 4 se conecta por plugin de Vite: menos configuración que la
  cadena de PostCSS de la versión 3. `npm ci` instala exactamente el árbol resuelto, así que
  la imagen de hoy y la de dentro de un mes instalan lo mismo; el `npm install` anterior
  movía el árbol en silencio. El propio `frontend/Dockerfile` anticipaba este cambio para
  cuando existiera el lockfile.
- **Pendiente:** Node 22 sigue sin confirmación del equipo, que es lo que el comentario del
  `frontend/Dockerfile` ya decía. Si el equipo fija otra versión, cambian la imagen base y la
  lista de dependencias.
- **Dónde:** `frontend/package.json`, `frontend/Dockerfile`, `frontend/vite.config.js`,
  `frontend/eslint.config.js`.

---

## Capa de datos y componentes (work unit 6, grupo 8)

### M15 — Cada registro de ejemplo viaja sellado con `_ejemplo`

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** todas las colecciones de `src/mocks/` se construyen con `markAsExample()`, que
  congela cada registro y le agrega `_ejemplo: true`. El sello viaja a través de la capa de
  servicios. Además, `src/domain/` replica los enums del backend y las funciones de
  normalización de D6, y `src/utils/formato.js` concentrates el formato de moneda y fecha.
- **Por qué:** D22 exige que los datos del maquetado se identifiquen como tales, y un comentario
  no sobrevive a que alguien copie una fila. El sello es lo que hace verificable el "están
  marcados como tal" de 8.1 sin depender de la confianza. Congelar evita que una pantalla ensucie
  el módulo de datos de ejemplo por accidente.
- **Alternativa descartada:** un banner de "datos de ejemplo" arriba de cada pantalla. Es visible,
  pero no distingue un registro de ejemplo de uno real si mañana conviven, que es exactamente lo
  que D22 quiere evitar.
- **Consecuencia:** el frontend tiene su propia copia de los enums del dominio. Es una fuente que
  puede desincronizarse, así que el riesgo es real: se acepta mientras la única fuente de datos
  sea el mock, y desaparece cuando las respuestas sean las de la API.
- **Dónde:** `frontend/src/mocks/`, `frontend/src/domain/enums.js`,
  `frontend/src/domain/normalize.js`, `frontend/src/utils/formato.js`.

### M16 — El importe del comprobante ilegible es `null` en el ejemplo, y el modelo exige número

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la cobranza del 19/05/2026 se registra con `importe: null` y causa
  `comprobante ilegible`. El modelo exige `importe > 0` con el CHECK `cobranza_importe_positivo`,
  así que esa fila **no podría crearse** contra la base real.
- **Cómo lo rechaza, exactamente:** el `null` lo rechaza el `NOT NULL` de la columna, no el CHECK.
  El CHECK solo caza el cero y los negativos. Las dos cosas están probadas:
  `test_importe_menor_o_igual_a_cero_es_rechazado` y `test_importe_nulo_es_rechazado` en
  `backend/app/tests/test_cobranza.py`.
- **Por qué:** es lo que el cliente tiene. La celda de la planilla está vacía porque el número
  nunca pudo leerse, y el caso vale justamente por eso: es la diferencia entre "no pagó" y "no se
  pudo leer". Ocultar el hueco con un cero convertiría el ejemplo en un cobro de $0. La interfaz
  tampoco inventa nada: `formatMoneda(null)` devuelve cadena vacía y la celda queda en blanco.
- **Pendiente:** qué hace la historia de alta de cobranza con un comprobante ilegible: si se
  rechaza hasta poder leer el importe, si se registra con el importe en `null` y se saca el
  `NOT NULL` de la columna (relajar el CHECK no alcanza: no es lo que rechaza el `null`), o si
  hay un estado más. Es una decisión de la historia #21 con la #45, no de este change.
- **Dónde:** `frontend/src/mocks/cobranzas.js`, `backend/app/models/cobranza.py`.

### M17 — Las rutas de la implementación real son provisionales y viven en un solo mapa

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `src/services/apiDataSource.js` llama a endpoints que **todavía no existen**
  (`/comisiones`, `/docentes`, `/alumnos`, `/empresas`, `/sedes`, `/cobranzas`,
  `/habilitaciones/consulta`, `/habilitaciones/override`). Los caminos están en una constante
  `PATHS` y se corrigen en un solo lugar cuando exista el endpoint real.
- **Por qué:** D13 pide que cambiar de implementación no obligue a tocar las pantallas, y eso solo
  se demuestra si existe una implementación alternativa. Los caminos son los que corresponde por
  recurso y verbo, pero **definir un contrato de API es una propuesta de OpenSpec**, no una
  decisión de este work unit: si se fijaran acá, el primer endpoint real los confirmaría o los
  contradiría.
- **Pendiente:** cuando se escriba el primer endpoint del padrón, los caminos y las formas de
  respuesta se confirman o se corrigen, y ahí corresponde una entrada con la forma real. El riesgo
  que `design.md` avisa —que un campo del ejemplo no exista en la API— aparece en ese momento y
  no después.
- **Dónde:** `frontend/src/services/apiDataSource.js`, `frontend/src/services/dataSourceFactory.js`.

### M18 — La frontera de datos se verifica sobre el código, y los componentes compartidos se marcan

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** dos verificaciones que no son de render. `src/mocks/mocksBoundary.test.js` lee el
  código de `src/**` y falla si algún archivo fuera de `src/services/` importa de `src/mocks/`
  (8.4). Y cada componente de `src/components/ui/` lleva `data-ui="<nombre>"` en su raíz, que es lo
  que permite afirmar en 9.8 que los tres shells dibujan con los mismos componentes.
- **Por qué:** ninguna prueba de render detecta una importación colada. El día que aparezca la
  API, una pantalla que importara mocks directamente seguiría funcionando en verde y habría que
  reescribirla, que es la pérdida de trabajo exacta que D13 vino a evitar. Y en el DOM, un `<table>`
  escrito a mano es indistinguible de uno que viene de `Table`, así que el atributo es lo único que
  hace verificable la mitad de 9.8.
- **Alternativa descartada:** forbidding por regla de ESLint. Da un mensaje en el editor y nada en
  la CI si alguien la desactiva; el test falla siempre.
- **Dónde:** `frontend/src/mocks/mocksBoundary.test.js`, `frontend/src/components/ui/paleta.js`.

---

## Shell de Administración (work unit 7, grupo 9)

### M19 — Los rótulos del spec mandan sobre el encargo y sobre el prototipo

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la barra superior muestra el chip `Sede Constituciones` y el pie la etiqueta
  `Terminal Interna 04`. El encargo del work unit pedía `Sede Central` en la barra superior.
- **Por qué:** el spec de `admin-shell` fija los rótulos literales y es la fuente de verdad del
  alcance. La línea temporal del período lectivo ya tiene su propia corrección anotada en el spec
  (`Período Lectivo 2026` en vez del `Periodo Lectivo 2025` del prototipo), y el mismo criterio
  aplica para la sede y la terminal: si el spec dice otra cosa que el prototipo, gana el spec.
- **Pendiente:** si `Sede Constituciones` no es el nombre real de la sede del instituto, se cambia
  en un solo lugar, `src/admin/navegacion.js`. Es un dato de ejemplo (D22).
- **Dónde:** `frontend/src/admin/navegacion.js`.

### M20 — El alta de docente se muestra sin formulario detrás

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la pantalla `Docentes` muestra la acción `+ Nuevo Docente` sin ningún formulario
  detrás. La tarea 9.4 pedía "alta"; el escenario del spec dice lo contrario y exige que la acción
  esté presente sin formulario, sin control de edición y con el control de clases dictadas
  deshabilitado con `Próximamente`.
- **Por qué:** el spec es la obligación literal. El maqueteo no implementa la historia #9 y mostrar
  un formulario que no guarda nada sería peor que mostrar el hueco: el cliente tiene que ver el
  alcance completo para decidir entre los dos caminos de MVP (D20).
- **Dónde:** `frontend/src/admin/TeachersPage.jsx`.

### M21 — `Modalidad` y `Sede` se completan con valor de ejemplo, y el docente va desnormalizado

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** las cinco comisiones de ejemplo llevan `modalidad` y `sede` con valores inventados
  —presenciales en la sede del chip de la barra superior—, aunque la planilla del cliente no tiene
  esas columnas. Y la comisión guarda `docente_nombre` desnormalizado, con `docente_id` nulo para
  `CUR-104` y `CUR-110`, cuyos docentes el cliente nombra en la hoja de cursos pero no están en el
  padrón de cinco filas que el spec obliga a mostrar.
- **Por qué:** el modelo exige `modalidad` y la sede cuando corresponde (historia #8), así que el
  ejemplo tiene que tenerlos o la fila no sería representativa. El nombre del docente va
  desnormalizado porque es lo que la planilla muestra en esa columna, y `docente_id` puede ser nulo
  porque el modelo lo admite: inventar una sexta fila en el padrón para que el nombre calce sería
  agregar un dato que el cliente no registró.
- **Consecuencia:** ninguna de las dos columnas se renderiza en la tabla, porque el spec fija las
  columnas literales de esa pantalla y no incluye ninguna de las dos.
- **Dónde:** `frontend/src/mocks/comisiones.js`, `frontend/src/admin/CoursesPage.jsx`.

### M22 — La causa del comprobante aparece solo cuando el estado inicial no es acreditado

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el formulario de cobranza muestra los ocho campos que fija el spec, en ese orden, y
  agrega un noveno campo, `Causa del comprobante no acreditado`, que aparece únicamente cuando el
  `Estado Inicial` no es `ACREDITADO` y que es obligatorio en ese caso.
- **Por qué:** D28 y la historia #45 hacen obligatoria la causa de una cobranza que no está
  acreditada, con el CHECK `causa_obligatoria_si_no_acreditado` en el modelo. Un formulario que
  deja registrar un cobro observado sin causa produciría una fila que la base real rechaza.
  Condicional, el formulario por defecto tiene exactamente los campos del spec.
- **Dónde:** `frontend/src/admin/PaymentsPage.jsx`.

### M23 — Los elementos de sesión son componentes compartidos por los tres shells

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `AvisoCambioContrasena` y `BotonCerrarSesion` salen de la pantalla de marcador de
  posición y viven en `src/components/session/`. El shell de Administración y el de las otras dos
  secciones los usan igual.
- **Por qué:** el aviso de contraseña pendiente responde a un requisito de `auth-and-roles` y la
  sesión es del contexto, no de una sección (M13). Con el aviso duplicado en tres pantallas, la
  primera que se actualice deja a las otras dos diciendo que el flujo de cambio existe.
- **Dónde:** `frontend/src/components/session/`, `frontend/src/pages/LandingPage.jsx`,
  `frontend/src/admin/AdminLayout.jsx`.

---

## Shell de Docente (work unit 8, grupo 10)

### M24 — El armazón de los tres shells es un componente compartido, no tres copias

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `src/components/shell/ShellFrame.jsx` dibuja panel lateral, barra superior,
  contenido y pie de las tres secciones. `AdminLayout`, `TeacherLayout` y `StudentLayout` solo
  pasan rótulos, ítems de menú y acento; el acento es un nombre por shell (`secretaria`, `docente`,
  `alumno`) que `ACENTOS` traduce a la vez al tono del chip y a las clases del panel. El ítem
  deshabilitado se dibuja en el armazón como texto con la insignia `Próximamente` y sin ruta.
  `Avatar` llega como componente compartido nuevo, porque el pie y la ficha de perfil muestran las
  iniciales en las tres secciones.
- **Por qué:** 8.3 y 9.8 dicen que las tres secciones dibujan con los mismos componentes, y eso no
  era verificable: cada shell iba a tener su propio archivo de layout y "comparten componentes" iba
  a quedar como una afirmación sobre `Table` y `Badge` solamente. Con un armazón solo, la prueba de
  9.8 puede afirmar sobre el armazón que los tres usan —lo verifica leyendo que los tres importan
  `ShellFrame`— y un ítem Won't deshabilitado tiene una sola implementación en todo el proyecto.
  El acento además no puede quedar a medias: un solo nombre decide los dos colores.
- **Alternativa descartada:** dejar `AdminLayout` como estaba y escribir `TeacherLayout` y
  `StudentLayout` copiándolo. Es el camino corto y produce tres archivos que divergen: el primero
  que agregue un ítem deshabilitado, un aviso de contraseña o un pie nuevo deja a los otros dos
  diciendo que la función no existe.
- **Consecuencia:** `SECCIONES_ADMIN` gana `exacta: true` en la entrada raíz, porque el `end` del
  enlace raíz era una regla escrita en el layout y ahora es un dato de la sección.
- **Dónde:** `frontend/src/components/shell/ShellFrame.jsx`,
  `frontend/src/components/ui/Avatar.jsx`, `frontend/src/components/ui/paleta.js`,
  `frontend/src/admin/AdminLayout.jsx`, `frontend/src/docente/TeacherLayout.jsx`,
  `frontend/src/alumno/StudentLayout.jsx`.

### M25 — En los shells de docente y de alumno conviven el nombre de la sesión y el del maqueteado

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el pie de los shells de docente y de alumno muestra las iniciales y el nombre que
  fija el spec —`PM` / `Profe Martín` y `CR` / `Camila Rodríguez`—, y la barra superior de las tres
  secciones muestra `session.nombre`, como ya hacía el shell de Administración. Los dos nombres
  conviven en pantalla y no se oculta ninguno.
- **Por qué:** los specs fijan el pie como literal, y el nombre de la sesión es lo único que le dice
  a la persona cuál de las tres cuentas está abierta. Que sean dos textos distintos no es una
  decisión de diseño: es que las cuentas de demostración del backend son `Rita Molina` para el rol
  docente y `Agustina Benítez` para el alumno, mientras que el prototype trabaja con `Profe Martín`
  y `Camila Rodríguez`. Se consideró sacar el nombre de la barra y se descartó: `SessionContext`
  comprueba la restauración de sesión verificando que el nombre de `GET /auth/me` aparezca en
  pantalla, y `src/auth/` no se toca en este change (M12). Adonde una prueba limita el diseño, el
  diseño cede; lo que no corresponde es romper una prueba de un directorio ajeno.
- **Supuesto asumido:** hasta que exista el endpoint que resuelve la cuenta al padrón (M17), el shell
  muestra la persona de referencia en el pie y la cuenta en la barra. Es una concesión de entorno de
  demostración, como la de D18 con la contraseña.
- **Pendiente:** cuando exista el endpoint, el pie sale de la sesión y no de una constante de
  navegación, y los dos nombres pasan a ser uno. Si el cliente quiere que las cuentas de
  demostración sean las mismas personas del maqueteado, es un cambio del seed del backend y no del
  frontend.
- **Dónde:** `frontend/src/docente/navegacion.js`, `frontend/src/alumno/navegacion.js`,
  `frontend/src/components/shell/ShellFrame.jsx`.

### M26 — Los horarios del docente y del alumno son un campo más del ejemplo, no una derivación

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `CUR-101` suma `horario_legible` (`Mar y Jue · 19 a 21 hs`) y `proxima_clase`
  (`Hoy · 19:00`) al lado del `dias_horarios` corto del catálogo, y la inscripción del alumno suma
  `horario_legible` y `horario_prolongado`. Los datos de ejemplo de asistencia, cronograma y
  próximos encuentros van en `src/mocks/asistencias.js` y `src/mocks/inscripciones.js`.
- **Por qué:** los shells de docente y de alumno muestran el horario con punto medio
  (`Mar y Jue · 19 a 21 hs`) y en algunos lugares desarrollado (`Lunes y miércoles · 18:30 a
  21:30`), y la columna del catálogo muestra la forma corta. Un horario no se parte por espacios:
  derivarlo con operaciones de texto sobre `Mar y Jue 19 a 21 hs` se rompe el día que una comisión
  diga `Sábados 10 a 13 hs` y que nadie sepa cuál era cuál. Es el mismo criterio con el que M21
  completó `modalidad` y `sede`.
- **Dato de referencia, no dato de negocio:** `proxima_clase`, el cronograma y los temas de clase
  no están en la planilla del cliente. Van como referencia y P5 sigue siendo el pendiente que los
  carga de verdad.
- **Dónde:** `frontend/src/mocks/comisiones.js`, `frontend/src/mocks/asistencias.js`,
  `frontend/src/mocks/inscripciones.js`.

### M27 — El ejemplo no tiene link de clase cargado, y la validación de URL vive en el servicio

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `src/mocks/clases.js` arranca con la colección `LINKS_DE_CLASE` vacía.
  `guardarLinkClase` valida la URL en la implementación de datos y devuelve `{ ok, error }` en lugar
  de lanzar; la pantalla muestra el error pegado al campo y no confirma nada. La carga del link no
  cambia el acceso de ningún alumno.
- **Por qué:** con el ejemplo sin link, el shell del alumno abre en el estado en que está de verdad
  un alumno recién inscripto —habilitado, con el profesor todavía sin publicar el link—, que es uno
  de los tres estados que el spec exige cubrir; los otros dos se alcanzan con las propias acciones
  del maqueteado: el docente carga el link y el alumno ve el botón, y la secretaría fuerza un
  bloqueo con `forzarBloqueoManual`. Agregar un link de ejemplo para que el botón se viera desde el
  primer clic sería inventar el estado que el cliente todavía no tiene.
- **Por qué un resultado y no una excepción:** la pantalla tiene que poder mostrar el error sin
  confirmar la carga, y eso se lee mejor con un resultado explícito que con un `try/catch` (D17 usa
  la misma forma para el envío de correo). La validación está en el servicio y no en la pantalla
  porque es la misma regla que va a validar el backend.
- **Dónde:** `frontend/src/mocks/clases.js`, `frontend/src/services/mockDataSource.js`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/docente/CommissionDetailPage.jsx`.

### M28 — `ESTADO_ASISTENCIA` va en `src/domain/enums.js` aunque el backend no lo tenga

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** los dos valores `PRESENTE` y `AUSENTE` viven en `src/domain/enums.js`, junto a los
  enums que sí son copia del backend, y no en `src/mocks/asistencias.js`.
- **Por qué:** los usan las dos puntas —el dato de ejemplo y la pantalla—, y si el enum estuviera en
  los mocks la pantalla tendría que importarlos para nombrarlos, que es justo lo que D13 prohíbe.
  La alternativa era repetir el literal en los dos archivos, que es peor: dos lugares donde el
  valor puede quedar desincronizado.
- **Consecuencia:** ese enum es el único del archivo que todavía no existe en Python. El comentario
  del módulo lo dice, porque un archivo que dice "copia del backend" y tiene una entrada que no
  copia nada se vuelve una fuente de verdad falsa. Cuando exista el modelo, la entrada pasa a ser
  copia del enum de Python como las demás.
- **Dónde:** `frontend/src/domain/enums.js`, `frontend/src/mocks/asistencias.js`,
  `frontend/src/docente/AttendancePage.jsx`.

---

## Shell de Alumno (work unit 9, grupo 11)

### M29 — La inscripción del alumno vive en su propia colección y no en el catálogo de comisiones

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `src/mocks/inscripciones.js` guarda la inscripción del alumno del ejemplo —`CUR-102`
  con su docente, sus dos formas de horario, el arancel, el cronograma y los próximos encuentros— y
  se cruza con la fila de `ALUMNOS` para el documento, el email, el teléfono y el acceso. La
  comisión **no** se agrega a `comisiones.js`.
- **Por qué:** `comisiones.js` es un subconjunto de cinco de las diez comisiones del cliente y
  `mocks.test.js` verifica que sus totales den 160 lugares, 43 ocupados y 117 vacantes, que es lo que
  sostiene el `27%` del tablero. Meter `CUR-102` ahí cambiaría tres números verificados por una fila
  que el catálogo de Administración no muestra. La inscripción lleva lo que la pantalla del alumno
  necesita y el catálogo no usa.
- **Consecuencia:** `guardarLinkClase` no puede comprobar la existencia de una comisión mirando solo
  el catálogo, porque `CUR-102` no está ahí. Comprueba las dos colecciones; la comprobación de verdad
  la va a hacer el backend con su 404 o su 403.
- **Dónde:** `frontend/src/mocks/inscripciones.js`, `frontend/src/mocks/comisiones.js`,
  `frontend/src/services/mockDataSource.js`.

### M30 — El teléfono de la alumna del ejemplo es el único dato de contacto que se agrega

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `ALUMNOS` suma `telefono: '011 4788-1122'` a Camila Rodríguez, y a nadie más.
- **Por qué:** el spec del shell de alumno exige que el perfil muestre `Teléfono` con ese valor, y la
  planilla del cliente lo tiene para ella. Los otros cinco alumnos del padrón no tienen teléfono
  registrado, así que el campo queda en `null` para ellos y no se inventa uno.
- **Dónde:** `frontend/src/mocks/alumnos.js`.

### M31 — `Input` acepta campos deshabilitados con leyenda

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el `Input` compartido acepta `disabled` y `leyenda`. El perfil del alumno los usa para
  `DNI` y `Nombre`, que el spec pide deshabilitados con la leyenda `solo lectura`.
- **Por qué:** la regla "estos dos no se editan" tiene que verse, no solo cumplirse. Un campo apagado
  sin explicación parece un error de la pantalla, y un campo que se ve igual que los editables obliga
  a probarlo para enterarse de que no funciona. La leyenda va en la etiqueta, así que forma parte del
  nombre accesible del campo y un lector de pantalla la anuncia con el rótulo.
- **Dónde:** `frontend/src/components/ui/Input.jsx`, `frontend/src/alumno/StudentProfilePage.jsx`.

### M32 — `alembic check` no verifica las columnas generadas, y hay que decirlo

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `curso.codigo` es la primera columna generada del esquema y, por lo tanto, la
  primera que el control automático no cubre.
  `test_la_migracion_escrita_a_mano_cuadra_con_los_modelos` corre `alembic check`, y esa
  comparación **ignora las columnas generadas**: si el `Computed(...)` del modelo y el
  `GENERATED ALWAYS AS ... STORED` de la migración se desincronizan —mismo nombre de columna,
  distinta expresión—, `alembic check` sigue_reportando cero diferencias.
- **Por qué:** D16 sigue siendo el control de que la migración escrita a mano cuadra con los
  modelos, y es donde cualquiera iría a verificar un cambio de esquema. Para esta columna ese
  control no alcanza, así que queda escrito para que nadie confíe en él.
- **Mitigación:** la red real es `app/tests/test_codigo_curso.py`, que siembra la secuencia con
  `setval` e inserta los identificadores 999, 1000 y 1001 —justo del lado de la frontera donde
  `lpad` trunca—, más un control negativo que levanta la expresión **sin** `greatest` para
  demostrar que el test no pasa por el motivo equivocado. Ese test restaura la secuencia con
  `last_value` **e** `is_called` en un `finally`, porque en PostgreSQL las secuencias no son
  transaccionales y un `setval` sobrevive al `rollback()` del fixture.
- **Advertencia que lo confirma:** el propio `alembic check` avisa
  `UserWarning: Computed default on curso.codigo cannot be modified`.
- **Dónde:** `app/models/catalogo.py`, `alembic/versions/0002_altas_catalogo.py`,
  `app/tests/test_codigo_curso.py`, `app/tests/conftest.py`.

---

## Catálogo de cursos por curso (change `pulsar-catalogo-cursos`)

### D37 — Una sola pantalla con dos vistas, y la ruta lleva el código del curso

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `CoursesPage` lee `cursos` de la ruta y dibuja el grid del catálogo
  (`/admin/cursos`) o la tabla de comisiones de ese curso (`/admin/cursos/:codigo`). El
  código se compara con `normalizeCode` de `src/domain/normalize`, el criterio de D6. No
  se crea una segunda pantalla ni un componente presentacional en `frontend/src/admin/`.
- **Por qué:** las dos vistas comparten los mismos cinco listados y el mismo modal de alta,
  así que partir el archivo repartiría el estado y duplicaría el modal. Y
  `shellConsistency.test.jsx` exige que todo `.jsx` de `admin/` lea sus datos por
  `dataService` y dibuje con `components/ui`: un modal presentacional en ese directorio
  rompería la prueba sin motivo. El código y no el identificador es lo que la secretaría
  lee en pantalla, y ya es el parámetro de las rutas de docente y de alumno.
- **Dónde:** `frontend/src/admin/CoursesPage.jsx`, `frontend/src/App.jsx`.

### D38 — El conteo de comisiones por curso se deriva en el cliente

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la tarjeta del curso cuenta las comisiones agrupando por
  `normalizeCode(comision.curso.codigo)` sobre el estado que la pantalla ya descarga.
  `GET /cursos` no gana ningún campo y el conteo no sale del backend.
- **Por qué:** es el mismo criterio de `obtenerResumenCatalogo`, que también deriva en el
  cliente (D15). Agregar `comisiones_asignadas` a la respuesta obligaría a tocar backend,
  contrato y prueba para calcular una resta que el frontend ya puede hacer con las dos
  listas que descarga. La tarjeta y la tabla salen del mismo grupo, así que no pueden
  contradecirse.
- **Techo, y es el punto flojo:** el conteo es O(n) sobre las comisiones y el filtro de la
  tabla es O(n) por cada curso abierto. Con el tamaño del catálogo de la secretaría es
  irrelevante; con cientos de cursos, la respuesta de `GET /cursos` es el lugar correcto y
  el cambio queda dentro de la fuente de datos.
- **Dónde:** `frontend/src/admin/CoursesPage.jsx`.

### D39 — El buscador de las dos vistas se ve deshabilitado y no filtra

- **Fecha:** 2026-10-06
- **Autor:** Equipo TechAcademy BA
- **Decisión:** las dos vistas muestran su campo de búsqueda con `disabled`, `readOnly` y
  la leyenda `la búsqueda todavía no está disponible`. No hay estado, no hay servicio y no
  hay contrato de búsqueda.
- **Por qué:** D20 pide mostrar el hueco en vez de esconderlo. Un campo que se ve igual que
  los demás y no acepta el foco obliga a probarlo para enterarse, y un campo habilitado que
  no filtra hace creer a la secretaría que filtró. La búsqueda es una historia que todavía
  no se escribió.
- **Dónde:** `frontend/src/admin/CoursesPage.jsx`.

---

## Configuración del repositorio

### R1 — `opencode.json` declara Context7 sin API key

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el servidor MCP de Context7 se declara como remoto público
  (`https://mcp.context7.com/mcp`) **sin** encabezado de API key.
- **Por qué:** el equipo no definió una clave de Context7 para el proyecto, y
  el servidor responde sin ella. Guardar la clave en el repositorio sería peor
  que no guardarla: si algún día hace falta, la variable es `CONTEXT7_API_KEY`
  y el encabezado `Context7-API-Key`, y se documenta en `.env.example` junto a
  las demás, no en un archivo de configuración que se versiona.

### R2 — `AGENTS.md` sin bloque gestionado por OpenSpec

- **Fecha:** 2026-10-02
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `AGENTS.md` se crea sin marcadores `<!-- OPENSPEC:START -->` /
  `<!-- OPENSPEC:END -->`, y todo su contenido es del equipo.
- **Por qué:** este proyecto inicializó OpenSpec con `--tools opencode`, que
  escribe en `.opencode/` y `openspec/`. La raíz `AGENTS.md` es del usuario:
  OpenSpec nunca la escribe y, si alguna vez aparece un bloque con esos
  marcadores, solo reescribe lo que está entre ellos. Fabricar un bloque
  gestionado vacío en un archivo que OpenSpec no administra sería mentir sobre
  quién manda sobre cada línea.
- **Cómo se mantiene:** si un tool futuro agrega el bloque, el contenido del
  equipo queda fuera y no se toca el bloque.

---

## Integración continua y verificación (work unit 10, grupo 12)

### R3 — La CI corre sobre los runners de GitHub, no con `docker compose`

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `.github/workflows/ci.yml` define dos jobs. El de backend usa
  `actions/setup-python` con 3.12 y declara PostgreSQL 16 en `services:`; el de
  frontend usa `actions/setup-node` con 22. Los comandos son exactamente los que
  el equipo corre en local y en el mismo directorio: `ruff check .`, `pytest`,
  `npm ci`, `npm run lint`, `npm run test` y `npm run build`. El job de backend
  define `DATABASE_URL`, `TEST_DATABASE_URL` y `JWT_SECRET_KEY`.
- **Por qué:** la alternativa era `docker compose run --rm backend pytest` dentro
  del workflow, que reutiliza el `compose` y garantiza que la CI es bit a bit el
  entorno local. Se descartó porque obliga a construir las dos imágenes y a
  levantar los tres servicios en cada corrida para ejecutar dos comandos, y
  porque un fallo de dependencias aparece como un fallo de build de imagen en
  lugar de como un `pip install` que falta. Con `setup-python` y `setup-node` los
  comandos son los del día a día y la diferencia con la máquina queda escrita y
  acotada: **solo cambia dónde vive PostgreSQL**, que localmente es el servicio
  `db` del compose y en el runner es un `services:` del job.
- **Consecuencia:** `app/tests/conftest.py` crea la base de pruebas solo cuando
  `TEST_DATABASE_URL` **no** está definida. La CI la define, así que el workflow
  tiene que crearla antes de `pytest`: lo hace con `psycopg`, que ya es
  dependencia del proyecto, para no depender de que el runner traiga `psql`.
- **Pendiente:** la caché de `pip` quedó desactivada. `backend/` no tiene
  `requirements.txt` y cachear por `pyproject.toml` no se pudo verificar sin una
  corrida real del workflow, así que no se agregó algo que no se probó.
- **Dónde:** `.github/workflows/ci.yml`, `backend/app/tests/conftest.py`.

### R4 — Los tiempos que se documentan van con su condición de medición

- **Fecha:** 2026-10-03
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el README anota cuánto tarda el setup con la fecha, la máquina y
  la condición en que se midió —en este caso, con la caché de capas de Docker
  ya tibia— y separa lo medido de lo no medido.
- **Por qué:** un tiempo sin la condición con que se midió no es una
  medición, es una promesa. La primera corrida en una máquina limpia depende de
  la velocidad de la conexión y no se puede medir en la máquina del equipo, así
  que anotarla como si estuviera medida sería mentir por omisión.
- **Dónde:** `README.md`, sección "Levantar el proyecto".

### R5 — En el `opencode.json` del proyecto solo entran los MCP portables

- **Fecha:** 2026-10-05
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `opencode.json` declara Context7 (remoto, sin API key, R1) y CodeGraph (local,
  `codegraph serve --mcp`). Engram **no** se declara: cada miembro lo registra con
  `engram setup opencode`, que lo escribe en la configuración global de su máquina. Ponytail
  tampoco: es un plugin, no un MCP, y queda en el global de cada uno.
- **Por qué:** el criterio no es qué herramienta usamos, sino si su registro sobrevive a un
  `clone` en otra máquina. `engram setup` escribe la **ruta absoluta** del binario
  (`C:\Users\<usuario>\...\engram.exe`), y una ruta absoluta en un archivo versionado no
  funciona en la máquina de nadie más. CodeGraph en cambio se resuelve por `PATH`, que sí es
  portable, así que va en el repo. Ponytail se deja fuera por otra razón: reescribe
  `AGENTS.md` e inyecta en el prompt de cada agente, así que ponerlo en el repo le quitaría
  el veto a los tres. Lo que sí se comparte es la convención, y ya está en "Cambio directo o
  propuesta".
- **Consecuencia:** `.gitignore` ignora `.codegraph/`. El índice es local y por máquina, así que
  **cada clone necesita su propio `codegraph init`**: sin él el servidor levanta y devuelve
  vacío, que es la forma más confusa de fallar. No se ignoró `.engram/` porque todavía no
  existe: si el equipo llegara a querer memoria compartida por repo, ignorarla lo impediría
  en silencio.
- **Dónde:** `opencode.json`, `.gitignore`, `README.md` (sección "Herramientas para desarrollar
  con IA"), `AGENTS.md` (sección "Herramientas").

---

## Aparencia Figma de los shells y los tableros (change `ui-figma-dashboards`)

### D40 — La apariencia nueva sale de los JSON de Figma, con paleta por rol y sin datos del prototipo

- **Fecha:** 2026-10-09
- **Autor:** Equipo TechAcademy BA
- **Decisión:** los tres shells se redibujan con el lenguaje de los JSON exportados de Figma
  —fondo degradado por rol con retícula, lateral blanco translúcido sin rótulo de título y con
  íconos, barra superior con breadcrumb, búsqueda inerte, campana inerte y perfil con
  `Cerrar sesión`, pie de tres textos— y con tres acentos en paleta stock: dorado (Alumno),
  verde (Docente) y azul (Secretaría). Los tableros son las pantallas índice existentes,
  recompuestas con datos del maquetado; lo que el prototipo muestra sin datos detrás
  —gráficos, tareas, calificaciones, correcciones, novedades— no se construye. La sede sale
  del armazón y se conserva en las pantallas de dominio. Las fechas y la `Última actualización`
  quedan literales placeholders.
- **Por qué:** Figma es la autoridad de estructura y estilo (`AGENTS.md`) y aporta cero datos;
  los números del PDF (`1.248 alumnos`, `68% de progreso`) contradicen el maquetado. Los chips,
  títulos de panel y textos de pie que se eliminan estaban fijados en los specs de shell, por
  eso entran como deltas del change y no como cambios de código silenciosos.
- **Dónde:** `openspec/changes/ui-figma-dashboards/`,
  `docs/design/figma-dashboards-overhaul/`,
  `frontend/src/components/shell/ShellFrame.jsx`, `frontend/src/index.css`,
  `frontend/src/*/navegacion.js`.
- **Modificación (2026-10-15): la frase de cierre deja de ser cierta.** "Las fechas y la
  `Última actualización` quedan literales placeholders" ya no es contrato vigente: las fechas de los
  encabezados son la fecha real del día y el pie pierde `Última actualización`, porque un
  placeholder que parece un dato es justo lo que se confundió con un dato real (D43).

---

### D41 — El experimento `ui-appearance-improvement` se descarta y no se fusiona

- **Fecha:** 2026-10-09
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la rama `feat/ui-appearance-improvement` (commit `e6cb747`) queda sin fusionar y
  sin borrar; el trabajo nuevo arranca de `feat/altas-catalogo-docentes` con la rama
  `feat/ui-figma-dashboards` y el change `ui-figma-dashboards`.
- **Por qué:** el equipo probó ese acabado y no le gustó cómo quedó, así que se trata como
  rollback. Borrar la rama destruiría el registro de lo que se probó, y fusionarla impondría
  una paleta —terracota, teal, índigo— que la decisión D40 reemplaza.
- **Dónde:** rama `feat/ui-appearance-improvement`.

---

## Retiro de los mocks del frontend (change `quitar-mocks-del-frontend`)

### D42 — Los mocks pasan a ser infraestructura de test, no una fuente elegible

- **Fecha:** 2026-10-15
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `src/mocks/**` y `src/services/mockDataSource.js` se conservan solo para la
  suite. `API_MODE.MOCK` sigue existiendo para que los tests pidan el modo explícitamente, pero la
  aplicación de ejecución no puede seleccionarlo.
- **Por qué:** los datos de ejemplo siguen siendo el default de los tests de pantalla; lo que se
  elimina es la posibilidad de que la app corra sobre ellos.
- **Dónde:** `frontend/src/services/dataSourceFactory.js`, `frontend/src/mocks/index.js`,
  `frontend/src/test/setup.js`, `frontend/src/test/support.jsx`.

---

## Quitar los datos inventados del frontend (change `quitar-datos-inventados-frontend`)

### D43 — El frontend conserva la forma de las pantallas y marca con `—` lo que ninguna fuente respalda

- **Fecha:** 2026-10-15
- **Autor:** Equipo TechAcademy BA
- **Decisión:** se eliminan los literales de negocio escritos a mano de los tres tableros, los dos
  perfiles, el pie del armazón y la acción de copia de `AccessPage`. Ninguna pantalla elimina un
  elemento porque su dato no exista todavía: la pantalla conserva su forma y, donde la fuente no
  puede responder, el valor es `—`. Donde la fuente responde se muestra el valor real, incluido un
  `0` real. El valor `—` significa "todavía no lo sé" y SHALL NOT significar "cero"; un valor que
  ninguna fuente respalde no se muestra nunca. Mientras una lectura no haya resuelto, el valor
  afectado es `—`, nunca un `0` ni un literal. La fecha de los encabezados pasa a ser la fecha real
  del día y el pie pierde `Última actualización`.
- **Por qué:** el bootstrap fue una maqueta para una presentación; un alumno vio un tablero con
  números falsos antes de que la consulta fallara. El equipo priorizó que ninguna pantalla muestre
  un dato que no venga de la fuente, conservando la forma de la interfaz: la pantalla se desarma
  menos y se ve exactamente qué falta, sin que un `0` o un literal afirmen algo que no se sabe.
- **Corrige a D40:** su frase de cierre, "Las fechas y la `Última actualización` quedan literales
  placeholders", deja de ser cierta. Las fechas son la fecha real del día y la `Última
  actualización` se quita, porque un placeholder que parece un dato es justo lo que se confundió
  con un dato real.
- **Dónde:** `frontend/src/admin/DashboardPage.jsx`,
  `frontend/src/admin/AccessPage.jsx`, `frontend/src/alumno/StudentCoursesPage.jsx`,
  `frontend/src/alumno/StudentPaymentsPage.jsx`, `frontend/src/alumno/StudentProfilePage.jsx`,
  `frontend/src/docente/TeacherCommissionsPage.jsx`,
  `frontend/src/docente/TeacherProfilePage.jsx`, `frontend/src/components/shell/ShellFrame.jsx`,
  `frontend/src/utils/formato.js`.

---

## Alta de alumno (change `hu-13-alta-alumno`)

### D44 — El alta de alumno es DNI-only, sin correo y con un 409 que solo nombra el campo

- **Fecha:** 2026-10-20
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el `POST /alumnos` de la historia #13 acepta `documento`, `nombre`, `email` y
  `telefono`, guarda `tipo_documento = DNI` y no admite un campo `tipo_documento` en el cuerpo
  (`extra="forbid"`, 422). El DNI se acepta con puntos, espacios o guiones, se guarda tal como lo
  escribió la secretaría y se normaliza a solo dígitos en `documento_norm`, que es la columna del
  índice único. El pasaporte y el documento nulo siguen admitidos por el esquema, pero el alta con
  pasaporte queda diferida a la HU 47, que está en `Won't`, y a la definición del cliente (P6).
- **Credenciales:** la cuenta `ALUMNO` se crea en la misma transacción que el alumno, con una
  contraseña inicial generada y `must_change_password = true` (D45). Esta decisión no define la
  contraseña: solo fija que el alta no envía nada y que la cuenta nace pendiente de cambio.
- **Sin envío de correo:** el alta no llama a `EmailService` ni envía nada. La contraseña inicial
  se muestra una sola vez al administrador en la respuesta del alta y él se la entrega al alumno.
  No hay envío que simular ni fallo de envío que informar.
- **409 sin los datos del alumno existente:** el rechazo por documento o email repetido responde
  `409` con un mensaje que nombra el campo repetido y no incluye el nombre ni el documento del
  alumno existente. Cuando el correo ya pertenece a otro padrón, el mensaje repite el email
  informado y nombra ese padrón —docentes o cuentas—, que es lo que pide el escenario «email
  tomado en otro padrón»; el email es un dato que el operador ya escribió. Es una **desviación
  consciente** del criterio de la historia #13, que pide mostrar el alumno existente, y queda
  pendiente de aprobación del equipo (P11).
- **Por qué:** el padrón no tenía alta real y sin padrón no se pueden construir las inscripciones,
  las cobranzas ni la habilitación. Las decisiones comparten el mismo criterio: esta fase
  maqueta y no puede inventar reglas de negocio ni datos de contacto. Se prefiere un alta
  reversible —una cuenta con contraseña inicial conocida y cambio obligatorio— antes que un
  alumno sin cuenta que no se nota hasta que alguien intenta entrar.
- **Dónde:** `backend/app/schemas/validators.py`, `backend/app/schemas/alumnos.py`,
  `backend/app/services/alumnos.py`, `backend/app/api/alumnos.py`,
  `backend/app/api/router.py`, `backend/app/core/security.py`,
  `frontend/src/admin/StudentsPage.jsx`, `frontend/src/services/dataService.js`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/services/mockDataSource.js`,
  `frontend/src/admin/StudentsPage.test.jsx`, `frontend/src/services/apiDataSource.test.js` y
  `frontend/src/services/dataService.test.jsx`.
- **Pendiente:** aprobación del equipo de las dos desviaciones (DNI-only y `409` sin el alumno
  existente). La historia se referencia con `Refs #13`, no se cierra.

---

### D45 — Contraseña inicial `<primer nombre><DNI>` mostrada al administrador, con cambio obligatorio

- **Fecha:** 2026-10-21
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el alta de alumno genera una contraseña inicial con la convención
  `<primer nombre><DNI>`: primer nombre en minúsculas, sin tildes ni signos, y el DNI normalizado a
  dígitos. `Juan Ignacio Pérez` con `38.456.789` recibe `juan38456789`; `Rocío Álvarez` con
  `30.111.222`, `rocio30111222`. El nombre se corta a 32 caracteres para no acercarse al límite de
  72 bytes de bcrypt. La contraseña en claro se devuelve **solo** en `POST /alumnos` como
  `password_inicial`, se muestra una vez en un modal de la pantalla y no se envía por correo. La
  base guarda exclusivamente el hash bcrypt.
- **Cambio obligatorio:** la cuenta nace con `must_change_password = true`. `POST
  /auth/change-password` recibe `current_password` y `new_password`, verifica la actual, exige al
  menos ocho caracteres y que la nueva sea distinta, guarda el hash y deja el indicador en `false`
  en la misma transacción. Responde `SesionActual` para que el frontend no relea `/auth/me`.
- **Bloqueo del backend:** `require_roles` devuelve `403` a una cuenta pendiente con el mensaje
  `Tenés que cambiar tu contraseña antes de usar el sistema.` y el encabezado
  `X-Cambio-Password-Pendiente: true`. El login, `GET /auth/me` y el cambio de contraseña siguen
  accesibles: son las rutas que permiten salir del estado pendiente. La regla vive en el servidor
  y no solo en la interfaz porque el backend es la frontera de seguridad (D2).
- **Por qué:** la contraseña sigue una convención adivinable y la conoce el administrador; dejarla
  como definitiva convertiría el alta en una cuenta insegura. Mostrarla una sola vez resuelve la
  entrega sin correo y sin guardar credenciales en el padrón. El ejemplo de la convención está en
  el design del change.
- **Dónde:** `backend/app/services/alumnos.py`, `backend/app/schemas/alumnos.py`,
  `backend/app/api/alumnos.py`, `backend/app/schemas/auth.py`,
  `backend/app/services/auth.py`, `backend/app/api/auth.py`, `backend/app/api/deps.py`,
  `backend/app/tests/test_alumnos.py`, `backend/app/tests/test_auth_change_password.py`,
  `frontend/src/pages/ChangePasswordPage.jsx`, `frontend/src/auth/authClient.js`,
  `frontend/src/auth/SessionContext.jsx`, `frontend/src/auth/RequireRole.jsx`,
  `frontend/src/admin/StudentsPage.jsx` y `frontend/src/test/support.jsx`.

---

## Edición y baja de alumnos (change `hu-17-edicion-baja-alumno`)

### D46 — La HU 17 incluye edición, restablecimiento de contraseña y baja lógica

- **Fecha:** 2026-10-21
- **Autor:** Equipo TechAcademy BA
- **Decisión:** la historia #17 se amplía para incluir la **baja lógica** además de la edición de
  DNI, nombre, email y teléfono. El requisito oficial del CSV se actualizó con los escenarios de
  baja antes de implementar. La baja marca `alumno.activo = false` y `usuario.is_active = false`;
  no borra filas ni relaciones. `GET /alumnos` filtra los inactivos y el login ya rechaza cuentas
  inactivas, así que el alumno no aparece ni puede entrar, pero conserva inscripciones, pagos e
  historial.
- **Edición:** `PUT /alumnos/{id}` conserva el `id` y el legajo, reutiliza las validaciones del
  alta y sincroniza `nombre` y `email` del `Usuario` vinculado en la misma transacción. Los
  duplicados de DNI o email responden `409` con el campo repetido.
- **Contraseña:** `POST /alumnos/{id}/password` recibe la nueva contraseña, guarda solo su hash,
  invalida la anterior y deja `must_change_password = true` para el siguiente ingreso. No se
  envía correo ni se devuelve la contraseña en claro.
- **Por qué:** sin edición, un DNI mal cargado obliga a crear un duplicado; sin baja lógica, un
  alumno que deja de asistir queda en el padrón para siempre. Las columnas de estado ya existían,
  así que no hace falta migración y el historial no se toca.
- **Dónde:** `backend/app/schemas/alumnos.py`, `backend/app/services/alumnos.py`,
  `backend/app/api/alumnos.py`, `backend/app/tests/test_alumnos_gestion.py`,
  `frontend/src/admin/StudentsPage.jsx`, `frontend/src/services/dataService.js`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/services/mockDataSource.js` y
  `frontend/src/admin/StudentsPage.test.jsx`.

---

### D47 — Reactivación del alumno dado de baja, sin duplicar el registro

- **Fecha:** 2026-10-21
- **Autor:** Equipo TechAcademy BA
- **Decisión:** cuando un alta choca con un alumno **inactivo**, la pantalla consulta
  `GET /alumnos/reactivable?documento=&email=` y, si el registro es reactivable, muestra un modal
  con la opción **Reactivar alumno**. Confirmar llama a `POST /alumnos/{id}/reactivar` con los
  datos del formulario; cancelar no escribe nada. El registro conserva su `id`, sus inscripciones,
  pagos e historial, vuelve a `activo = true` y su cuenta a `is_active = true`.
- **Acceso:** la reactivación genera una nueva contraseña inicial con la convención de la HU 13
  (`<primer nombre><DNI>`), guarda solo su hash y deja `must_change_password = true`. La respuesta
  la devuelve una sola vez para que el administrador la entregue, igual que el alta.
- **Conflictos:** si el DNI o el email pertenece a otro registro activo, o el correo está tomado
  por otro padrón o cuenta, no se ofrece la reactivación y el alta sigue respondiendo `409`. Nunca
  se crea un duplicado ni se liberan los índices únicos del alumno inactivo.
- **Por qué:** el historial de un alumno que vuelve tiene que seguir siendo el mismo. Borrar y
  volver a crear perdería inscripciones y pagos, y reutilizar el email de la cuenta sin
  reactivarla dejaría un acceso inactivo e inconsistente.
- **Dónde:** `backend/app/services/alumnos.py`, `backend/app/api/alumnos.py`,
  `backend/app/tests/test_alumnos_gestion.py`, `frontend/src/admin/StudentsPage.jsx`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/mockDataSource.js` y `frontend/src/admin/StudentsPage.test.jsx`.

---

## Búsqueda de docentes (change `hu-10-buscar-docente`)

### D48 — La búsqueda de docentes se resuelve en el servidor, por prefijo de palabra y sin `unaccent`

- **Fecha:** 2026-10-23
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `GET /docentes` acepta `q` opcional (máximo 100 caracteres). El servicio filtra
  solo docentes con `activo = true` y busca por el **comienzo** de cada palabra del nombre y del
  apellido, respetando el orden de las palabras de la consulta; el DNI se compara por prefijo de
  sus dígitos, con o sin puntos, espacios o guiones, y el email por prefijo de su valor
  normalizado. Una consulta vacía o de solo espacios devuelve el listado habitual y una sin
  coincidencias devuelve `[]`. No hay mínimo de caracteres. Una sola letra se limita al nombre y
  al apellido: no arrastra filas por el comienzo de un email.
- **Normalización:** se hace en Python con `normalize_name` y `normalize_document`, no con la
  extensión `unaccent` de PostgreSQL ni con columnas normalizadas nuevas. El padrón es acotado y
  así se evita una migración y una dependencia de permisos; si el volumen crece, el criterio se
  puede mover a la base sin cambiar el contrato.
- **Orden:** primero las coincidencias de nombre (por la posición de la primera palabra que
  coincide), después DNI y al final email; `id` desempata de forma estable. Así `Alfonso Pérez`
  aparece antes que `Rita Alonso` al buscar `al`.
- **Comisiones:** la respuesta agrega `comisiones` con `{id, codigo, nombre}` desde las filas
  reales de `comision` y el nombre del curso, cargadas en una sola consulta con
  `selectinload(Comision.curso)`. Se conserva `cantidad_comisiones`, ahora derivada de esa lista.
  Un docente sin comisiones recibe `[]` y la pantalla muestra `Sin comisión`.
- **Pantalla:** `TeachersPage` espera 300 ms desde la última tecla, cancela el temporizador
  anterior, descarta la respuesta de una consulta vieja y consulta sin demora al vaciar el campo.
  Una sola letra dispara la búsqueda. El alta y la identidad visual no cambian.
- **Fuente de ejemplo:** `mockDataSource` aplica el mismo criterio y deriva las comisiones de su
  catálogo; no usa el conteo `comisiones_asignadas` de la planilla, que no es una relación.
- **Dónde:** `backend/app/schemas/padron.py`, `backend/app/services/padron.py`,
  `backend/app/api/padron.py`, `backend/app/tests/test_docentes_busqueda.py`,
  `frontend/src/admin/TeachersPage.jsx`, `frontend/src/domain/normalize.js`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/services/mockDataSource.js`,
  `frontend/src/admin/TeachersPage.test.jsx`, `frontend/src/services/dataService.test.jsx` y
  `frontend/src/services/apiDataSource.test.js`.

---

## Fuente de verdad del backlog

### D49 — GitHub Projects es la única fuente viva del backlog

- **Fecha:** 2026-10-23
- **Autor:** Mateo Ponce
- **Decisión:** el project #1 `TechAcademyBA` (owner `PonceMateo`) es la única
  fuente viva de las historias: cuáles existen, su texto, prioridad, épica,
  estimación y estado. `AGENTS.md` deja de tratar el CSV como respaldo y lo
  marca histórico, congelado. Una historia está terminada con `Status = Done`,
  no con el issue cerrado.
- **Por qué:** el board ya decía qué estaba hecho y el CSV no, así que mantener
  dos fuentes obligaba a sincronizarlas a mano y a decidir cuál ganaba en cada
  caso. Las tres historias que solo existían en el CSV (45, 46 y 47) se crearon
  como issues antes de congelarlo.
- **Alternativa descartada:** dejar el CSV como fuente de las restricciones y el
  board solo del estado. Duplica el mismo dato en dos lugares y vuelve a abrir
  la pregunta de cuál manda.
- **Costo:** leer el backlog ahora depende de `gh` autenticado con scope
  `project`. Sin acceso, el agente pide credenciales y, si el usuario prefiere
  seguir, trabaja con lo que haya en el repo y lo dice.

---

## Pendientes

Decisiones que hay que tomar y que **no** bloquean el scaffold. Se resuelven
con el cliente o entre los tres del equipo.

| # | Pendiente | Quién decide | Por qué sigue abierta |
|---|---|---|---|
| P1 | Esquema de cuotas y de cobro | Cliente | La historia #27 habla de "cuota vigente" y "cuota vencida": la regla no se puede escribir sin esto (D11). |
| P2 | Proveedor de correo | Equipo | Se elige en el sprint siguiente. La interfaz de D17 no cambia. |
| P3 | Camino de alcance (Must+Should o solo Must) | Cliente | No cambia el scaffold. |
| P5 | Cronograma y temas de clase | Cliente | La historia #38 los muestra al alumno pero ninguna historia los carga. |
| P6 | Datos que exige un alumno del exterior | Cliente | La historia #47 entra solo con pasaporte. |
| P7 | Dígito verificador del CUIL | Cliente | El CUIL es único pero **ya no es obligatorio** (D33): lo que sigue pendiente es validar su dígito verificador cuando venga cargado, y el equipo no lo pidió. |
| P8 | `.gitattributes` con `* text=auto eol=lf` | Equipo | Con `core.autocrlf=true` en Windows, git rompe el `end_of_line = lf` de `.editorconfig` en cada clon. Ver más abajo. |
| P10 | Firma de la Definition of Done | Equipo | Se firmó el recorrido el 2026-10-03, en local y después de que el PR #45 saliera mergeado, así que la firma quedó en `docs/verificacion-definition-of-done.md` y no en el PR. La fila de **revisión de la lista** sigue sin firmar: la hace alguien distinto de quien recorrió la interfaz. |
| P11 | Desviaciones de la HU 13 | Equipo | Aprobar el alta DNI-only y el `409` que no muestra el alumno existente (D44). El envío de credenciales ya se decidió: no se envía correo, la contraseña inicial se muestra al administrador y el alumno debe cambiarla en su primer ingreso (D45). |

### P4 — Resuelto: todos los montos son pesos argentinos

El pendiente pedía una decisión del cliente porque el Excel tenía al menos un cobro en dólares y
el modelo asumía pesos. La respuesta no fue cambiar el modelo: fue decidir que **los dólares de la
planilla son un dato de ese archivo, no una exigencia del sistema**, y que todos los montos son
pesos argentinos (D35).

Lo que queda escrito:

- No hay columna de moneda ni tipo que la admita. Un monto es `Numeric(14, 2)` y se muestra con el
  formato de es-AR.
- No hubo migración: el modelo ya era así.
- Si algún día hace falta otra moneda, es un change nuevo con columna de moneda y tipo de cambio
  con fecha, no un ajuste de esta decisión.

### P9 — Resuelto: el remoto sí existe y la integración continua ya corrió

Este pendiente se abrió sobre una afirmación que era **falsa**. Se escribió que el repositorio no
tenía remoto configurado, y de ahí salieron las tres cosas que se afirmaron después: que la
integración continua nunca se ejecutó, que no hay dónde firmar la lista y que la 12.5 no se puede
hacer.

Lo verificado, con comando:

- `git remote -v` devuelve `origin https://github.com/PonceMateo/TechAcademyBA.git`.
- La rama `feat/bootstrap-initial-scaffold` está pusheada e idéntica a `origin`.
- El `push` de `d86fa37` disparó el workflow y la corrida terminó en **`success`**, con los dos
  jobs (`backend` y `frontend`) en verde.

La única conclusión que sí era correcta: **la 12.5 sigue sin hacer**, porque depende de que el
equipo abra el pull request.

### Detalle de P8 — `core.autocrlf` contra `.editorconfig`

En una máquina Windows, `git config core.autocrlf` devuelve `true`: git
reescribe LF a CRLF al hacer checkout, así que los archivos llegan al árbol de
trabajo con CRLF aunque `.editorconfig` pida LF. El índice sigue normalizado a
LF, así que **no se generan diffs espurios**, pero la regla del `.editorconfig`
no se cumple en la práctica y el `diff` de un archivo que el editor reescribió
a LF muestra el cambio de fin de línea completo.

La solución es un `.gitattributes` con `* text=auto eol=lf`, que pisa el
`core.autocrlf` local. No se agregó acá porque `.gitattributes` no está en el
alcance de este change; queda a criterio del equipo agregarlo.

---

## Edición de curso (change `hu-3-editar-curso`)

### D50 — El código del curso no se edita y la unicidad de la edición es la del nombre

- **Fecha:** 2026-10-23
- **Autor:** Mateo Ponce
- **Decisión:** `PUT /cursos/{id}` actualiza solo `nombre` y `descripcion`. El `codigo` no forma
  parte del contrato de entrada: es una columna generada por la base a partir del `id` (D32) y un
  `codigo` en el cuerpo responde `422`. La edición conserva el `id` y el código generado, así que
  las comisiones y su historial siguen asociados al mismo curso.
- **Unicidad:** el nombre se normaliza con `normalize_name` y se compara contra el resto del
  catálogo **excluyendo el propio curso**. Guardar el mismo nombre no choca contra su propia fila;
  un nombre que ya pertenece a otro curso responde `409` y nombra el curso existente. El índice
  `uq_curso_nombre_norm` sigue cortando la carrera entre dos ediciones simultáneas, y ese caso se
  degrada al mismo `409` sin inventar un nombre, igual que el alta.
- **Menú `⋮`:** la acción de edición vive en un menú local a `CoursesPage`, no en un componente
  compartido de `components/ui`. Hoy la usa una sola pantalla; si otra necesita el mismo menú, se
  promueve entonces. El cuerpo de la tarjeta sigue abriendo el curso y el botón `⋮` es un control
  hermano, para no anidar botones.
- **Por qué:** el texto original de la HU 3 pedía editar el código, pero D32 lo define como un dato
  derivado que no se carga. La desviación queda registrada acá y el issue de la historia se
  actualizó antes de implementar.
- **Dónde:** `backend/app/schemas/catalogo.py`, `backend/app/services/catalogo.py`,
  `backend/app/api/catalogo.py`, `backend/app/tests/test_edicion_curso.py`,
  `frontend/src/admin/CoursesPage.jsx`, `frontend/src/admin/CoursesPage.test.jsx`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/mockDataSource.js`, `frontend/src/services/dataService.test.jsx` y
  `frontend/src/services/apiDataSource.test.js`.

---

## Edición de comisión (change `hu-4-editar-comision`)

### D51 — El cupo se valida contra las inscripciones activas y la edición no toca el resto del contrato

- **Fecha:** 2026-10-23
- **Autor:** Mateo Ponce
- **Decisión:** `PUT /comisiones/{id}` actualiza `docente_id`, `dias_horarios`, `arancel` y
  `cupo_maximo`. El curso, el número, la modalidad, la sede y el código quedan fuera del contrato
  con `extra="forbid"`, así que mandarlos responde `422` y la comisión conserva esos valores. El
  código derivado `{curso.codigo}-{numero}` (D34) tampoco cambia: no es una columna.
- **Cupo:** la reducción se compara contra las inscripciones en estado `ACTIVA`, el mismo criterio
  que `vacantes` (D10) y que el rechazo de la comisión llena. `EN_ESPERA`, `BAJA` y `COMPLETADA` no
  ocupan banco. Cuando el cupo nuevo es menor, la API responde `422` —y no `409`, que queda para
  los conflictos de unicidad— con un mensaje que dice cuántos inscriptos hay. No hay CHECK en la
  base: la cantidad vive en otra tabla y un CHECK no puede consultarla.
- **Techo asumido:** la cuenta de inscriptos y el `UPDATE` no están serializados contra una
  inscripción simultánea, igual que hoy el alta de inscripción cuenta y después inserta. Cerrarlo
  de verdad exige `SELECT ... FOR UPDATE` en los dos caminos, y el de inscripción no es de esta
  historia; a la escala del proyecto la ventana es despreciable y una edición posterior lo corrige.
- **Inscriptos en el modal:** la pantalla los deriva como `cupo_maximo - vacantes` de la fila, sin
  agregar un campo al contrato. Es un dato de contexto para que la secretaría vea el piso; la
  autoridad es el servidor y su rechazo se muestra tal cual.
- **Docente inactivo:** el selector ofrece el docente asignado aunque no esté activo, rotulado
  `(baja)`, porque `GET /docentes` devuelve solo activos y sin esa opción una comisión con un
  docente dado de baja no se podría guardar ni para corregir el arancel.
- **Por qué:** el texto de la HU 4 pide corregir la oferta sin tocar inscripciones ni pagos, y el
  cupo es el único dato nuevo del que hay que impedir un estado incoherente.
- **Dónde:** `backend/app/schemas/catalogo.py`, `backend/app/services/catalogo.py`,
  `backend/app/api/catalogo.py`, `backend/app/tests/test_edicion_comision.py`,
  `frontend/src/admin/CoursesPage.jsx`, `frontend/src/admin/CoursesPage.test.jsx`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js` y
  `frontend/src/services/mockDataSource.js`.

---

## Edición y acceso del docente (change `hu-11-editar-docente`)

### D52 — La edición sincroniza la cuenta y el restablecimiento obliga a cambiarla

- **Fecha:** 2026-10-23
- **Autor:** Mateo Ponce
- **Decisión:** `PUT /docentes/{id}` actualiza nombre, apellido, DNI, email y teléfono. El CUIL
  sigue fuera del contrato (D33): un `cuil` en el cuerpo responde `422`. En la misma transacción se
  sincronizan `nombre` (`"Nombre Apellido"`) y `email` del `Usuario` vinculado, así que el docente
  entra con el correo nuevo sin que queden dos verdades.
- **Vigencia:** D57 reemplaza esta parte: desde `validaciones-formularios`, el `PUT` acepta `cuil`
  opcional (omitido conserva, `null` borra).
- **Unicidad:** el DNI se compara solo contra el padrón de docentes, excluyendo al propio, que es
  lo que dice D5 y lo que permite que una misma persona sea alumna y docente. El email se verifica
  con `ensure_email_available` excluyendo al docente y a su propia cuenta, y sigue siendo único
  entre los tres padrones (M1). Un `uq_usuario_email` que llegue por la carrera entre dos ediciones
  se traduce al mismo `409` que nombra el email.
- **Docente sin cuenta:** se edita igual y la sincronización se saltea. No se crea una cuenta
  implícita: el alta garantiza que todo docente nuevo tenga una, así que el caso es solo de datos
  históricos.
- **Restablecimiento:** `POST /docentes/{id}/password` guarda el hash bcrypt de la contraseña que
  define Administración, invalida la anterior y deja `must_change_password = true`, el mismo
  mecanismo que el alta de alumno (D45). No se envía correo ni se devuelve la contraseña en claro.
  No toca `is_active`: reactivar una cuenta dada de baja es otra decisión y no la pide la historia.
  Un docente sin cuenta responde `409`.
- **Fuera del alcance:** el alta de docente **sigue** creando la cuenta con
  `must_change_password = false` y su comentario todavía dice que el flujo de cambio de contraseña
  no existe, aunque sí existe. Corregirlo cambia el comportamiento de la HU 9 y sus pruebas, así
  que queda como deuda anotada y no se toca acá.
- **Por qué:** un DNI o un mail mal cargado obligaba a crear un docente duplicado, y un docente que
  perdía la contraseña no tenía forma de volver a entrar: el restablecimiento administrativo solo
  existía para alumnos.
- **Dónde:** `backend/app/schemas/padron.py`, `backend/app/services/padron.py`,
  `backend/app/api/padron.py`, `backend/app/tests/test_edicion_docente.py`,
  `frontend/src/admin/TeachersPage.jsx`, `frontend/src/admin/TeachersPage.test.jsx`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js` y
  `frontend/src/services/mockDataSource.js`.

---

## Registro manual de cobranzas (change `hu-21-registrar-pago-manual`)

### D53 — La HU 21 registra la cobranza y la solicitud de Factura A, sin emitir factura

- **Fecha:** 2026-10-23
- **Autor:** Equipo TechAcademy BA
- **Decisión:** `POST /cobranzas` y `GET /cobranzas` son de Administración
  (`require_roles(Rol.ADMIN)`) y persisten `Pagador`, `Cobranza` e `Imputacion` en una sola
  transacción. Un alta incompleta no deja filas parciales.
- **Pagador:** se crea uno por operación, sin deduplicación ni padrón de pagadores. El formulario
  no captura documento en los pagos normales y el cliente pidió no administrar un maestro de
  terceros; el nombre del titular se conserva tal como se ingresó. La HU 22 podrá agregar la
  búsqueda o el padrón sin cambiar el contrato de esta historia.
- **Imputación:** el formulario elige un alumno, pero el modelo exige una inscripción. Se agrega
  `GET /alumnos/{id}/inscripciones` y `POST /cobranzas` acepta `inscripcion_id`. El backend valida
  que la inscripción exista, pertenezca al alumno y esté `ACTIVA`. Si se omite y el alumno tiene
  exactamente una activa, la usa; con cero o varias responde 422. No se elige la "más reciente":
  imputar a una comisión equivocada es peor que pedir una elección.
- **Factura A:** la HU 21 **no crea registros `Factura`**. La solicitud queda en
  `cobranza.factura_a_solicitada` (migración aditiva `0004_cobranza_factura_a`) y el CUIT válido
  se guarda en `Pagador.documento` y `Pagador.documento_norm`. La emisión es la HU 25. Sin
  solicitud no se asume Factura B: el historial muestra `A` solo cuando se pidió y `—` en los
  demás casos.
- **Validación:** Pydantic rechaza fecha futura en `America/Argentina/Buenos_Aires`, importe
  menor o igual a cero, medio o estado fuera del enum, causa vacía cuando el comprobante no está
  acreditado y CUIT sin dígito verificador. Los CHECKs de la base siguen como segunda defensa.
  Un error de integridad se traduce a 422 con un mensaje de interfaz, sin exponer SQL.
- **Historial:** `GET /cobranzas` ordena por fecha e id descendente, devuelve pagador e imputación
  resueltos y acepta `q` para coincidencia parcial por nombre de titular. El frontend recarga el
  historial después de un `201` y solo confirma cuando la API respondió bien.
- **Pantalla:** conserva los campos y la identidad visual. El alumno se elige con un combobox que
  busca por nombre, apellido, DNI o email; al elegirlo se muestran su nombre y DNI con la opción
  de cambiarlo. Con una sola inscripción activa se selecciona sola, con varias se ofrece el
  selector `Inscripción a imputar` y sin ninguna se bloquea el alta imputada. El CUIT aparece solo
  al marcar Factura A. La fecha futura se valida antes de enviar.
- **Dónde:** `backend/app/models/cobranza.py`, `backend/alembic/versions/0004_cobranza_factura_a.py`,
  `backend/app/schemas/cobranzas.py`, `backend/app/services/cobranzas.py`,
  `backend/app/api/cobranzas.py`, `backend/app/api/alumnos.py`, `backend/app/api/router.py`,
  `backend/app/services/inscripciones.py`, `backend/app/tests/test_cobranzas_api.py`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/mockDataSource.js`, `frontend/src/admin/PaymentsPage.jsx`,
  `frontend/src/admin/PaymentsPage.test.jsx` y las pruebas de la frontera de datos.

### D54 — El horario de cursada de la comisión se guarda estructurado (change `selector-horarios-comision`)

- **Fecha:** 2026-10-24
- **Autor:** Equipo TechAcademy BA
- **Decisión:** el horario de una comisión deja de ser texto libre y pasa a ser una fila por día
  en la tabla nueva `comision_horario` (`comision_id`, `dia` `LUN`..`DOM`, `inicio` y `fin`
  `TIME`), con `UNIQUE(comision_id, dia)` y CHECK de minutos en la grilla de 15, horas entre 6:00
  y 22:00 y `fin > inicio`.
- **`dias_horarios` no se dropea:** sigue siendo la columna de texto que leen los listados, pero
  desde este change la escribe el backend a partir de las filas, con el formato del resumen
  (`Lun y Mié 19-21hs`). Si el front mandara también el texto, serían dos fuentes de verdad. La
  migración `0005` es reversible y, al revertirse, deja el texto intacto.
- **Contrato:** `POST` y `PUT` de comisión reciben `horarios: [{dia, inicio, fin}]` con strings
  `"HH:MM"` y siguen con `extra="forbid"`, así que `dias_horarios` en el cuerpo es un `422`. La
  lista no puede estar vacía ni repetir día; con un solo rango por día, un día repetido ya cubre
  el caso de dos rangos que se pisan.
- **Choque de horario:** el servicio compara los rangos del mismo docente con `a.inicio < b.fin AND
  b.inicio < a.fin` sobre comisiones vigentes del mismo día, excluyendo la propia en la edición, y
  la ruta lo traduce a `409` con la comisión en conflicto. La comparación es estricta: 18:30/18:30
  se permite. La API es la autoridad y el front no pre-validá.
- **Dependencia:** `react-datepicker` en modo solo hora (`showTimeSelect` + `showTimeSelectOnly`,
  `timeIntervals={15}`) es la única dependencia nueva, porque el proyecto ya usa React 19 y el
  selector necesita tipeo con popover dentro de un modal. Se descartan el `<select>` nativo de 65
  opciones y una librería de UI completa.
- **`Modal` compartido:** gana pila de modales y foco atrapado, para que el selector se abra sobre
  el formulario de comisión sin que `Escape` cierre los dos y sin que el foco se escape al fondo.
- **Dónde:** `backend/app/models/catalogo.py`, `backend/alembic/versions/0005_comision_horario.py`,
  `backend/app/schemas/catalogo.py`, `backend/app/services/catalogo.py`, `backend/app/api/catalogo.py`,
  `frontend/src/domain/horarios.js`, `frontend/src/components/ui/Modal.jsx`,
  `frontend/src/admin/CoursesPage.jsx` y sus tests.

### D55 — La corrección del estado de una cobranza actualiza la fila y se audita en `audit_log` (change `hu-21-editar-estado-cobranza`)

- **Fecha:** 2026-10-25
- **Autor:** Santiago Torrens
- **Decisión:** la ampliación de la HU 21 expone `PATCH /cobranzas/{id}/estado` (rol `ADMIN`) con
  `estado` y `justificacion`. La matriz de transiciones es `ACREDITADO → OBSERVADO | RECHAZADO`,
  `OBSERVADO → ACREDITADO | RECHAZADO` y `RECHAZADO → ACREDITADO`; las dos primeras permiten
  corregir un pago acreditado por error. Cualquier otra combinación, incluido el cambio al mismo
  estado, responde 422; una cobranza inexistente, 404.
- **Por qué una actualización y no un alta:** el comprobante existe y su importe, titular, fecha e
  imputación ya están registrados. Crear una cobranza nueva duplicaría el ingreso y la imputación,
  así que se actualiza la fila original y no se toca nada más que el estado, su causa cuando
  corresponde y su registro de auditoría.
- **Causa:** el modelo exige `causa` mientras la cobranza no está acreditada, así que al pasar a
  `OBSERVADO` o `RECHAZADO` se guarda la justificación como causa, que es el motivo que muestra el
  historial. Al acreditar se conserva la causa anterior como registro de por qué se había
  observado, y la tabla deja de mostrarla mientras el estado sea `ACREDITADO`.
- **Indicadores:** el último pago imputado de la ficha de habilitación se deriva de
  `GET /cobranzas` filtrando `ACREDITADO`, así que una cobranza observada o rechazada deja de
  contarse sin cambios de código y queda cubierto por prueba.
- **Auditoría:** se reutiliza `audit_log`, que ya es de solo agregado e inmutable por trigger, con
  `accion = "cobranza.estado_cambiado"`, `entidad = "cobranza"`, `entidad_id` y un `detalle` JSON
  con `estado_anterior`, `estado_nuevo`, `justificacion` y `fecha`. El autor y la fecha quedan
  además en `cobranza.estado_cambiado_por` y `cobranza.estado_cambiado_at`, columnas que el modelo
  ya tenía para la HU 24. **No hace falta migración Alembic.** Estado y auditoría se escriben en
  la misma transacción, con la fila tomada con `FOR UPDATE` para que dos cambios simultáneos no
  dejen dos entradas.
- **La causa:** `cobranza.causa` se reemplaza por la justificación cuando el estado nuevo no está
  acreditado, porque el CHECK del modelo la exige y es el motivo que la fila muestra. Al acreditar
  no se borra: queda como registro de por qué se había observado, y la tabla no la muestra bajo un
  badge `ACREDITADO`.
- **Pantalla:** la columna `ACCIONES` ofrece `Editar estado` en todas las filas y el selector de
  destino sale de la misma matriz de transiciones, así que solo ofrece cambios que la API acepta.
  El modal reutiliza el componente compartido, muestra titular, alumno imputado, importe, fecha y
  estado actual, pide la justificación, confirma antes de enviar y reemplaza la fila con la
  respuesta del backend. Si el backend falla, el error se muestra en el modal y la fila no cambia.
- **Dónde:** `backend/app/schemas/cobranzas.py`, `backend/app/services/cobranzas.py`,
  `backend/app/api/cobranzas.py`, `backend/app/tests/test_cobranzas_estado_api.py`,
  `frontend/src/domain/enums.js`, `frontend/src/services/dataService.js`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/services/mockDataSource.js`,
  `frontend/src/admin/PaymentsPage.jsx`, `frontend/src/admin/PaymentsPage.test.jsx`,
  `frontend/src/admin/AccessPage.test.jsx` y `frontend/src/services/apiDataSource.test.js`.

### D56 — Las migraciones de producción se aplican solas, con expand/contract

- **Fecha:** 2026-10-25
- **Autor:** Mateo Ponce
- **Decisión:** el job `migrations` de `.github/workflows/ci.yml` corre `alembic upgrade head`
  contra Supabase producción en cada push a `main`, después de que pasen `backend` y `frontend`.
  Usa el environment `db-migrations`, restringido a `main` y con revisores obligatorios, así que
  cada corrida espera aprobación manual antes de tocar la base. Antes se aplicaban a mano y la
  base quedó atrás (`0004` se mergeó sin aplicar), que es exactamente el fallo que esto evita.
- **Por qué un job y no la integración de Supabase:** Supabase solo aplica su propio formato
  `supabase/migrations/*.sql`; Alembic es Python y `0005` lee filas para convertir textos, así
  que no se puede emitir como SQL estático.
- **Expand/contract, no negociable:** toda migración nueva agrega primero (columna nula o con
  default, tabla, índice); el código deja de usar lo viejo en un deploy posterior; lo viejo se
  borra recién cuando nada lo lee. Vercel deploya en paralelo al workflow, así que el esquema
  nuevo tiene que servir al backend viejo y al nuevo durante esa ventana.
- **Salvaguardas:** el job depende de las dos suites; `concurrency` deja de cancelar runs en
  `main` para no interrumpir una migración; el environment `db-migrations` exige aprobación
  manual; la URL vive en el secret `SUPABASE_DATABASE_URL` de ese environment (driver
  `postgresql+psycopg://`, pooler de sesión en el puerto 5432). Un fallo del job deja el run en
  rojo.
- **Límite:** nada impide mergear una migración destructiva. La regla es de revisión, y el
  environment con revisores es la única barrera automática disponible. El respaldo de la base
  sigue siendo el límite real del rollback.
- **Dónde:** `.github/workflows/ci.yml`, `README.md`, `AGENTS.md`.

### D57 — Validaciones compartidas de los formularios y CUIL opcional del docente (change `validaciones-formularios`)

- **Fecha:** 2026-10-25
- **Autor:** Mateo Ponce
- **Decisión — teléfono:** el teléfono de docentes y alumnos se carga con un control de país
  (`react-phone-number-input`, `defaultCountry="AR"`, todos los países) y se envía siempre en
  E.164 o `null`. La API revalida la forma con `TelefonoE164` (`+`, primer dígito distinto de cero
  y 7 a 15 dígitos) y **deja de aceptar texto libre**: es un cambio breaking del contrato, y por
  eso el front y el back se despliegan juntos. El regex no agrega `phonenumbers` al backend: el
  front valida con la librería y la API solo garantiza la forma de transporte.
- **Por qué no parsear el teléfono guardado en la API:** hay datos legacy
  (`+54 11 4000-0001` en el seed) y una normalización en el servidor obligaría a decidir qué hacer
  con los que no parsean en el camino de lectura. Se resolvió en el control: el valor que se puede
  interpretar se muestra ya normalizado, el que no se puede interpretar se conserva tal cual **sin
  aviso** al cargar y hay que reingresarlo para guardar. No se migran los teléfonos guardados.
- **Corrección — formato visible del teléfono (2026-10-26):** el control mostraba `+54` como texto y
  perdía el foco a mitad del tipeo. La causa raíz era que el modo de texto libre se decidía con
  `parsePhoneNumber`, y mientras se escribe el valor es un parcial (`+54`, `+541`) que la librería
  todavía no reconoce; eso reemplazaba el control por un input de texto, que además acepta letras.
  Ahora el modo se decide por la forma del valor (`^\+\d[\d\s().-]*$`) y al selector se le pasa el
  parcial tal cual. Se agrega `displayInitialValueAsLocalNumber` para que un número guardado se vea
  sin el `+54` (el prefijo lo aporta el selector de país). El valor que sale sigue siendo E.164 o
  vacío.
- **Corrección — CUIL guardado y CUIL repetido (2026-10-26):** dos casos que la revisión encontró.
  (1) `partirCuil` deja los controles vacíos cuando el prefijo guardado no es `20/23/24/27` —una
  fila de antes de D57, cuando la columna era obligatoria y el CHECK solo pedía "no vacío"—, así
  que editar el teléfono mandaba `cuil: null` y borraba el CUIL sin que nadie lo pidiera: ahora ese
  caso **omite** el campo del `PUT` y el servicio conserva el guardado; vaciar los controles de un
  CUIL que sí se pudo mostrar sigue mandando `null`. (2) el índice `uq_docente_cuil` no estaba en
  `_traducir_duplicado`, así que dos docentes con DNI `1112222` y `01112222` —distintos, pero el
  mismo CUIL— recibían un 409 genérico: ahora dice "CUIL", como el DNI y el email.
- **Decisión — validadores compartidos:** las reglas puras del front viven en
  `frontend/src/domain/validacion.js` (`emailConForma`, `dniConForma`, `dniDigitos`, `componerCuil`,
  `partirCuil`) y las del back en `backend/app/schemas/validators.py` (`EmailConForma`,
  `DniConForma`, `TelefonoE164`, `validar_cuil`). El DNI del docente pasa a usar la misma regla que
  el del alumno (7 u 8 dígitos con puntos, espacios o guiones) y se retira el validador local de
  `schemas/alumnos.py`. La alternativa era una copia por pantalla y por esquema, que es justamente
  lo que este change elimina.
- **Decisión — CUIL opcional:** `DocenteCreate`/`DocenteUpdate` aceptan `cuil` opcional. Se valida
  en el contrato de entrada —11 dígitos después de quitar guiones, prefijo `20/23/24/27` y los 8
  del medio iguales al DNI con `zfill(8)`— porque el formulario y la API tienen que rechazar lo
  mismo; validarlo solo en el servicio dejaría el `422` fuera del contrato. **No se calcula ni se
  valida el dígito verificador** (decisión explícita del alcance: el verificador se escribe a mano
  y se guarda como vino, así que el caso borde 10 no existe). En `PUT`, omitirlo conserva el CUIL
  actual y `null` lo borra; se distingue con `model_fields_set` porque `DocenteUpdate` hereda del
  alta y el servicio pisa todos los campos.
- **Decisión — controles del CUIL:** el formulario lo arma con tres piezas (select de prefijo que
  arranca vacío, DNI de solo lectura con ceros a la izquierda y verificador de un dígito) en lugar
  de un input único, y la tabla lo muestra como `XX-XXXXXXXX-X`. Cambiar el DNI o el prefijo limpia
  el verificador; al editar se recomponen los 8 dígitos con el DNI actual, así que un CUIL guardado
  que no coincidía se corrige al guardar.
- **Decisión — seed:** el CUIL de Rita pasa a `27301112225` (`27-30111222-5`, coherente con su DNI
  `30111222`) y `_upsert_docente` asigna `cuil` también en la rama de fila existente. Sin eso,
  volver a correr el seed no corregiría una base que ya tiene el CUIL viejo. El teléfono del seed
  se deja como `+54 11 4000-0001` a propósito: es el caso legacy parseable que ejercita la
  normalización al editar.
- **Decisión — fuera de alcance:** el mapeo de los `422` de Pydantic a errores por campo va en el
  change aparte `errores-422-por-campo`; acá el rechazo de la API sigue llegando como un mensaje
  general. Tampoco se tocan `StudentProfilePage`, el CUIT de la empresa, el nombre de curso con
  solo espacios, el modal de inscripción ni las validaciones de `PaymentsPage`.
- **Alternativas descartadas:** un input único de CUIL (el pedido pide prefijo, DNI y verificador
  separados); calcular el verificador por módulo 11 (queda para cuando haya docentes reales);
  normalizar los teléfonos legacy en una migración (el front ya puede reingresarlos); y agregar
  `phonenumbers` al backend en este change (no hace falta para la forma de transporte).
- **Dónde:** `backend/app/schemas/validators.py`, `backend/app/schemas/alumnos.py`,
  `backend/app/schemas/padron.py`, `backend/app/services/padron.py`,
  `backend/app/services/seed.py`, `frontend/src/domain/validacion.js`,
  `frontend/src/components/ui/CampoTelefono.jsx`, `frontend/src/admin/TeachersPage.jsx`,
  `frontend/src/admin/StudentsPage.jsx`, `frontend/src/admin/CoursesPage.jsx`.

## Imputaciones de una cobranza (HU 23)

### D58 — La cobranza es una sola y sus imputaciones se suman hasta el importe

- **Fecha:** 2026-10-27
- **Autor:** santitorrens1
- **Decisión:** se reutiliza `Imputacion` y su relación con `Cobranza`; **no hay migración**. El
  alta acepta `imputaciones[]` (`inscripcion_id` **o** `empresa_id`, más `monto`) como alternativa
  a `alumno_id`/`inscripcion_id`. Sin ninguno de los dos, la cobranza queda sin imputar.
- **Reparto:** la suma de las imputaciones no puede superar `cobranza.importe`; cada monto debe
  ser positivo y un mismo destino no puede repetirse en el mismo pedido. Se valida en Pydantic
  para devolver 422 con mensaje de interfaz y otra vez en el servicio, que es la única defensa
  cuando ya existen imputaciones previas.
- **Imputación posterior:** `POST /cobranzas/{id}/imputaciones` reparte solo el saldo. Bloquea la
  cobranza con `SELECT ... FOR UPDATE` antes de leer lo imputado, así dos operaciones simultáneas
  se serializan y la segunda no puede sobreimputar. No crea otra cobranza ni toca las imputaciones
  anteriores; el cambio queda en `audit_log` (`cobranza.imputacion_agregada`) con el saldo
  restante.
- **Compatibilidad:** la respuesta conserva `imputacion` (la primera) y agrega `imputaciones`,
  `monto_imputado` y `saldo_sin_imputar`. La tabla de la HU 21 sigue leyendo `imputacion.nombre`.
- **Empresas:** el backend acepta `empresa_id` reutilizando `Imputacion.empresa_id` y exige que la
  empresa esté activa y tenga un `ContratoCorporativo` en estado `ACTIVO`. **Bloqueo:** la HU 19
  tiene el modelo pero no endpoint ni pantalla para crear contratos (`/empresas` solo da alta y
  consulta), así que el formulario no ofrece el destino empresa: no se inventan contratos ni
  datos. Cuando exista la HU 19 alcanza con agregar el selector; la API ya lo soporta y está
  probada.
- **Historial del alumno:** se agrega `GET /alumno/pagos` (rol `ALUMNO`), limitado a
  `usuario.alumno_id`. `importe` es lo imputado a ese legajo, no el total del comprobante, porque
  un pago repartido entre varios alumnos debe mostrar la parte de cada uno.

### D59 — El titular se completa desde la edición del estado, solo si quedó sin identificar

- **Fecha:** 2026-10-27
- **Autor:** santitorrens1
- **Decisión:** `PATCH /cobranzas/{id}/estado` acepta `titular` opcional y `estado` pasa a ser
  opcional, con la regla de que hay que enviar al menos uno. Así se puede completar el pagador de
  un comprobante registrado como `Sin identificar` sin obligar a cambiar el estado y volverlo a
  cambiar. La justificación también es opcional cuando solo se completa el titular; si se informa
  un estado sigue siendo obligatoria. El alta sigue guardando `Sin identificar` cuando el
  formulario no trae titular.
- **Límite:** solo se completa un titular ausente. Si el pagador ya tiene nombre, la API responde
  422 y no lo reescribe; no se agrega un padrón de pagadores ni se edita el documento.
- **Auditoría:** un cambio solo de titular deja `audit_log` con `accion =
  "cobranza.titular_completado"` y el titular anterior y nuevo; si además cambia el estado, la
  entrada sigue siendo `cobranza.estado_cambiado` e incluye los dos datos.
## Panel del alumno (change `hu-38-42-43-panel-alumno`)

### D60 — El autoservicio del alumno es un recurso `/alumno` sin identificador, con el estado derivado y el perfil sincronizado

- **Fecha:** 2026-10-27
- **Autor:** PonceMateo
- **Decisión:** las cuatro rutas del panel del alumno —`GET /alumno/inscripciones`,
  `GET /alumno/inscripciones/{codigo}`, `GET /alumno/mi-perfil` y `PUT /alumno/mi-perfil`— viven en un
  router propio, en singular y **sin ningún identificador de alumno en la URL**: el alumno sale de
  `usuario.alumno` de la cuenta autenticada. El detalle de cursada resuelve la comisión por código
  dentro de las inscripciones propias y responde `404` con el mismo mensaje cuando no existe y cuando
  es de otro. El estado de habilitación y su causa salen de `services/habilitacion.derivar_estado`,
  la misma función que usa Administración, sin recalcular nada en el schema ni en el frontend. La
  edición de contacto acepta solo `email` y `telefono` (`extra="forbid"`), valida la unicidad con
  `ensure_email_available` excluyendo la propia cuenta y actualiza `Alumno.email`/`telefono` y
  `Usuario.email` en una sola transacción.
- **Por qué:** los endpoints de `/alumnos` son de Administración y reciben `alumno_id` por
  parámetro; reutilizarlos obligaría a filtrar por cuenta dentro de cada handler y dejaría abierto un
  IDOR en cuanto una ruta lo olvidara. `/alumno` no acepta identificador, así que no hay nada que
  falsificar. `derivar_estado` es la única forma de que la causa que ve el alumno no pueda diferir de
  la administrativa (HU 42, incluido el forzado de Secretaría). El email es el login y está duplicado
  en `Alumno` y `Usuario`: separarlos rompe el ingreso, de ahí la transacción única (mismo patrón de
  D52).
- **El cronograma se deriva, no se inventa:** los próximos encuentros salen de `comision_horario`
  desde el día corriente y el tema de `Clase` cuando existe; la fecha de fin no se modela porque
  `comision` no tiene `fecha_fin` y el contrato informa que todavía no está definida. Queda un
  `ponytail:` en el servicio: el cálculo no conoce feriados ni suspensiones y, cuando #33/#34 carguen
  las clases reales, la fuente pasa a ser esa tabla.
- **Fuera de alcance:** los pagos del alumno (HU 40), el link de la clase (HU 39) y los certificados.
  El cambio de contraseña del panel reutiliza `POST /auth/change-password` a través de
  `SessionContext.changePassword`: no se agrega ruta ni pantalla.
- **Cambio de contraseña voluntario:** `SessionContext.changePassword` acepta `redirigir: false` para
  que la tarjeta de seguridad del perfil (HU 43) se quede en la pantalla y pueda informar el
  resultado; el cambio obligatorio del primer ingreso sigue volviendo al inicio de la sección, que
  es de donde vino el `403`.
- **Alternativas descartadas:** `/alumnos/me`, que choca con el orden de rutas de `/{alumno_id}`;
  exponer el link virtual en el detalle antes de la HU 39; y agregar `fecha_fin` a `comision` para
  poder pintar un cronograma completo.
- **Dónde:** `backend/app/schemas/alumno.py`, `backend/app/services/alumno.py`,
  `backend/app/api/alumno.py`, `backend/app/api/router.py`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/mockDataSource.js`, `frontend/src/alumno/StudentCoursesPage.jsx`,
  `frontend/src/alumno/CourseDetailPage.jsx`, `frontend/src/alumno/StudentProfilePage.jsx`.

## Panel del alumno: tablero, sección de cursos y horarios (change `hu-38-42-43-panel-alumno`)

### D61 — La raíz `/alumno` es el Dashboard, `Mis Cursos` es una pantalla propia y cada encuentro trae su horario

- **Fecha:** 2026-10-27
- **Autor:** PonceMateo
- **Decisión:** el índice del shell del alumno pasa a llamarse `Dashboard` y conserva solo lo que ya
  tenía —el saludo, los cuatro indicadores y `Tu agenda`—; las tarjetas de las inscripciones se
  mudan a `Mis Cursos`, una pantalla propia en `/alumno/cursos` accesible desde un ítem nuevo del
  panel lateral (orden del menú: `Dashboard`, `Mis Cursos`, `Mis Pagos`, `Pagar la cuota`,
  `Certificados`, `Mi Perfil`). El ítem `Dashboard` es `exacta` sobre `/alumno` y el de cursos no,
  así el detalle de una cursada sigue destacando y nombrando a `Mis Cursos` en el breadcrumb. Cada
  encuentro del cronograma y de la agenda trae además `horario`, el rango de ese día en la grilla de
  la comisión, derivado en `_proximos_encuentros` y no calculado en el frontend.
- **Por qué:** el usuario pidió al revisar el panel que la raíz fuera un tablero y no una lista, y
  que la agenda y el detalle dijeran a qué hora se dicta cada encuentro. El horario se deriva de
  `comision_horario` —la misma fuente que los días— para que no haya dos lugares que lo calculen.
- **Sin texto de tema de relleno:** un encuentro sin `Clase` cargada viaja sin tema y la pantalla no
  completa nada en su lugar; `Tema a confirmar` no existe en el dominio y se eliminó de las dos
  pantallas. La fila queda con fecha, horario y tema vacío hasta que #33/#34 carguen las clases.
- **Rebase sobre `main`:** la rama se rebasó sobre `origin/main` (HU 23), que traía su propio
  `backend/app/api/alumno.py` con `GET /alumno/pagos`; las dos versiones se unieron en un solo
  router con las cinco rutas y una sola inclusión en `router.py`. Por esa colisión esta decisión es
  `D61`: `main` ya había ocupado `D58` y `D59`.
- **Dónde:** `backend/app/schemas/alumno.py`, `backend/app/services/alumno.py`,
  `frontend/src/alumno/StudentDashboardPage.jsx`, `frontend/src/alumno/StudentCoursesPage.jsx`,
  `frontend/src/alumno/CourseDetailPage.jsx`, `frontend/src/alumno/navegacion.js`,
  `frontend/src/App.jsx`, `frontend/src/mocks/inscripciones.js`.

## Credenciales iniciales propias para docentes (change `hu-66-credenciales-docente`)

### D62 — El alta de docente entrega una contraseña inicial propia y las cuentas existentes no se tocan

- **Fecha:** 2026-10-31
- **Autor:** Santiago Torrens
- **Decisión:** el alta de docente deja de usar la contraseña de demostración de `CONTRASEÑA_DEMO`.
  Genera una contraseña inicial con la misma convención de D45 —`<primer nombre><DNI>`, primer
  nombre en minúsculas y sin tildes, DNI normalizado a dígitos—, guarda solo su hash bcrypt y crea
  la cuenta con `must_change_password = true`. `María González` con `30.111.222` recibe
  `maria30111222`.
- **Helper compartido:** `generar_password_inicial` se muda de `app/services/alumnos.py` a
  `app/services/normalization.py`, que ya reúne las normalizaciones puras del dominio. El alta de
  alumno la sigue importando desde `alumnos.py`, así que su contrato y sus pruebas no cambian, y el
  alta de docente la usa del mismo lugar. El fallback de nombre vacío pasa a `usuario`, porque el
  helper ya no es exclusivo del padrón de alumnos; los dos contratos exigen nombre no vacío, así que
  el caso no se alcanza desde la API.
- **Entrega única:** `POST /docentes` responde `DocenteCreadoOut`, que extiende `DocenteOut` con
  `password_inicial`. `GET /docentes`, `PUT /docentes/{id}` y `POST /docentes/{id}/password` siguen
  devolviendo `DocenteOut` y no exponen la contraseña ni el hash. El frontend la guarda en un estado
  efímero, la muestra en el modal de credenciales y la borra al cerrarlo: no queda en el listado, en
  la edición ni al recargar. **No se envía ningún correo ni se usa SMTP.**
- **Primer ingreso sin rutas nuevas:** el docente entra con `POST /auth/login`, lee su sesión con
  `GET /auth/me` y cambia la contraseña con `POST /auth/change-password`. Mientras
  `must_change_password` siga en `true`, `require_roles` responde `403` en las rutas de rol (D45).
  No se agregan endpoints ni pantallas de autenticación; se reutilizan `SessionContext`,
  `RequireRole` y `ChangePasswordPage`.
- **Docentes existentes (D52):** el cambio está solo en `crear_docente`. No hay migración de datos,
  ni `UPDATE` masivo, ni regeneración de contraseñas: las cuentas creadas antes de la HU 66
  conservan su hash, su `must_change_password`, sus sesiones y el restablecimiento administrativo de
  la HU 11, que ya vuelve a exigir el cambio.
- **Por qué:** una contraseña compartida y pública convierte el alta en una cuenta insegura, y el
  flujo de cambio obligatorio ya existe desde la HU 13. Regenerar las cuentas históricas habría
  invalidado credenciales ya entregadas y sesiones vigentes sin que nadie lo pidiera.
- **Dónde:** `backend/app/services/normalization.py`, `backend/app/services/alumnos.py`,
  `backend/app/services/padron.py`, `backend/app/schemas/padron.py`, `backend/app/api/padron.py`,
  `backend/app/core/security.py`, `backend/app/tests/test_altas_api.py`,
  `backend/app/tests/test_docente_credenciales.py`, `frontend/src/admin/TeachersPage.jsx`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/mockDataSource.js` y sus pruebas.

## Edición del perfil del docente (change `editar-perfil-docente`)

### D63 — El autoservicio del docente es un recurso `/docente` sin identificador y sincroniza el email con la cuenta

- **Fecha:** 2026-10-31
- **Autor:** Santiago Torrens
- **Decisión:** el docente edita su email y su teléfono desde `Mi Perfil` con `GET` y `PUT
  /docente/mi-perfil`, bajo `require_roles(Rol.DOCENTE)`. La ruta es **singular y no recibe ningún
  identificador**: el legajo sale de `usuario.docente` de la cuenta autenticada, así que no existe
  un parámetro que cambiar para alcanzar el perfil de otro docente. Es la misma decisión de D60
  para el alumno.
- **Contrato de dos campos:** `PerfilDocenteUpdate` es `extra="forbid"` con `email` y `telefono`.
  Nombre, apellido, DNI y CUIL no están declarados, así que un cuerpo que los intente mandar es un
  `422` y nunca llega al servicio. El teléfono reutiliza `TelefonoOpcional`, que se mueve de
  `schemas/alumno.py` a `schemas/validators.py` para compartirlo con la HU 43.
- **Unicidad y transacción:** el email se valida con `ensure_email_available` (M1) excluyendo la
  propia fila del docente y la propia cuenta, de modo que conservar el email actual no es un
  duplicado. `docente.email`, `docente.telefono` y `usuario.email` se escriben y confirman en una
  sola transacción, con el patrón de D52; un `IntegrityError` por `uq_docente_email` o
  `uq_usuario_email` se traduce al mismo `409` del chequeo previo. Después del cambio, el login usa
  el email nuevo y el anterior deja de resolver la cuenta mientras no exista otra cuenta legítima
  con él.
- **Contraseña sin rutas nuevas:** la tarjeta `Seguridad` del perfil reutiliza
  `SessionContext.changePassword` y `POST /auth/change-password`; la confirmación se valida en el
  formulario y el backend sigue verificando la actual y guardando solo el hash. El cambio
  obligatorio del primer ingreso (HU 66, D45) no se modifica y `ChangePasswordPage` sigue siendo su
  pantalla.
- **Perfil con datos reales:** la respuesta trae nombre, apellido, DNI, CUIL, email, teléfono y las
  comisiones asignadas. `Especialidad` y `Sede de referencia` salen de la pantalla porque el padrón
  no tiene esas columnas; el estado de la comisión se deriva de `activo` (M2) y no se inventa.
  `SessionContext.updateSession` refleja el email guardado en la sesión en memoria, sin una segunda
  llamada a `GET /auth/me`; al recargar, la sesión se relee de la base.
- **Dónde:** `backend/app/api/docente.py`, `backend/app/schemas/docente.py`,
  `backend/app/services/docente.py`, `backend/app/api/router.py`,
  `backend/app/schemas/validators.py`, `backend/app/schemas/alumno.py`,
  `backend/app/tests/test_docente_perfil.py`, `frontend/src/docente/TeacherProfilePage.jsx`,
  `frontend/src/auth/SessionContext.jsx`, `frontend/src/services/dataService.js`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/services/mockDataSource.js` y sus
  pruebas. Sin migración: las columnas ya existían.

## Período de cursada de una comisión (change `hu-49-periodo-cursada-comision`)

### D64 — La comisión declara su período, la cantidad de clases se deriva y el panel del alumno se corta en el fin

- **Fecha:** 2026-10-31
- **Autor:** PonceMateo
- **Decisión:** `comision` suma `fecha_fin` nula y `fecha_inicio` deja de ser una columna muda: las dos
  se editan y se leen por la API y son **obligatorias en el alta y en la edición**, aunque la columna
  admita nulos para que las comisiones heredadas se puedan leer. El CHECK
  `ck_comision_periodo_coherente` —`fecha_fin IS NULL OR (fecha_inicio IS NOT NULL AND
  fecha_fin >= fecha_inicio)`— permite el legado con fecha de inicio sola y prohíbe un fin sin inicio
  o anterior. La cantidad total de clases es **derivada** con
  `clases_del_periodo(inicio, fin, horarios)`, que cuenta los días del rango con sus dos extremos
  incluidos que caen en un día de cursada; viaja como `cantidad_clases` en `ComisionOut` y no se
  persiste, igual que `vacantes` (D10) y `codigo` (D34). Los dos rechazos del período se lanzan desde
  el servicio como `PeriodoInvalido` y la ruta los traduce a `422` con `detail` de texto. Los
  próximos encuentros del panel del alumno se cortan en `fecha_fin`, y una cursada terminada no
  informa encuentros.
- **Por qué:** el sistema no conocía el calendario de la comisión y sin eso la H/U 50 no puede
  prorratear el arancel de un alta tardía. La cuenta de clases vive en el modelo —como
  `resumen_de_horarios`— para que la validación del período, la respuesta y el prorrateo usen la
  misma función y no haya dos lugares que cuenten distinto. La validación cruzada va en el servicio y
  no en Pydantic porque el `422` de un validador viaja como arreglo y el frontend solo muestra
  `detail` cuando es texto: el administrador leería «La API respondió 422».
- **Alternativas descartadas:** `fecha_fin` con `NOT NULL` y backfill (obligaría a inventar el
  calendario de cada comisión existente, justo lo que D60 evitó, y arriesga el deploy); una tabla
  `comision_periodo` aparte (una relación 1:1 sin atributos propios no se modela con tabla);
  persistir `cantidad_clases` (se desincroniza apenas se editan horarios o período); y dejar los
  encuentros sin tope (una cursada terminada seguiría mostrando clases futuras).
- **Fuera de alcance:** el prorrateo y el aviso de «no se pudo prorratear» en la inscripción (H/U 50
  y 51), el recálculo de importes ya calculados al editar el período, y el calendario de feriados y
  suspensiones, que el conteo no contempla.
- **Dónde:** `backend/app/models/catalogo.py`, `backend/alembic/versions/0006_comision_periodo.py`,
  `backend/app/schemas/catalogo.py`, `backend/app/services/catalogo.py`,
  `backend/app/api/catalogo.py`, `backend/app/services/alumno.py`,
  `backend/app/schemas/alumno.py`, `frontend/src/admin/CoursesPage.jsx`,
  `frontend/src/mocks/comisiones.js`, `frontend/src/services/mockDataSource.js`,
  `frontend/src/alumno/CourseDetailPage.jsx`.

---

## Búsqueda del catálogo de cursos y comisiones (change `hu-67-68-buscar-curso-comision`)

### D65 — La búsqueda del catálogo se resuelve en el cliente, por prefijo de palabra y con normalización en JavaScript

- **Fecha:** 2026-11-01
- **Autor:** Mateo Ponce
- **Decisión:** los buscadores de las vistas de cursos y comisiones se habilitan y filtran en el cliente sobre los datos ya cargados. La coincidencia para nombre y descripción es por **prefijo de palabra**, normalizada con `normalizeWords` (sin tildes, en mayúscula), sin distinguir mayúsculas ni acentos. El código del curso se busca por **subcadena** (contains) sobre el código normalizado, para que «001» o «1» encuentren «CUR001». Comisiones filtran por código, docente o horario dentro del curso abierto, por prefijo de palabra. Una consulta vacía restaura el contenido completo y una sin coincidencias muestra `No se encontraron cursos` / `No se encontraron comisiones`. Los resultados se reordenan por relevancia de la coincidencia, con desempate por `id`.
- **Por qué:** el catálogo es acotado (≈10 comisiones, pocos cursos) y `CoursesPage` ya carga todo, así que no hace falta endpoint ni migración. Se mantiene el criterio de la H/U 10 (D48) sin moverlo al servidor; si el volumen crece, la búsqueda se puede mover a `?q=` sin cambiar la UI.
- **Dónde:** `frontend/src/admin/CoursesPage.jsx`, `frontend/src/domain/normalize.js`, `frontend/src/admin/CoursesPage.test.jsx`.

### D66 — La carga de nómina corporativa crea el contrato formal y sus inscripciones en una transacción

- **Fecha:** 2026-11-02
- **Autor:** Agustin Torres
- **Decisión:** la HU 19 expone `POST /empresas/{empresa_id}/nomina`. El cuerpo identifica la comisión
  y contiene la lista completa de empleados, limitada a becado parcial o total. El servicio crea un
  contrato `CURSO_FORMAL`, reutiliza alumnos por `documento_norm`, crea los que no existen y guarda
  cada `NominaEmpleado` junto con su `Inscripcion` en una única transacción. La comisión se bloquea
  durante el cálculo de vacantes y una nómina que no entra se rechaza completa. Una charla no puede
  usar este endpoint.
- **Por qué:** la nómina pertenece al contrato y no directamente a la empresa; crear el contrato en
  la misma operación evita una relación incompleta y permite que la aceptación de la HU 19 sea
  atómica. Reutilizar `documento_norm` conserva la identidad del padrón y la restricción única de
  inscripción evita duplicados.
- **Dónde:** `backend/app/schemas/nomina.py`, `backend/app/services/nomina.py`,
  `backend/app/api/empresas.py`, `frontend/src/admin/StudentsPage.jsx` y sus fuentes de datos.

---

## Categoría arancelaria por inscripción (change `hu-64-categoria-por-inscripcion`)

### D68 — El padrón no expone datos de inscripción y el detalle del alumno es el único contrato

- **Fecha:** 2026-11-02
- **Autor:** Mateo Ponce
- **Decisión:** `GET /alumnos` devuelve solo los datos del alumno: deja de informar
  `inscripcion_id`, `comision`, `categoria`, `porcentaje_beca` y `acceso`, y el listado ya no deriva
  habilitación. El detalle `GET /alumnos/{id}` es el único contrato que expone las inscripciones con
  comisión, categoría, porcentaje, empresa y acceso derivado, y se declara **después** de
  `/alumnos/reactivable` para que el path param no se coma esa ruta. `POST /inscripciones` acepta
  `porcentaje_beca` y `empresa_id` con las mismas reglas que el `PATCH`, a través de una validación
  compartida en `app/services/inscripciones.py`.
- **Por qué:** la categoría se define por inscripción desde la HU 15, pero el padrón armaba un
  resumen por alumno tomando su primera inscripción y lo mostraba como si fuera única. Con una
  inscripción corporativa y otra particular, la tabla afirmaba una categoría que no pertenecía a la
  fila y el estado de habilitación de una cursada tapaba el de la otra. Un solo detalle deja que la
  ficha de la HU 61 lo extienda en lugar de duplicar contratos.
- **Consecuencias:** el forzado de habilitación por inscripción queda **fuera de alcance** de este
  change: `POST /habilitaciones/override` no existe y la acción sigue operando contra el alumno. Su
  endpoint y su regla por sección son la H/U 30, en `Ready`. El arancel no se persiste en la
  inscripción; el saldo se deriva con el arancel actual (HU 61).
- **Dónde:** `backend/app/api/alumnos.py`, `backend/app/services/alumnos.py`,
  `backend/app/schemas/alumnos.py`, `backend/app/api/inscripciones.py`,
  `backend/app/services/inscripciones.py`, `backend/app/schemas/inscripciones.py`,
  `frontend/src/admin/StudentsPage.jsx`, `frontend/src/admin/AccessPage.jsx`,
  `frontend/src/admin/CoursesPage.jsx`, `frontend/src/admin/PaymentsPage.jsx`,
  `frontend/src/services/`.

---

## Ficha del alumno en modal e importes por inscripción (change `hu-61-ficha-alumno-modal`)

### D69 — Una sola regla de dinero para el estado y para el saldo, contra el arancel actual

- **Fecha:** 2026-11-02
- **Autor:** Mateo Ponce
- **Decisión:** se extrae `derivar_montos(session, inscripcion)` en
  `backend/app/services/habilitacion.py` —arancel, requerido, acreditado y observado— y
  `derivar_estado` decide contra ese mismo requerido. El requerido se cuantiza a centavos con
  `ROUND_HALF_UP` antes de compararlo con lo acreditado y de calcular el saldo. El detalle
  `GET /alumnos/{id}` suma por inscripción `arancel`, `monto_requerido`, `total_pagado`,
  `total_observado` y `saldo_pendiente`. El saldo nunca es negativo y es nulo en corporativo; en
  beca total, requerido y saldo son cero.
- **Por qué:** la pantalla muestra `$0,00` con dos decimales. Si el estado comparaba fracciones y el
  saldo se calculaba aparte, un arancel con centavos y una beca de dos decimales podían dejar un
  saldo de fracciones que se leía como cero mientras el acceso seguía bloqueado. Escribir el
  criterio de beca y de cobros observados dos veces garantizaba que divergieran.
- **Consecuencias:** el saldo se deriva con el arancel **actual** de la comisión: no hay precio
  guardado en la inscripción, así que editar el arancel de la comisión cambia el saldo de todas sus
  inscripciones. Lo observado no descuenta y se informa aparte. La habilitación solo se deriva para
  inscripciones `ACTIVA`; una `COMPLETADA` muestra su estado de inscripción y conserva sus importes.
- **Dónde:** `backend/app/services/habilitacion.py`, `backend/app/services/alumnos.py`,
  `backend/app/schemas/alumnos.py`, `frontend/src/admin/StudentsPage.jsx`,
  `frontend/src/components/ui/Table.jsx`, `frontend/src/services/`.

---

## Ficha del alumno — tooltip y observados (change `hu-61-ficha-alumno-modal`)

### D73 — StatusIndicator perdió la causa visible al generalizar el cambio de FichaAlumnoModal

- **Fecha:** 2026-11-02
- **Autor:** Mateo Ponce
- **Decisión:** `StatusIndicator` debe seguir mostrando `causa` debajo del badge cuando está `BLOQUEADO`; solo `FichaAlumnoModal` la oculta porque usa `Tooltip` (D71). El componente recupera el texto y recibe un prop opcional `mostrarCausa` (default `true`) para que la ficha lo desactive sin afectar otras pantallas.
- **Por qué:** el cambio anterior quitó el `<span>` de causa en `StatusIndicator` para cumplir con el rediseño de la ficha, pero `AccessPage` y `CommissionDetailPage` dependen de que la causa aparezca directamente (tests `comprobante ilegible`, `debe saldo`). No es un cambio de contrato de datos ni de pantalla fuera de la ficha.
- **Consecuencias:** `StatusIndicator` vuelve a mostrar la causa; `FichaAlumnoModal` pasa `mostrarCausa={false}` cuando está bloqueado para que solo quede el badge + tooltip.
- **Dónde:** `frontend/src/components/ui/StatusIndicator.jsx`, `frontend/src/admin/FichaAlumnoModal.jsx`, `docs/decisions.md`.

- **Fecha:** 2026-11-02
- **Autor:** Mateo Ponce
- **Decisión:** el indicador de comprobantes observados usa un componente `Tooltip` compartido con
  portal (`createPortal`) sobre `document.body`, `position: fixed`, `pointer-events: none` en el
  cuerpo y `pointer-events: auto` en el botón, con cierre por `blur`, `Escape` y `mouseleave`, y
  un `aria-describedby` al botón. No hay componente de tooltip existente en `components/ui`; se
  crea `components/ui/Tooltip.jsx` y se reutiliza en el indicador de observados y en el de bloqueado.
- **Por qué:** el tooltip anterior estaba `absolute` dentro del `dl` del modal; al aparecer al
  borde inferior del contenido activaba el scrollbar (`overflow-y-auto`), el botón se desplazaba,
  se perdía `hover`, el tooltip desaparecía, el scrollbar se ocultaba, el botón volvía y el ciclo
  se repetía. Un portal fija la posición al viewport y no participa del layout del modal.
- **Consecuencias:** el tooltip puede tapar contenido de la ventana o quedar cortado por el borde
  del viewport; se limita con `max-w-xs`, `flip` por JS simple y se muestra siempre a la derecha
  del botón. El `Escape` cierra primero el desplegable (D70) y luego el tooltip; con el tooltip
  abierto y otro modal encima, `Escape` cierra el tooltip sin tocar el modal de atrás.
- **Dónde:** `frontend/src/components/ui/Tooltip.jsx`, `frontend/src/admin/FichaAlumnoModal.jsx`.

### D70 — La suite del frontend tiene un tope de 15 s por test

- **Fecha:** 2026-11-02
- **Autor:** Mateo Ponce
- **Decisión:** `frontend/vite.config.js` fija `testTimeout: 15000`. El tope por omisión de Vitest
  es de 5 s.
- **Por qué:** los tests de pantalla usan `userEvent` y tardan entre uno y dos segundos cada uno.
  Con la suite completa corriendo en paralelo —37 archivos— varios se pasaban de 5 s y fallaban
  por tiempo sin que hubiera nada roto: pasaban al correrlos solos y fallaban de forma
  intermitente en la suite. Un tope más alto no esconde una falla, porque el test sigue fallando si
  la lógica se cuelga.
- **Consecuencias:** la suite tarda lo mismo; deja de reportar fallas que no existen. Si algún día
  un test tarda más de 15 s, conviene mirar por qué antes de subir el número otra vez.
- **Dónde:** `frontend/vite.config.js`.

### D71 — El saldo de la ficha se muestra, no se calcula; el click afuera es opt-in

- **Fecha:** 2026-11-02
- **Autor:** Mateo Ponce
- **Decisión:** la ficha del alumno muestra `monto_requerido`, `total_pagado`,
  `total_observado` y `saldo_pendiente` **tal como los devuelve `derivar_montos`**; el frontend no
  recalcula ninguno. «Arancel a abonar» es `monto_requerido` —`$0` en beca total, `—` en
  corporativo—; «Saldo pendiente» es `saldo_pendiente` —«Exento» en beca total, «A cargo de la
  empresa» en corporativo— y el indicador de comprobantes observados aparece solo cuando
  `total_observado > 0`. El `Modal` compartido gana la prop `cerrarAlClickAfuera`, con `false` por
  omisión, y la ficha la activa: el click cierra solo si `mousedown` y `mouseup` ocurrieron sobre
  el fondo y solo responde el modal de arriba de la pila.
- **Por qué:** el saldo y el estado de habilitación salen del mismo requerido cuantizado (D68). Si
  la ficha volviera a sumar cobranzas por su cuenta, la pantalla podría mostrar `$0` al lado de un
  acceso bloqueado. El click afuera, en cambio, no puede ser el comportamiento de todos los
  modales: el prototipo ya perdió altas por un click accidental en el fondo y los formularios
  conservan ese comportamiento a propósito.
- **Consecuencias:** una cobranza observada no baja el saldo y se informa aparte; el total pagado de
  una inscripción corporativa suma solo lo imputado a esa inscripción, nunca lo imputado a la
  empresa. Con el desplegable de comisiones abierto, `Escape` y el click afuera cierran primero el
  desplegable.
- **Dónde:** `frontend/src/admin/FichaAlumnoModal.jsx`, `frontend/src/admin/StudentsPage.jsx`,
  `frontend/src/components/ui/Modal.jsx`, `frontend/src/components/ui/Table.jsx`,
  `frontend/src/components/ui/Select.jsx`.
## Comprobante de pago enviado por el alumno (change `hu-52-enviar-comprobante-alumno`)

### D67 — El comprobante del alumno es una entidad independiente, con storage privado y revisión de Secretaría

- **Fecha:** 2026-11-02
- **Autor:** Santiago Torrens
- **Decisión — entidad:** el envío se guarda en `comprobante_alumno`, no en `cobranza`. Registra
  alumno autenticado, inscripción a imputar, fecha del pago, importe, medio, titular opcional,
  solicitud de Factura A, CUIT cuando corresponde, clave del archivo, estado y fecha/hora del
  envío. No tiene FK a `cobranza` y no crea pagador ni imputación: enviar un comprobante **no
  acredita el pago** ni altera saldos, habilitación o estado de la inscripción. `D12` y el enum
  `EstadoCobranza` quedan intactos.
- **Decisión — estados:** `EstadoComprobanteAlumno` tiene `PENDIENTE_CARGA` (técnico, mientras se
  sube el archivo) y `PENDIENTE_REVISION` (estado inicial visible, una vez verificado el
  contenido). No se agregan `ACEPTADO`/`RECHAZADO`: la aceptación definitiva pertenece al flujo
  de revisión de cobranzas de las HU 21 y 22 y se implementará como una migración aditiva.
- **Decisión — titular opcional:** `titular` nulo significa **no identificado** y no se completa
  con el nombre del alumno. El comprobante puede haberlo pagado un familiar o una empresa, y
  asumir lo contrario inventaría un dato. Es distinto de `TITULAR_SIN_IDENTIFICAR` de la cobranza
  manual, donde la tabla necesita un texto para mostrar.
- **Decisión — CUIT:** solo se acepta con Factura A, se valida con la misma regla de dígito
  verificador del padrón (`EXPRESION_CUIT_VALIDO`, ahora pública en `app/models/inscripciones.py`)
  y se guarda normalizado en `cuit_norm`. Sin Factura A un CUIT presente es un `422`.
- **Decisión — almacenamiento en dos pasos:** `POST /alumno/comprobantes` valida los metadatos y
  devuelve el destino; el navegador sube el archivo (al backend en desarrollo, a una URL firmada
  en producción); `POST .../confirmar` lee el objeto, valida tamaño y contenido real (cabecera y
  cierre de PDF/JPG/PNG, no la extensión ni el `Content-Type`) y recién ahí marca
  `PENDIENTE_REVISION`. Motivo: el límite de 4,5 MB por request de las Vercel Functions no admite
  los 5 MB permitidos. Si la verificación o el duplicado fallan, se borran el objeto y la fila
  técnica; si el storage no responde, el comprobante queda en carga y la respuesta es `503`.
- **Decisión — storage:** `app/core/storage.py` define `AlmacenamientoLocal` (volumen Docker
  `comprobantes_data`, fuera de `/app` y sin servido estático) y `AlmacenamientoSupabase` (API de
  Storage con service role: firma subida y descarga, borra). Las claves las genera el servidor
  (`alumno/{alumno_id}/{uuid}`) y el nombre del usuario es solo etiqueta de descarga, así que no
  hay traversal posible. En producción `STORAGE_BACKEND=local` y la falta de configuración se
  rechazan con `503`; no hay fallback insegura.
- **Decisión — permisos:** el alumno solo ve y descarga lo suyo, resuelto desde `usuario.alumno_id`
  (D60). Secretaría (`ADMIN`) lista los pendientes y descarga cualquier adjunto; otro alumno
  recibe `404` y sin sesión `401`. La descarga usa el endpoint autenticado o una URL firmada de
  vida corta; no se publican URLs permanentes ni se registran binarios o URLs privadas en logs.
- **Decisión — frontend:** «Mis Pagos» reemplaza el formulario de ejemplo por el envío real
  (validación previa, nombre y tamaño del archivo, estado de carga, botón deshabilitado y aviso de
  que queda pendiente) y agrega la lista de comprobantes enviados. Cobranzas muestra una bandeja
  de pendientes reutilizando `Card`/`Table`, sin botones de acreditación.
- **Por qué:** el comprobante llegaba por WhatsApp y no quedaba trazabilidad. Separar el envío del
  hecho contable permite registrar la declaración sin tocar la habilitación, y reutilizar la
  revisión de cobranzas cuando Secretaría decida acreditar.
- **Límite conocido:** si el alumno sube el archivo y abandona antes de confirmar, queda una fila
  `PENDIENTE_CARGA` y su objeto. Se limpian por antigüedad cuando exista una tarea de
  mantenimiento; el registro no se muestra ni cuenta como pendiente.
- **Dónde:** `backend/app/models/comprobantes.py`, `backend/app/models/enums.py`,
  `backend/alembic/versions/0007_comprobante_alumno.py`, `backend/app/core/storage.py`,
  `backend/app/core/config.py`, `backend/app/schemas/comprobantes.py`,
  `backend/app/services/comprobantes.py`, `backend/app/api/comprobantes.py`,
  `backend/app/api/router.py`, `backend/app/schemas/alumno.py`,
  `backend/app/services/alumno.py`, `docker-compose.yml`, `.env.example`, `README.md`,
  `frontend/src/alumno/StudentPaymentsPage.jsx`, `frontend/src/admin/ComprobantesAlumnoCard.jsx`,
  `frontend/src/admin/PaymentsPage.jsx`, `frontend/src/domain/enums.js`,
  `frontend/src/domain/validacion.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/dataService.js`, `frontend/src/services/mockDataSource.js`.

### D68 — La resolución del comprobante reutiliza la cobranza, con lock y trazabilidad en la misma fila

- **Fecha:** 2026-11-02
- **Autor:** Santiago Torrens
- **Decisión — aceptación reutiliza la cobranza:** `POST /comprobantes/{id}/aceptar` crea la
  cobranza `ACREDITADO` con la misma lógica de la HU 21 y 23. Para que el alta, la imputación, el
  cambio de estado del comprobante y la auditoría caigan en una sola transacción, se extrajo
  `cobranzas.construir_cobranza` (sin confirmar) y `crear_cobranza` pasó a envolverla. No se
  duplica ningún servicio ni se altera ningún pago existente. La habilitación no se escribe: se
  deriva de la cobranza acreditada con la regla de la HU #27 (D9).
- **Decisión — estados y campos:** `EstadoComprobanteAlumno` suma `ACEPTADO`, `OBSERVADO` y
  `RECHAZADO`. `comprobante_alumno` guarda `cobranza_id` (FK única), `revisado_por`,
  `revisado_at`, `motivo` y `comprobante_origen_id` (FK única) en la migración aditiva
  `0008_revision_comprobantes`. Los estados de la HU 52 se conservan.
- **Decisión — una sola cobranza:** la aceptación bloquea la fila con `SELECT ... FOR UPDATE` y
  vuelve a comprobar el estado, igual que la HU 23. La segunda resolución recibe `409` y no
  sobrescribe al primer administrador. La restricción única de `cobranza_id` refuerza la garantía
  en PostgreSQL y un CHECK exige cobranza si y solo si el estado es `ACEPTADO`.
- **Decisión — causa obligatoria:** observar o rechazar exige un motivo con contenido. Se valida
  en el contrato (`422`) y con un CHECK que usa `~ '[^[:space:]]'`, así una causa de solo espacios
  o tabuladores también es inválida (misma regla que D28 para la cobranza).
- **Decisión — reenvío:** un comprobante observado se reenvía creando una fila nueva
  `PENDIENTE_REVISION` con los datos copiados del original y `comprobante_origen_id`. El original
  conserva su motivo y su archivo. La unicidad de `comprobante_origen_id` impide dos reenvíos del
  mismo comprobante y las validaciones y el storage son los de la HU 52. El panel del alumno deja
  de ofrecer el reenvío cuando ya existe uno para ese comprobante.
- **Decisión — orden y filtros:** la bandeja administrativa ordena por `enviado_at` (recepción),
  pendientes primero y del más viejo al más nuevo; los resueltos quedan después y se alcanzan por
  `?estado=`. No se usa la fecha declarada del pago para ordenar.
- **Decisión — permisos:** listado, detalle y resolución exigen `ADMIN` (`401` sin sesión, `403`
  con otro rol). El adjunto se resuelve con la sesión o una URL firmada temporal, también para
  comprobantes resueltos; el alumno sigue viendo solo lo suyo.
- **Por qué:** el comprobante no podía acreditarse sin cargar una cobranza a mano y sin vínculo
  con el archivo recibido. Resolverlo en la misma fila deja trazabilidad comprobante → cobranza →
  imputación, y el reenvío conserva el historial en lugar de pisarlo.
- **Límite conocido:** el reenvío copia los datos del pago y no permite corregirlos; si el cliente
  necesita editar importe o fecha al reenviar, se agrega un contrato explícito.
- **Dónde:** `backend/app/models/comprobantes.py`, `backend/app/models/enums.py`,
  `backend/alembic/versions/0008_revision_comprobantes.py`,
  `backend/app/schemas/comprobantes.py`, `backend/app/services/comprobantes.py`,
  `backend/app/services/cobranzas.py`, `backend/app/api/comprobantes.py`,
  `backend/app/tests/test_comprobantes_revision_api.py`, `backend/app/tests/test_migration.py`,
  `frontend/src/admin/ComprobantesAlumnoCard.jsx`,
  `frontend/src/alumno/StudentPaymentsPage.jsx`, `frontend/src/domain/enums.js`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/mockDataSource.js`.

### D74 — La comisión abre su gestión de inscriptos y la baja es lógica, con lock y auditoría

- **Contexto:** las HU 14, 15 y 64 dejaron el alta de inscripción y la categoría arancelaria, pero
  no había forma de ver los inscriptos de una comisión desde su fila ni de dar de baja una
  inscripción. El estado `BAJA` ya existía en `EstadoInscripcion` y el cupo ya se derivaba de las
  inscripciones `ACTIVA` (D10).
- **Decisión — listado:** `GET /inscripciones?comision_id=` (solo `ADMIN`) devuelve la comisión, su
  cupo, los inscriptos activos, las vacantes y **todas** las inscripciones, con el alumno, su DNI,
  la categoría y el estado de habilitación derivado con `habilitacion.derivar_estado` (D9). Las
  bajas viajan con su estado y sin `acceso`: una baja no tiene bloqueo que derivar. No se agrega una
  entidad ni una consulta por fila.
- **Decisión — alta desde la comisión:** se reutiliza `POST /inscripciones` con el `comision_id`
  explícito; el campo bloqueado es una restricción de interfaz y la autoridad sigue siendo el
  backend. El alta toma la fila de la comisión con `SELECT ... FOR UPDATE` para que la cuenta de
  cupo y el `INSERT` no se cuelen entre dos peticiones simultáneas; el índice único
  `uq_inscripcion_alumno_comision` sigue cubriendo el duplicado.
- **Decisión — baja lógica:** `POST /inscripciones/{id}/baja` con `{comision_id}`. Bloquea la
  inscripción con `SELECT ... FOR UPDATE`, exige que pertenezca a esa comisión (`404`) y que esté
  `ACTIVA` (`409`), cambia el estado a `BAJA`, escribe `audit_log` (`accion =
  "inscripcion.baja"`) y confirma en una sola transacción. La fila, el alumno y sus cobranzas,
  imputaciones y comprobantes se conservan; la vacante se libera sola porque el cupo se deriva (D10).
  No se implementa rehabilitación ni reinscripción: queda fuera del alcance de la HU 60.
- **Decisión — una sola pantalla de gestión:** la fila de la comisión navega a
  `/admin/cursos/:codigo/comisiones/:comisionId` y `Editar` sigue siendo un control independiente
  (la tabla ya ignora los clicks sobre botones). El modal de inscripción y el de categoría se
  extrajeron a `InscripcionModal` y `CategoriaInscripcionModal` para que las pantallas existentes y
  la nueva compartan las mismas reglas.
- **Por qué:** la secretaría no podía ver quién cursa una comisión sin recorrer el padrón general y
  no existía una baja que conservara el historial. Reutilizar el alta, el `PATCH` y la derivación de
  habilitación evita una segunda versión de cada regla.
- **Sin migración Alembic:** el esquema ya soporta el listado y la baja; no se agregan columnas.
- **Dónde:** `backend/app/schemas/inscripciones.py`, `backend/app/services/inscripciones.py`,
  `backend/app/api/inscripciones.py`, `backend/app/tests/test_gestion_inscriptos_comision.py`,
  `frontend/src/App.jsx`, `frontend/src/admin/CoursesPage.jsx`,
  `frontend/src/admin/CommissionEnrollmentsPage.jsx`, `frontend/src/admin/InscripcionModal.jsx`,
  `frontend/src/admin/CategoriaInscripcionModal.jsx`, `frontend/src/admin/StudentsPage.jsx`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`,
  `frontend/src/services/mockDataSource.js`,
  `frontend/src/admin/CommissionEnrollmentsPage.test.jsx`.

### D75 — El estado de la comisión se deriva de `fecha_fin`, sin columna ni job

- **Fecha:** 2026-11-03
- **Autor:** Mateo Ponce
- **Contexto:** la H/U 70 necesita distinguir comisiones vigentes de terminadas para bloquear
  inscripciones y mostrarlas en Administración y en la vista del docente. Hasta hoy el modelo solo
  tenía `activo`, que es la baja lógica, y ninguna columna de estado de comisión (D10 deja el cupo
  derivado por el mismo motivo).
- **Decisión:** el estado `Vigente`/`Finalizada` se calcula en una única función del dominio,
  comparando `fecha_fin` con el día corriente en `America/Argentina/Buenos_Aires`. `fecha_fin` hoy o
  posterior deja `Vigente`; anterior deja `Finalizada`; una comisión heredada sin `fecha_fin` queda
  `Vigente` para no bloquear altas sobre datos incompletos. Se expone como `Comision.estado` y en
  `ComisionOut`; no se persiste.
- **Por qué:** una columna o un cron se desincronizan en la ventana entre el cambio de día y la
  corrida. Una sola función evita que Administración, el docente, inscripciones y nómina digan cosas
  distintas.
- **Dónde:** `backend/app/models/catalogo.py`, `backend/app/models/enums.py`,
  `backend/app/schemas/catalogo.py`, `backend/app/services/inscripciones.py`,
  `backend/app/services/nomina.py`, `backend/app/services/docente.py`.

### D76 — La reactivación de una comisión es editar su `fecha_fin`

- **Fecha:** 2026-11-03
- **Autor:** Mateo Ponce
- **Contexto:** la H/U 70 pide que una comisión finalizada vuelva a estar vigente y que se vuelva a
  chequear el solapamiento del docente.
- **Decisión:** no se agrega endpoint ni acción de reactivación. Editar `fecha_fin` a hoy o a una
  fecha futura cambia el estado derivado y la edición ya ejecuta el chequeo de solapamiento con el
  período nuevo; un cruce responde `409` y conserva el período anterior.
- **Por qué:** la regla ya existe en la edición de comisión; un camino nuevo sería una segunda forma
  de hacer lo mismo y otra puerta que mantener.
- **Dónde:** `backend/app/services/catalogo.py`, `backend/app/api/catalogo.py`.

### D77 — `inscripcion.importe_arancel` guarda el prorrateado sin descuento de beca

- **Fecha:** 2026-11-03
- **Autor:** Mateo Ponce
- **Contexto:** la H/U 50 hizo que el alta guardara el importe final ya descontado, y
  `habilitacion.derivar_montos` lo usa como monto requerido cuando no es nulo. Cambiar la categoría
  después del alta deja el importe viejo y la beca no se aplica (issue #111).
- **Decisión:** `importe_arancel` pasa a guardar el importe **base** prorrateado por clases
  restantes, sin el descuento de beca. El descuento se aplica siempre al derivar el monto requerido,
  sobre ese base, y se redondea a centavos. La migración `0010` des-aplica el descuento de las filas
  `BECADO_PARCIAL` existentes con la fórmula inversa; el desvío máximo del backfill es un centavo.
- **Por qué:** el monto requerido queda como una función pura de `(base, categoría, porcentaje)`.
  Cambiar la categoría no necesita reconstruir el base ni re-prorratear, y el importe histórico de
  la cursada se conserva.
- **Dónde:** `backend/app/services/inscripciones.py`, `backend/app/services/habilitacion.py`,
  `backend/alembic/versions/0010_inscripcion_importe_base.py`,
  `frontend/src/services/mockDataSource.js`.


### D78 — El forzado de habilitación se administra por inscripción desde la ficha

- **Fecha:** 2026-11-03
- **Autor:** Santiago Torrens
- **Contexto:** la pantalla `Habilitación de Accesos` llamaba a
  `/habilitaciones/override/{alumnoId}`, un endpoint que nunca existió, y el modelo real
  (`OverrideHabilitacion`) relaciona el forzado con una **inscripción**. El equipo acordó retirar la
  pantalla independiente y forzar desde `Ver ficha`, donde la categoría y el estado ya se leen por
  inscripción.
- **Decisión:** se elimina la sección `Habilitación de Accesos`, su ítem del menú y la ruta
  `/admin/habilitacion` (responde la 404 existente). El forzado se expone en
  `POST /inscripciones/{id}/habilitacion` y `DELETE /inscripciones/{id}/habilitacion`, con el
  administrador tomado de la sesión. El alcance es la inscripción y solo aplica a inscripciones
  `ACTIVA`; el estado forzado debe ser el contrario al automático y el motivo es obligatorio. La
  operación bloquea la fila con `SELECT ... FOR UPDATE`, igual que la baja de la HU 60, para que dos
  pedidos no dejen dos forzados vigentes. Quitar el forzado desactiva la fila, conserva el
  historial, registra `habilitacion.forzado.quitado` en `AuditLog` y vuelve a derivar el estado con
  la regla automática. El detalle del alumno informa `estado_automatico` y `motivo` para que el
  modal pueda ofrecer el estado contrario y mostrar el forzado vigente.
- **Por qué:** no hace falta migración (`override_habilitacion` ya tiene estado, motivo, usuario,
  fecha y vigencia) y el bloqueo transaccional evita duplicados sin agregar un índice parcial. Se
  reutiliza `derivar_estado` como única lectura, así el forzado prevalece también en la ficha, el
  listado de la comisión, el autoservicio del alumno y el acceso a las clases.
- **Dónde:** `backend/app/services/habilitacion.py`, `backend/app/services/alumnos.py`,
  `backend/app/schemas/alumnos.py`, `backend/app/schemas/inscripciones.py`,
  `backend/app/api/inscripciones.py`, `frontend/src/App.jsx`,
  `frontend/src/admin/navegacion.js`, `frontend/src/admin/FichaAlumnoModal.jsx`,
  `frontend/src/admin/HabilitacionInscripcionModal.jsx`,
  `frontend/src/admin/StudentsPage.jsx`, `frontend/src/services/dataService.js`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/services/mockDataSource.js`.

### D79 — El tablero de Administración pide un solo agregado

- **Fecha:** 2026-11-04
- **Autor:** Mateo Ponce
- **Contexto:** la H/U 55 necesita cuatro indicadores, una serie de cobros, ocupación, comprobantes
  recientes y agenda de todas las comisiones. Calcularlo en la pantalla exigiría cinco lecturas y
  agregados en el navegador, que el spec de `admin-shell` prohíbe.
- **Decisión:** `GET /admin/dashboard` devuelve todo en una respuesta, con rol `ADMIN`. La pantalla
  no cuenta ni suma nada: muestra los valores del servidor, incluidos `0` reales y `null` cuando no
  hay comisiones vigentes.
- **Por qué:** los números de una tarjeta y de una alerta no pueden contradecirse si salen de la
  misma transacción de lectura. El endpoint es aditivo: no cambia contratos existentes.
- **Dónde:** `backend/app/services/dashboard.py`, `backend/app/schemas/dashboard.py`,
  `backend/app/api/dashboard.py`, `frontend/src/admin/DashboardPage.jsx`,
  `frontend/src/services/dataService.js`, `frontend/src/services/apiDataSource.js`.

### D80 — La agenda es una regla compartida por los tres roles

- **Fecha:** 2026-11-04
- **Autor:** Mateo Ponce
- **Contexto:** el detalle del alumno y la próxima clase del docente ya derivaban encuentros de
  `comision_horario`, cada uno con su propia implementación. El tablero del administrador necesita
  la misma regla sobre todas las comisiones.
- **Decisión:** `services/agenda.py` concentra el cálculo. La agenda empieza hoy, termina en
  `fecha_fin` o en la ventana de siete días, no muestra fechas pasadas, no conoce feriados y ordena
  por fecha y hora. El alumno ve cuatro por cursada, el docente cuatro por comisión y el
  administrador ocho en total. Los temas se leen en una sola consulta por lote.
- **Por qué:** tres implementaciones de "próxima clase" terminan mostrando fechas distintas para el
  mismo horario. La regla por fecha —no por hora— es la que ya usaban los dos tableros existentes.
- **Dónde:** `backend/app/services/agenda.py`, `backend/app/services/alumno.py`,
  `backend/app/services/docente.py`, `backend/app/services/dashboard.py`,
  `backend/app/schemas/docente.py`.

### D81 — El gráfico del tablero usa fechas de pago, no de inscripción

- **Fecha:** 2026-11-04
- **Autor:** Mateo Ponce
- **Contexto:** el Figma muestra una sección `La academia en números`, pero `inscripcion` no tiene
  `created_at` y no hay forma de reconstruir altas históricas.
- **Decisión:** la serie es el importe de cobranzas `ACREDITADO` por mes, últimos seis meses
  calendario, con `0` en los meses sin cobros; el encabezado muestra el cobrado del mes corriente.
  No se suman `OBSERVADO` ni `RECHAZADO` y no se completa con datos de ejemplo.
- **Por qué:** es la única serie mensual que el modelo puede respaldar sin inventar fechas. Una
  reportería de inscripciones por mes requiere registrar el alta desde ese momento y queda como
  historia futura.
- **Dónde:** `backend/app/services/dashboard.py`, `frontend/src/components/dashboard/CobrosPorMes.jsx`.

### D82 — Chart.js 4 con `react-chartjs-2` 5.3.1

- **Fecha:** 2026-11-04
- **Autor:** Mateo Ponce
- **Contexto:** el proyecto usa React 19.3 y necesita un gráfico de línea mantenido para la serie de
  cobros.
- **Decisión:** `chart.js@^4.6.1` con `react-chartjs-2@^5.3.1`. Se registran solo línea, puntos,
  escalas, relleno y tooltip. En jsdom, donde no hay canvas, el componente muestra un resumen
  textual accesible en lugar de fallar.
- **Por qué:** `react-chartjs-2` declara React 19 en sus peers; Recharts tiene reportes de gráficos
  en blanco con React 19.2/19.3. Un SVG propio evitaría la dependencia pero obligaría a mantener
  ejes, tooltips y accesibilidad.
- **Dónde:** `frontend/package.json`, `frontend/src/components/dashboard/CobrosPorMes.jsx`.

### D83 — Superficies por rol y sin sombra en el contenido

- **Fecha:** 2026-11-04
- **Autor:** Mateo Ponce
- **Contexto:** el Figma usa un fondo distinto por sesión y una sombra de `0 4px 18px` al 3 %, que a
  ojo es plana. Las tarjetas del sistema eran blancas con `shadow-sm`.
- **Decisión:** `index.css` publica tokens de superficie, superficie interna, borde, etiqueta, valor
  y apoyo por `data-acento` (`#f0f5fc` Secretaría, `#eff7f3` Docente, `#fcf8e9` Alumno). `Card` y
  `Table` los consumen y pierden la sombra; las tarjetas de curso también. Modal, menú, selector y
  tooltip conservan elevación porque se separan del contenido.
- **Por qué:** una sola declaración por rol evita que cada pantalla elija su color y que el mismo
  bloque quede con sombra en una pantalla y sin sombra en otra.
- **Dónde:** `frontend/src/index.css`, `frontend/src/components/ui/Card.jsx`,
  `frontend/src/components/ui/Table.jsx`, `frontend/src/admin/CoursesPage.jsx`.

### D84 — `Últimas inscripciones` pasa a `Comprobantes recientes`

- **Fecha:** 2026-11-04
- **Autor:** Mateo Ponce
- **Contexto:** el prototipo mostraba inscripciones recientes, pero el modelo no guarda su fecha. El
  bloque de Cobranzas sí tiene comprobantes con `enviado_at` y estados.
- **Decisión:** el bloque muestra los cinco comprobantes más recientes de cualquier estado, con la
  misma forma y las mismas etiquetas que `GET /comprobantes`. `Alertas de Gestión Pendiente` pasa a
  `Requiere tu atención` con conteos y enlaces; los accesos rápidos navegan a Cobranzas y al padrón,
  y `Descargar Reporte del Día` desaparece porque no hay reportería que lo respalde.
- **Por qué:** así el tablero y Cobranzas no pueden decir cosas distintas sobre el mismo comprobante,
  y ninguna acción visible queda inerte.
- **Dónde:** `backend/app/services/dashboard.py`, `frontend/src/admin/DashboardPage.jsx`,
  `frontend/src/components/dashboard/AvisosAtencion.jsx`.

### D85 — Los avisos de la sesión viven en la campana del armazón

- **Fecha:** 2026-11-05
- **Autor:** Mateo Ponce
- **Contexto:** los tableros de los tres roles repetían un bloque `Requiere tu atención` que solo
  se veía en la pantalla índice, mientras la campana de la barra superior era inerte. Al cambiar de
  sección el aviso desaparecía y el mismo dato se dibujaba dos veces.
- **Decisión:** los avisos se calculan una vez por sesión en `useAvisosSesion` y se muestran en la
  campana del `ShellFrame`: se abre con click, se cierra con click afuera o `Escape` y solo pinta el
  punto cuando hay al menos un aviso. Los tableros dejan de renderizar el bloque de página. En
  Administración se conservan comprobantes pendientes y cobranzas observadas; en Docente, solo los
  alumnos bloqueados de comisiones activas; en Alumno, el acceso bloqueado y los comprobantes
  observados. Las comisiones finalizadas no generan aviso.
- **Por qué:** el aviso sobrevive a la navegación, el punto no llama la atención cuando no hay nada
  pendiente y cada rol tiene una única fuente para el mismo dato. La campana no es un centro de
  notificaciones persistente: no agrega historial ni entrega correos.
- **Dónde:** `frontend/src/components/shell/ShellFrame.jsx`,
  `frontend/src/components/shell/useAvisosSesion.js`,
  `frontend/src/components/dashboard/AvisosAtencion.jsx`, `frontend/src/admin/DashboardPage.jsx`,
  `frontend/src/docente/TeacherCommissionsPage.jsx`,
  `frontend/src/alumno/StudentDashboardPage.jsx`.

### D86 — Las comisiones del docente se listan como tarjetas activas ordenadas por próxima clase

- **Fecha:** 2026-11-05
- **Autor:** Mateo Ponce
- **Contexto:** el tablero docente mostraba las comisiones como una tabla y la revisión visual pidió
  el formato de tarjetas del Figma, con dos tarjetas visibles y una interacción más directa.
- **Decisión:** cada comisión se muestra como una tarjeta entera cliqueable —código, estado, horario,
  próxima clase, conteos de acceso, barra de acceso y `Ver comisión`—. Las tarjetas alternan blanco
  y `#EBF7F2`, usan borde `#E3F2E9` en reposo y hover, y hover de fondo `#E7F2ED`; el carrusel oculta
  su scrollbar. Solo se listan las comisiones activas, ordenadas por la fecha y hora de su próxima
  clase; las finalizadas no se muestran y no hay un enlace suelto `Ir a mis alumnos` al pie.
- **Por qué:** el formato coincide con la captura vigente y la tarjeta completa es un objetivo de
  click más grande y accesible. Ocultar las finalizadas y ordenar por próxima clase responde a la
  operación real del docente; la barra no muestra una asistencia que el modelo no registra.
- **Dónde:** `frontend/src/docente/TeacherCommissionsPage.jsx`,
  `frontend/src/docente/TeacherCommissionsPage.test.jsx`, `frontend/src/index.css`.

### D87 — La agenda del tablero muestra cinco encuentros y los accesos del admin van arriba

- **Fecha:** 2026-11-05
- **Autor:** Mateo Ponce
- **Contexto:** la agenda compartida mostraba hasta ocho encuentros y, en Administración, los accesos
  rápidos quedaban debajo de ella; la revisión pidió una lectura más corta y priorizar las acciones.
- **Decisión:** `AgendaSemanal` lista hasta cinco encuentros y, cuando hay más, muestra
  `Mostrando 5 de N encuentros.` con el total real. El backend conserva el límite de ocho del
  agregado; el recorte es de presentación. En Administración, `Accesos Rápidos del Personal` va antes
  de `Tu agenda`.
- **Por qué:** la agenda es contexto y no debe dominar el tablero; las acciones operativas de
  Secretaría tienen que estar antes de la lectura pasiva. El backend no cambia y la regla de la
  agenda sigue siendo una sola.
- **Dónde:** `frontend/src/components/dashboard/AgendaSemanal.jsx`,
  `frontend/src/admin/DashboardPage.jsx`, `frontend/src/docente/TeacherCommissionsPage.jsx`,
  `frontend/src/alumno/StudentDashboardPage.jsx`.

### D88 — El padrón de docentes no muestra la columna CÁTEDRA O ESPECIALIDAD

- **Fecha:** 2026-11-05
- **Autor:** Mateo Ponce
- **Contexto:** la tabla de docentes mostraba la columna `CÁTEDRA O ESPECIALIDAD` heredada del
  prototipo. El modelo de docente no registra ese dato, la fuente devuelve `null` y la columna
  mostraba un guion en todas las filas.
- **Decisión:** se elimina la columna del listado. Las columnas quedan, en orden literal,
  `DOCENTE`, `DNI`, `CUIL`, `EMAIL`, `TELÉFONO`, `COMISIONES ASIGNADAS`, `ESTADO` y `ACCIONES`.
  El ejemplo y los tests dejan de cargar `catedra`.
- **Por qué:** una columna que siempre muestra un guion comunica ausencia de dato como si fuera un
  dato; el padrón no tiene especialidad ni cátedra que mostrar.
- **Dónde:** `frontend/src/admin/TeachersPage.jsx`,
  `frontend/src/admin/TeachersPage.test.jsx`, `frontend/src/mocks/docentes.js`,
  `frontend/src/services/mockDataSource.js`, `frontend/src/services/apiDataSource.js`,
  `openspec/changes/baja-columna-catedra-docentes`.

### D89 — Se quita del spec el escenario obsoleto "El modal de edición no pide CUIL"

- **Fecha:** 2026-11-05
- **Autor:** Mateo Ponce
- **Contexto:** `openspec/specs/admin-shell/spec.md` conservaba el escenario de `hu-11-editar-docente`
  (2026-10-24) que negaba el campo CUIL en la edición. D57 agregó el CUIL opcional al contrato del
  docente y la edición lo muestra y lo guarda; el escenario contradecía el comportamiento vigente.
- **Decisión:** se elimina el escenario del requirement `Padrón de docentes`; los archivos de
  `openspec/changes/archive/` se conservan como historia.
- **Por qué:** el spec es contrato, no historia; un escenario que desdice D57 confunde la próxima
  revisión y cualquier delta generado desde él.
- **Dónde:** `openspec/specs/admin-shell/spec.md`.

### D90 — El estado Activo/Inactivo del docente deriva de la cursada (`cursando`)

- **Fecha:** 2026-11-05
- **Autor:** Mateo Ponce
- **Contexto:** la columna `ESTADO` del padrón de docentes mostraba `Activa` mientras el docente no
  tuviera la baja lógica aplicada, sin decir nada sobre si estaba dando clases. El cliente pidió
  que responda a la cursada real. El modelo ya deriva `Vigente`/`Finalizada` de `comision.fecha_fin`
  (`estado_comision`, D75) con `America/Argentina/Buenos_Aires`.
- **Decisión:**
  - `GET /docentes` devuelve **todos** los docentes (ya no filtra `activo = true`) y cada fila suma
    `cursando: boolean`, derivado en el backend: verdadero si existe al menos una comisión asignada
    Vigente (`fecha_fin >= hoy`, o nula para la heredada).
  - La columna `ESTADO` muestra `Activo` en verde con `cursando: true` e `Inactivo` en gris con
    `cursando: false`. Una comisión sin `fecha_fin` cuenta como Vigente, igual que la regla vigente.
  - La baja lógica (`activo`) coexiste como concepto reservado: todavía no hay baja forzada de
    docentes; el badge no la usa hasta que se implemente.
- **Por qué:** el estado del padrón tiene que reflejar si el profesor está dando una comisión en ese
  momento; la baja lógica y la cursada son conceptos distintos y ninguno reemplaza al otro. Derivar en
  el backend mantiene una sola regla para el mock y la pantalla.
- **Dónde:** `backend/app/services/padron.py`, `backend/app/schemas/padron.py`,
  `backend/app/api/padron.py`, `frontend/src/admin/TeachersPage.jsx`,
  `frontend/src/services/apiDataSource.js`, `frontend/src/services/mockDataSource.js`,
  `frontend/src/admin/TeachersPage.test.jsx`, `frontend/src/services/dataService.test.jsx`,
  `openspec/changes/estado-docente-segun-cursada`.

### D91 — La base de producción es Neon: pooled para la app, directa para Alembic

- **Fecha:** 2026-12-30
- **Autor:** Mateo Ponce
- **Contexto:** el schema `public` se copió de Supabase (PostgreSQL 17.11) a Neon (PostgreSQL
  18.7) con `pg_dump`/`pg_restore`; en Neon están las 21 tablas y `alembic_version` coincide en
  `0010_inscripcion_importe_base`. Esta decisión reemplaza solo la parte de proveedor/host y de
  secret de D56; el job, el environment `db-migrations` y la regla expand/contract siguen igual.
- **Decisión — dos URLs, como recomienda Neon:** la aplicación usa `DATABASE_URL` pooled (host
  con `-pooler`, PgBouncer en modo transacción) y Alembic usa `DATABASE_URL_UNPOOLED` directa,
  sin `-pooler`. El código antes no conocía la segunda variable: se agrega a
  `app.core.config.Settings` y `backend/alembic/env.py` la prefiere, con fallback a
  `DATABASE_URL` en local.
- **Decisión — secret:** el job `migrations` lee el secret `DATABASE_URL_UNPOOLED` del
  environment `db-migrations` (antes `SUPABASE_DATABASE_URL`): debe contener la URL directa de
  Neon. El valor nunca va al repo. Cambiar el secret y redeployar en Vercel son pasos operativos
  del operador, posteriores a este cambio de código.
- **Decisión — prefijo del driver:** el esquema debe ser `postgresql+psycopg://`. Neon/Vercel
  entregan `postgresql://`, que en SQLAlchemy 2.0 selecciona psycopg2 (no instalado); el
  `Settings` normaliza `postgres://`/`postgresql://` a `postgresql+psycopg://` al leer cualquier
  URL de base. Sin esta normalización, la URL pooled de Vercel no arranca hasta redeployar con
  este código.
- **Decisión — zona horaria por transacción:** el `SET TIME ZONE` de sesión del evento `connect`
  se reemplaza por `set_config('TimeZone', ..., true)` en el evento `begin` (alcance transaccional).
  En modo transacción la conexión vuelve al pool al cerrar cada transacción, así que el ajuste de
  sesión no está garantizado en la siguiente y puede filtrarse a otro cliente; el local sí.
- **Decisión — PostgreSQL 18 también en local/CI:** CI y Docker pasan de `postgres:16-alpine` a
  `postgres:18-alpine` para probar contra el mismo mayor que producción. No se encontró SQL
  incompatible: sin extensiones, y `num_nonnulls`, `timestamptz`, CHECKs con `CURRENT_DATE` y el
  trigger de `audit_log` siguen vigentes en 18. Un volumen local PG16 no se migra solo: hay que
  recrearlo o dump/restore. Además, la imagen 18 exige montar el volumen en `/var/lib/postgresql`
  (antes `/var/lib/postgresql/data`), o el entrypoint no arranca.
- **Decisión — sin MCP de Supabase para migraciones:** `opencode.json` no declara ningún MCP de
  Supabase y las migraciones van solo por Alembic en el job `migrations`; no se usa ningún MCP de
  base de datos para aplicar cambios de esquema.
- **Límite:** los comprobantes siguen dependiendo de Supabase Storage en producción hasta el
  cambio aparte de modo demo (`openspec/changes/comprobantes-demo-solo-lectura/`); esta decisión
  mueve solo la base relacional. Nada en Supabase se borra ni se modifica desde este cambio.
- **Dónde:** `backend/app/core/database.py`, `backend/app/core/config.py`,
  `backend/alembic/env.py`, `.github/workflows/ci.yml`, `docker-compose.yml`, `.env.example`,
  `AGENTS.md`, `README.md`.
