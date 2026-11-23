# Arquitectura de software

## Estilo
**Monolito modular por capas**, ejecutado como una sola aplicación Spring Boot. Se favorece separación de responsabilidades, inyección de dependencias por constructor y DTOs de entrada. No se usan microservicios, frontend ni servicios de IA.

## Recorrido de una solicitud
1. El cliente llama un recurso HTTP, como `POST /api/activities`.
2. `ActivityController` deserializa y valida un `ActivityRequest`.
3. `ActivityService` verifica que la materia exista, define el estado inicial y aplica reglas de negocio.
4. `ActivityRepository` y `SubjectRepository` acceden a MongoDB mediante Spring Data.
5. La respuesta se serializa a JSON con su código HTTP correspondiente. Excepciones conocidas se transforman en errores mediante `ApiExceptionHandler`.

## Capas y clases reales
| Capa | Elementos | Responsabilidad |
|---|---|---|
| Controller | `SubjectController`, `ActivityController`, `AgendaController` | Contratos HTTP y validación de DTO |
| Service | `SubjectService`, `ActivityService`, `AgendaService` | Reglas de negocio, consultas y contadores |
| Repository | `SubjectRepository`, `ActivityRepository` | Abstracciones Spring Data MongoDB |
| Model | `Subject`, `Activity`, `ActivityType`, `Priority`, `ActivityStatus` | Estado persistido, valores del dominio |
| DTO | `SubjectRequest`, `ActivityRequest`, `StatusRequest`, `AgendaSummary` | Datos de entrada y respuesta de resumen |
| Exception | `NotFoundException`, `ConflictException`, `ApiExceptionHandler` | Errores de dominio y HTTP |

## Dependencias comprobadas en el código
- `SubjectController` → `SubjectService`.
- `ActivityController` → `ActivityService`.
- `AgendaController` → `AgendaService`.
- `SubjectService` → `SubjectRepository` y `ActivityRepository`.
- `ActivityService` → `ActivityRepository` y `SubjectRepository`.
- `AgendaService` → `ActivityRepository`.
- `SubjectRepository` trabaja con `Subject`; `ActivityRepository` con `Activity`.

Las flechas de desarrollo indican **uso/dependencia**, no composición ni herencia. Repositorios son interfaces Java (`extends MongoRepository`). Ninguna capa superior debe ser dibujada como dependencia invertida de una inferior.

## Estructura de directorios
```text
src/main/java/com/agendaacademica/
├── AcademicAgendaApplication.java
├── controller/   SubjectController, ActivityController, AgendaController
├── service/      SubjectService, ActivityService, AgendaService
├── repository/   SubjectRepository, ActivityRepository
├── model/        Subject, Activity y 3 enumeraciones
├── dto/          SubjectRequest, ActivityRequest, StatusRequest, AgendaSummary
└── exception/    ApiExceptionHandler, NotFoundException, ConflictException
src/main/resources/application.yml
src/test/java/com/agendaacademica/service/ (2 archivos de pruebas)
Dockerfile
pom.xml
render.yaml
```

## Decisiones de diseño
- **Referencias por id:** `Activity.subjectId` almacena el identificador de `Subject`, no un documento MongoDB embebido.
- **DTO de entrada separado:** evita aceptar directamente toda la entidad en POST/PUT; el cliente no impone id ni estado inicial.
- **Regla de borrado explícita:** la aplicación impide dejar actividades sin materia si se borra su asignatura.
- **Consultas pequeñas en memoria:** `ActivityService.getActivities()` aplica `findAll().stream()` y filtra/ordena en Java; es suficiente para un prototipo, pero no está optimizado para grandes volúmenes.
- **Sin paginación ni índices declarados** en el código actual; no afirmar desempeño de producción.

## Restricciones arquitectónicas
La API es pública y comparte datos. El estado de salud verifica la aplicación, no demuestra por sí solo que una consulta MongoDB fue exitosa. El servidor de BD corre en Atlas y no forma parte de Render.
