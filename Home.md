# Agenda Académica Estudiantil — Documentación técnica

> **Versión:** 1.0.0 · **Tipo:** API REST · **Estado:** backend desplegado; lectura de materias en producción comprobada · **Fecha de documentación:** 23 de noviembre de 2026.

## Presentación
Agenda Académica Estudiantil es una API para registrar materias y planificar tareas, exámenes y proyectos, asignando fecha de entrega, prioridad y estado. Permite consultar una agenda cronológica y obtener indicadores de seguimiento. Es un caso de estudio de arquitectura por capas y persistencia NoSQL desarrollado con Java 21, Spring Boot 3.5 y MongoDB.

**Alcance de la versión 1.0:** un único espacio de agenda compartido para demostración, sin cuentas, autenticación ni frontend. La interacción se realiza con solicitudes HTTP desde Postman, PowerShell o un cliente similar. **No debe utilizarse para almacenar información personal o académica sensible.**

## Accesos
| Recurso | Enlace |
|---|---|
| Repositorio | https://github.com/Mlnzutt/agenda-academica-backend |
| API en Render | https://agenda-academica-backend-bz64.onrender.com |
| Consulta pública de materias | https://agenda-academica-backend-bz64.onrender.com/api/subjects |
| Salud de la aplicación | https://agenda-academica-backend-bz64.onrender.com/actuator/health |

## Navegación de la wiki
| Página | Qué documenta |
|---|---|
| [Caso de estudio](Caso-de-estudio) | Contexto, necesidad, objetivos, solución, límites y escenario de uso |
| [Alcance y reglas de negocio](Alcance-y-reglas-de-negocio) | Políticas implementadas, decisiones y supuestos |
| [Requerimientos](Requerimientos) | Requisitos funcionales, no funcionales, criterios verificables y alcance |
| [Historias de usuario](Historias-de-usuario) | Historias detalladas, prioridades, criterios de aceptación |
| [Trazabilidad](Trazabilidad) | Matriz RF ↔ HU ↔ endpoint ↔ pruebas ↔ estado |
| [Arquitectura](Arquitectura) | Responsabilidades, relaciones entre capas y patrones usados |
| [Modelo de datos](Modelo-de-datos) | Colecciones, campos, validación, enums y reglas de integridad |
| [API REST](API-REST) | Contratos reales, 14 rutas, filtros, solicitudes, respuestas y errores |
| [Instalación local](Instalacion-local) | Requisitos de entorno, ejecución y diagnóstico |
| [Despliegue](Despliegue) | Contenedor Docker, Render, Atlas, variables, verificaciones |
| [Pruebas y evidencias](Pruebas-y-evidencias) | Matriz de casos, pruebas ejecutadas y pendientes |
| [Seguridad y limitaciones](Seguridad-y-limitaciones) | Riesgos, secretos, acceso a datos, limitaciones actuales |
| [Diagramas UML](Diagramas-UML) | Especificación de las cinco vistas y entrega `.vpp` pendiente |
| [Glosario](Glosario) | Términos esenciales de arquitectura y dominio |

## Estado comprobado y pendiente

**Comprobado durante la puesta en marcha:** Maven construyó el proyecto (`BUILD SUCCESS`); Spring Boot inició en local; `GET /actuator/health` respondió `UP`; desde local se creó y consultó una materia, se registró una actividad, se consultó el resumen y se modificó el estado a `COMPLETED`; Render publicó el servicio; después de corregir la cadena de conexión, `GET /api/subjects` respondió en producción con la materia creada localmente.

**No demostrado todavía en producción:** recorrido completo de CRUD, validaciones, errores y consultas de agenda; pruebas de integración automatizadas contra MongoDB; archivo final `.vpp` de las cinco vistas de Visual Paradigm. La publicación en GitHub Wiki de estos archivos también debe realizarse por separado.

## Criterio de éxito del proyecto
Una entrega verificable incluye código fuente, API desplegada y conectada a MongoDB Atlas, requerimientos e historias congruentes, pruebas representativas y cinco diagramas nativos en un proyecto Visual Paradigm `.vpp`.
