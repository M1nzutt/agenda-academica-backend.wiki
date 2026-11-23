# Vistas de arquitectura UML — especificación pendiente

**Estado:** se han establecido las cinco vistas requeridas por el docente, pero la entrega obligatoria consiste en **un proyecto nativo `Agenda_Academica.vpp` con elementos editables de Visual Paradigm**. Las imágenes de referencia o las figuras generadas no reemplazan el `.vpp`.

El PDF del docente presenta las vistas de contexto, funcional, lógica, desarrollo y despliegue en sus páginas 2 a 6, respectivamente.

## 1. Contexto
Centro: Agenda Académica. Entidad externa: Estudiante. Dependencia externa: MongoDB Atlas. Flujos separados de solicitudes, respuestas, escritura y lectura. Postman es herramienta de prueba, no actor de dominio ni un frontend construido.

## 2. Funcional — Componentes UML
Componentes conceptuales: `AcademicAgendaAPI`, gestión de materias, gestión de actividades, consultas de agenda y persistencia MongoDB. Modelar interfaces o conexiones provistas/requeridas cuando correspondan, sin asignar comportamiento ficticio a componentes. `ActivityManagement` requiere validar materias; consultas de agenda acceden a actividades persistidas.

## 3. Lógica — Clases de dominio
`Subject` (id, name, code, teacher) y `Activity` (id, subjectId, title, description, type, priority, dueDate, status) con asociación 1 ↔ 0..*. Enums `ActivityType`, `Priority`, `ActivityStatus`. No incluir `Student` como entidad persistida porque el código no tiene usuarios. En la asociación, poner `1` cerca de Subject y `0..*` cerca de Activity.

## 4. Desarrollo — **Diagrama de clases en capas, NO paquetes**
Organizar visualmente por filas o columnas **Controller, Service, Repository y Model**, pero crear **clases/interfaces UML reales** (no dibujar paquetes en lugar de clases). Las capas son agrupación visual, no clases.

**Controller:** `SubjectController`, `ActivityController`, `AgendaController`.
**Service:** `SubjectService`, `ActivityService`, `AgendaService`.
**Repository:** interfaces `SubjectRepository` y `ActivityRepository`.
**Model:** `Subject`, `Activity`, 3 enums.

Dependencias de uso con dirección correcta:
- SubjectController → SubjectService; ActivityController → ActivityService; AgendaController → AgendaService.
- SubjectService → SubjectRepository y ActivityRepository.
- ActivityService → ActivityRepository y SubjectRepository.
- AgendaService → ActivityRepository.
- Los repositorios están tipados con sus modelos.

No agregar herencia entre capas ni dependencias de Repository hacia Controller. No usar un diagrama de paquetes como sustituto.

## 5. Despliegue
Nodos: equipo del evaluador (cliente Postman), Render (contenedor Docker con JAR Spring Boot) y MongoDB Atlas (cluster/BD). Enlaces: HTTPS REST/JSON y MongoDB/TLS. Representar nodos, entornos, artefactos y caminos de comunicación UML de forma coherente con la infraestructura real.

## Validación del archivo `.vpp`
- Abre en Visual Paradigm Community Edition.
- Contiene los cinco diagramas nombrados.
- Los elementos y conectores son UML nativos, seleccionables y modificables.
- Las relaciones conservan sus extremos al mover clases y componentes.
- Los nombres y dependencias coinciden con el código y esta wiki.
- Se puede cerrar y volver a abrir sin errores.

**No marcar los diagramas como entregados hasta verificar el `.vpp`.**
