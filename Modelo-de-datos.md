# Modelo de datos y persistencia

## Almacenamiento
MongoDB Atlas, base lógica `agenda_academica`, colecciones `subjects` y `activities`. El nombre se define en la URI; Spring Data MongoDB usa `@Document(collection=...)`. Las colecciones se crean al insertar información si no existen.

## Entidad Subject — colección `subjects`
| Campo | Tipo Java | Obligatorio en POST/PUT | Restricción |
|---|---|---|---|
| `id` | `String` | generado | `@Id`, identificador MongoDB |
| `name` | `String` | sí | no vacío, máximo 100 caracteres |
| `code` | `String` | sí | no vacío, máximo 30 caracteres |
| `teacher` | `String` | sí | no vacío, máximo 100 caracteres |

Ejemplo lógico:
```json
{"id":"<id>","name":"Arquitectura de Software","code":"ARQ101","teacher":"Docente de prueba"}
```

## Entidad Activity — colección `activities`
| Campo | Tipo Java | Regla |
|---|---|---|
| `id` | `String` | generado por MongoDB |
| `subjectId` | `String` | obligatorio, debe corresponder a materia existente |
| `title` | `String` | obligatorio, máximo 150 |
| `description` | `String` | opcional, máximo 1000 |
| `type` | `ActivityType` | TASK, EXAM, PROJECT |
| `priority` | `Priority` | LOW, MEDIUM, HIGH |
| `dueDate` | `LocalDate` | obligatorio, ISO `YYYY-MM-DD` |
| `status` | `ActivityStatus` | asignado como PENDING al crear; se cambia con PATCH |

Ejemplo lógico:
```json
{"id":"<id>","subjectId":"<subject-id>","title":"Entrega del proyecto final","description":"Presentar el proyecto de arquitectura","type":"PROJECT","priority":"HIGH","dueDate":"2026-11-26","status":"PENDING"}
```

## Relación y cardinalidad
Una materia tiene `0..*` actividades; cada actividad está relacionada con **exactamente una** materia, mediante `subjectId`. La integridad se aplica en `ActivityService`, no mediante una clave foránea física en MongoDB. Para eliminar una materia, primero deben eliminarse todas sus actividades.

## Enumeraciones
| Enum | Valores permitidos |
|---|---|
| `ActivityType` | `TASK`, `EXAM`, `PROJECT` |
| `Priority` | `LOW`, `MEDIUM`, `HIGH` |
| `ActivityStatus` | `PENDING`, `IN_PROGRESS`, `COMPLETED` |

## Observaciones técnicas
- No existe colección `students`, `users` ni entidad `Teacher`; `teacher` es texto simple.
- No existe unicidad de `code` establecida en el código.
- La búsqueda de actividades utiliza `findAll()` con filtros en memoria, sin índices ni paginación configurados.
- El conteo de vencimientos utiliza la fecha local del entorno (`LocalDate.now()`), no una zona horaria fijada por configuración.
- Las operaciones no incluyen control explícito de concurrencia ni transacciones entre colecciones.

## Validación adicional recomendada (no implementada)
Unicidad opcional de código de materia, índice por `subjectId`/`dueDate`, consultas paginadas y zona horaria académica explícita. Son propuestas de evolución, **no características actuales**.
