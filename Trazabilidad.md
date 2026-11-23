# Matriz de trazabilidad

Relaciona objetivos funcionales, historias, endpoints y evidencia. **IMPL** = presente en código; **LOCAL** = ejecución local observada; **PROD** = respuesta en Render observada; **PEND** = prueba específica pendiente.

| RF | HU | Endpoints principales | Estado |
|---|---|---|---|
| RF-01 | HU-01 | POST `/api/subjects` | IMPL, LOCAL |
| RF-02 | HU-02 | GET `/api/subjects`, GET `/api/subjects/{id}` | IMPL, LOCAL + PROD para listado; detalle PEND |
| RF-03 | HU-03 | PUT `/api/subjects/{id}` | IMPL; PEND |
| RF-04 | HU-04 | DELETE `/api/subjects/{id}` | IMPL; PEND |
| RF-05 | HU-05 | POST `/api/activities` | IMPL, LOCAL |
| RF-06 | HU-06 | GET `/api/activities`, GET `/api/activities/{id}` | IMPL; listado usado LOCAL; detalle PEND |
| RF-07 | HU-07 | PUT/DELETE `/api/activities/{id}` | IMPL; PEND |
| RF-08 | HU-05 | POST/PUT `/api/activities` | IMPL, LOCAL con PROJECT/HIGH |
| RF-09 | HU-08 | PATCH `/api/activities/{id}/status` | IMPL, LOCAL |
| RF-10 | HU-09 | GET `/api/activities` con query params | IMPL; PEND |
| RF-11 | HU-09 | GET `/api/agenda` | IMPL; PEND |
| RF-12 | HU-10 | GET `/api/agenda/summary` | IMPL, LOCAL |

## Reglas y riesgos cubiertos
| Regla | Implementación | Caso de prueba sugerido |
|---|---|---|
| RN-01 | `ActivityService.validateSubject()` | Crear actividad con materia inexistente → 404 |
| RN-02 | `SubjectService.deleteSubject()` | Eliminar materia con actividades → 409 |
| RN-03 | `ActivityService.createActivity()` | Crear y observar PENDING |
| RN-08 | `AgendaService.getOrderedActivities()` | Crear dos fechas y verificar orden |
| RN-09 | `AgendaService.getSummary()` | Actividad vencida y no completada incrementa overdue |
| RN-10 | `ActivityService.getActivities()` | Filtros combinados AND |

## Cobertura pendiente antes de la entrega
- PUT/DELETE de ambas entidades.
- Entrada inválida (400), id inexistente (404), conflicto de eliminación (409).
- Vencimientos en límite de fecha y combinaciones de filtros.
- Pruebas en Render de actividades y resumen.
- Incorporación de `.vpp` nativo y coherencia final entre vista lógica, desarrollo y código.
