# Especificación de requerimientos — v1.0

## Requerimientos funcionales
| Código | Prioridad | Descripción verificable | Criterio de aceptación resumido |
|---|---|---|---|
| RF-01 | Alta | Registrar una materia con nombre, código y docente | `POST /api/subjects` devuelve 201 y objeto con id |
| RF-02 | Alta | Consultar la lista y el detalle de materias | GET general devuelve lista; GET por id devuelve materia o 404 |
| RF-03 | Alta | Actualizar datos de una materia | PUT conserva id y devuelve campos actualizados |
| RF-04 | Alta | Eliminar una materia sin actividades | DELETE devuelve 204; si tiene actividades, 409 |
| RF-05 | Alta | Registrar actividades asociadas a una materia | POST verifica subjectId existente y devuelve estado PENDING |
| RF-06 | Alta | Consultar lista y detalle de actividades | GET general o por id devuelve los campos completos |
| RF-07 | Alta | Editar o eliminar una actividad | PUT y DELETE operan por id, con 404 si no existe |
| RF-08 | Alta | Clasificar actividades por tipo y prioridad | Se utilizan enums válidos; entradas inválidas generan 400 |
| RF-09 | Alta | Cambiar el estado de una actividad | PATCH acepta PENDING / IN_PROGRESS / COMPLETED |
| RF-10 | Media | Filtrar actividades por materia, estado y tipo | Parámetros de consulta opcionales y combinables |
| RF-11 | Media | Consultar agenda ordenada por vencimiento | GET /api/agenda ordenado por dueDate, luego título |
| RF-12 | Media | Consultar resumen de avance y vencimientos | GET /api/agenda/summary devuelve cinco contadores |

## Requerimientos no funcionales
Los RNF se formulan con verificaciones concretas y se diferencia **implementado** de **validado**.

| Código | Requisito | Evidencia o método de verificación |
|---|---|---|
| RNF-01 | Implementación Java 21 y Spring Boot 3.5 | `pom.xml`, compilación de Maven en local |
| RNF-02 | Persistencia MongoDB con Spring Data MongoDB | Interfaces `MongoRepository`, lectura/escritura local |
| RNF-03 | API HTTP/JSON con rutas REST | Controladores `@RestController`, respuestas JSON observadas |
| RNF-04 | Separación Controller/Service/Repository/Model | Estructura de paquetes y uso de inyección por constructor |
| RNF-05 | Validación de campos obligatorios y longitudes | Records DTO con Jakarta Validation; pruebas negativas adicionales pendientes |
| RNF-06 | Respuestas HTTP coherentes para errores comunes | `ApiExceptionHandler`: 400/404/409; matriz de pruebas pendiente |
| RNF-07 | Configuración sensible externa al código | `MONGODB_URI` en variable de entorno |
| RNF-08 | Empaquetado en imagen Docker | Dockerfile multietapa; despliegue Docker en Render |
| RNF-09 | Exposición de API pública por HTTPS | URL Render responde `GET /api/subjects` |
| RNF-10 | Disponibilidad de verificación de salud | `GET /actuator/health` observada localmente |
| RNF-11 | Pruebas unitarias de reglas principales | 2 archivos de pruebas; build Maven exitoso; ampliar cobertura pendiente |
| RNF-12 | Documentación de contrato, arquitectura y operación | Wiki / archivos Markdown; diagramas `.vpp` pendientes |

## Restricciones
- Solo backend, sin frontend.
- MongoDB Atlas y Render Free para la demostración.
- No incorporar dependencias de IA, autenticación o integración externa.
- Diagramas finales editables en Visual Paradigm Community Edition.

## Criterio de cierre
Un requisito se considera *implementado* cuando existe en el código y *verificado* cuando cuenta con una prueba observada (manual o automatizada) documentada. No confundir ambos estados.
