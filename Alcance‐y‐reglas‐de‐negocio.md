# Alcance y reglas de negocio

## Alcance funcional
La versión 1.0 está organizada en tres grupos: **materias** (`Subject`), **actividades** (`Activity`) y **agenda/resumen** (`Agenda`). Los grupos comparten una misma base MongoDB.

## Reglas implementadas
| ID | Regla | Implementación verificable |
|---|---|---|
| RN-01 | Una actividad requiere una materia existente | `ActivityService.validateSubject()` usa `SubjectRepository.existsById()` |
| RN-02 | No se elimina una materia que tenga actividades | `SubjectService.deleteSubject()` consulta `ActivityRepository.existsBySubjectId()` y responde 409 |
| RN-03 | Toda actividad nueva inicia como pendiente | `ActivityService.createActivity()` fija `PENDING` |
| RN-04 | Los tipos admitidos son TASK, EXAM, PROJECT | `ActivityType` |
| RN-05 | Las prioridades admitidas son LOW, MEDIUM, HIGH | `Priority` |
| RN-06 | Los estados admitidos son PENDING, IN_PROGRESS, COMPLETED | `ActivityStatus` |
| RN-07 | El estado cambia mediante un endpoint propio | `PATCH /api/activities/{id}/status` |
| RN-08 | La agenda se ordena ascendentemente por fecha y luego título | `AgendaService.getOrderedActivities()` |
| RN-09 | Una actividad vencida tiene fecha anterior a hoy y no está completada | `AgendaService.getSummary()` |
| RN-10 | Las actividades se pueden filtrar por materia, estado y tipo | `ActivityService.getActivities()`; filtros combinables mediante AND |
| RN-11 | No existe borrado en cascada de materias | Se exige borrar antes las actividades relacionadas |
| RN-12 | El resumen cuenta todas las actividades registradas | `AgendaSummary(total,pending,inProgress,completed,overdue)` |

## Precisión sobre los contadores
`pending`, `inProgress` y `completed` son estados mutuamente excluyentes. `overdue` es una **condición transversal**: una actividad vencida puede contarse además dentro de pendientes o en progreso, por lo que **no debe sumarse como una cuarta categoría exclusiva**. Para calcular si está vencida, el backend usa `LocalDate.now()` del entorno en ejecución; el proyecto no fija explícitamente una zona horaria de negocio.

## Validaciones implementadas
- Materia: `name` y `teacher` obligatorios y longitud máxima 100; `code` obligatorio, máximo 30.
- Actividad: `subjectId` obligatorio; `title` obligatorio y máximo 150; `description` opcional y máximo 1000; `type`, `priority`, `dueDate` obligatorios.
- Cambio de estado: `status` obligatorio y debe corresponder a un valor del enum.
- Los identificadores inexistentes generan `404`; intentar borrar una materia con actividades genera `409`.

## Decisiones explícitas de alcance
- **No hay autenticación:** no atribuir aislamiento por usuario ni credenciales de acceso a la API.
- **No hay estado en el DTO de creación/edición:** el estado se asigna al crear y se modifica solo con PATCH.
- **No hay filtro específico de vencidas** en `GET /api/activities`: el conteo se obtiene del resumen; la lista puede filtrarse por materia, estado y tipo.
- **No hay unicidad de código de materia** garantizada en el código examinado; no documentar rechazo de duplicados.
- **No se garantiza transacción** entre verificación y escritura ni control concurrente.
- **No se modela horario de clases** ni asistencia.

## Supuestos para pruebas
Los registros de ejemplo son ficticios. Las pruebas destructivas deben utilizar registros creados para la prueba y no depender de un identificador fijo.
