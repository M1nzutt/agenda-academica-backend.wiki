# Contrato de API REST — v1.0

**Base local:** `http://localhost:8080`  
**Base desplegada:** `https://agenda-academica-backend-bz64.onrender.com`  
**Formato:** JSON (`Content-Type: application/json` para POST/PUT/PATCH). No se requiere token porque la versión actual no tiene autenticación.

## Inventario completo (14 endpoints funcionales)
| Método | Ruta | Éxito | Descripción |
|---|---|---|---|
| GET | `/api/subjects` | 200 | Listar materias |
| GET | `/api/subjects/{id}` | 200 | Detalle de materia |
| POST | `/api/subjects` | 201 | Crear materia |
| PUT | `/api/subjects/{id}` | 200 | Actualizar materia |
| DELETE | `/api/subjects/{id}` | 204 | Borrar materia sin actividades |
| GET | `/api/activities` | 200 | Listar/filtrar actividades |
| GET | `/api/activities/{id}` | 200 | Detalle de actividad |
| POST | `/api/activities` | 201 | Crear actividad |
| PUT | `/api/activities/{id}` | 200 | Actualizar actividad |
| PATCH | `/api/activities/{id}/status` | 200 | Cambiar estado |
| DELETE | `/api/activities/{id}` | 204 | Borrar actividad |
| GET | `/api/agenda` | 200 | Agenda cronológica |
| GET | `/api/agenda/summary` | 200 | Resumen de estados y vencidas |
| GET | `/actuator/health` | 200 si está sana | Salud de Spring Boot |

## Materias
### Crear — `POST /api/subjects`
```json
{"name":"Arquitectura de Software","code":"ARQ101","teacher":"Docente de prueba"}
```
**201:** devuelve el objeto con `id` creado. `name`, `code` y `teacher` son obligatorios (100, 30 y 100 caracteres como máximos, respectivamente).

### Listar y consultar
`GET /api/subjects` devuelve arreglo; si no hay materias, `[]`. `GET /api/subjects/{id}` devuelve objeto o 404. Los nombres de campo corresponden al modelo.

### Actualizar — `PUT /api/subjects/{id}`
El cuerpo es idéntico al de creación; todos los campos obligatorios deben enviarse de nuevo. **200** devuelve el objeto actualizado. Un id inexistente produce 404.

### Eliminar — `DELETE /api/subjects/{id}`
**204** sin contenido si no tiene actividades. **409** si existen actividades relacionadas. **404** si el id no existe.

## Actividades
### Crear — `POST /api/activities`
```json
{"subjectId":"<id-de-materia>","title":"Entrega del proyecto final","description":"Presentar el proyecto de arquitectura","type":"PROJECT","priority":"HIGH","dueDate":"2026-11-26"}
```
**201** devuelve el objeto con `id`, los campos enviados y `status: "PENDING"`. **No incluyas `status` en el cuerpo de creación:** el DTO no tiene ese campo. Una materia inexistente provoca 404.

### Consulta individual y listado
- `GET /api/activities/{id}` devuelve objeto o 404.
- `GET /api/activities` admite parámetros opcionales `subjectId`, `status`, `type`.
- Ejemplo: `/api/activities?subjectId=<id>&status=PENDING&type=PROJECT`.
- Los filtros se combinan con **AND**; la lista se ordena por `dueDate` ascendente y por `title` para empates.
- No existe parámetro `priority` ni `overdue` en este endpoint.

### Editar — `PUT /api/activities/{id}`
Utiliza el mismo cuerpo que el POST. Puede modificar materia, título, descripción, tipo, prioridad y fecha; **no modifica el estado actual**, que se gestiona separadamente.

### Cambiar estado — `PATCH /api/activities/{id}/status`
```json
{"status":"COMPLETED"}
```
Valores permitidos: `PENDING`, `IN_PROGRESS`, `COMPLETED`. **200** devuelve la actividad completa con el nuevo estado. Id inexistente: 404. Estado inválido o ausente: 400.

### Eliminar — `DELETE /api/activities/{id}`
**204** sin contenido en éxito; **404** para id inexistente.

## Agenda
`GET /api/agenda` devuelve todas las actividades ordenadas por fecha y título. No recibe parámetros de filtrado.

`GET /api/agenda/summary` responde:
```json
{"total":1,"pending":0,"inProgress":0,"completed":1,"overdue":0}
```
`overdue` cuenta actividades con `dueDate` anterior a la fecha actual y estado distinto de `COMPLETED`. Puede superponerse con pendientes o en progreso; no se suma como estado independiente.

## Errores tratados explícitamente
| Código | Escenario | Mensaje orientativo |
|---|---|---|
| 400 | DTO inválido o campo obligatorio ausente | `<campo>: ...` |
| 400 | JSON no válido / valor de enum desconocido | `JSON inválido o valor no permitido` |
| 400 | Filtro `status` o `type` no convertible | `Parámetro de consulta inválido` |
| 404 | Materia inexistente | `Materia no encontrada` |
| 404 | Actividad inexistente | `Actividad no encontrada` |
| 404 | Materia asociada inexistente | `Materia asociada no encontrada` |
| 409 | Borrar materia con actividades | `No se puede eliminar una materia que tiene actividades` |

Formato de los errores manejados:
```json
{"timestamp":"2026-11-23T00:00:00Z","status":404,"message":"Actividad no encontrada"}
```
La fecha es ilustrativa. Fallos no previstos de infraestructura pueden devolver 500; no afirmar que existe un manejador universal de errores.

## Health check
`GET /actuator/health` ofrece el estado Spring Boot. Puede devolver información adicional de grupos de salud. Una respuesta `UP` **no sustituye** una consulta a `/api/subjects` para demostrar acceso a datos.

## Ejemplo reproducible con PowerShell
```powershell
$base = 'http://localhost:8080'
$subjectBody = @{name='Arquitectura de Software'; code='ARQ101'; teacher='Docente de prueba'} | ConvertTo-Json
$subject = Invoke-RestMethod -Uri "$base/api/subjects" -Method Post -ContentType 'application/json' -Body $subjectBody
$activityBody = @{subjectId=$subject.id; title='Proyecto final'; description='Entrega'; type='PROJECT'; priority='HIGH'; dueDate='2026-11-26'} | ConvertTo-Json
$activity = Invoke-RestMethod -Uri "$base/api/activities" -Method Post -ContentType 'application/json' -Body $activityBody
Invoke-RestMethod -Uri "$base/api/agenda/summary" -Method Get
$stateBody = @{status='COMPLETED'} | ConvertTo-Json
Invoke-RestMethod -Uri "$base/api/activities/$($activity.id)/status" -Method Patch -ContentType 'application/json' -Body $stateBody
```
El ejemplo crea registros: ejecútalo solo sobre una base destinada a pruebas.
