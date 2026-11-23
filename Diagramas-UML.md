# Vistas de arquitectura UML — Diagramas finalizados

**Estado:** Las cinco vistas UML están finalizadas y publicadas en GitHub. Se incluyen sus imágenes JPG y el proyecto nativo editable [`[Agenda_Academica.vpp](https://github.com/M1nzutt/agenda-academica-backend/blob/main/docs/Agenda_Academica.vpp)`](https://github.com/M1nzutt/agenda-academica-backend/blob/main/docs/Agenda_Academica.vpp), elaborado en Visual Paradigm.

Los diagramas representan la arquitectura de **Agenda Académica Estudiantil**, desarrollada con Java 21, Spring Boot, MongoDB Atlas y desplegada en Render.

## 1. Vista de contexto

![Vista de contexto](https://raw.githubusercontent.com/M1nzutt/agenda-academica-backend/main/docs/uml/Vista%2001%20-%20contexto%20corregida.jpg)

**Objetivo:** Mostrar cómo interactúa Agenda Académica con los elementos externos.

**Elementos principales:**
- **Estudiante:** usuario que consulta y administra información académica.
- **Agenda Académica:** sistema que procesa las solicitudes.
- **MongoDB Atlas:** servicio externo donde se almacena la información.

**Relaciones:** El estudiante envía solicitudes y recibe respuestas del sistema. Agenda Académica realiza operaciones de lectura y escritura en MongoDB Atlas.

Postman permite realizar las pruebas de la API REST, pero no representa un frontend desarrollado.

## 2. Vista funcional — Componentes UML

![Vista funcional](https://raw.githubusercontent.com/M1nzutt/agenda-academica-backend/main/docs/uml/Vista%2002%20-%20funcional.jpg)

**Objetivo:** Representar los componentes funcionales del sistema y la comunicación entre ellos.

**Componentes principales:**
- **AcademicAgendaAPI:** punto de acceso a las funcionalidades.
- **Gestión de materias:** permite registrar, consultar, actualizar y eliminar materias.
- **Gestión de actividades:** administra tareas, exámenes y proyectos académicos.
- **Consulta de agenda:** organiza las actividades y proporciona estadísticas.
- **Persistencia MongoDB:** permite acceder a la información almacenada.

**Relaciones:** Los componentes se comunican mediante interfaces proporcionadas y requeridas, representadas con la notación UML correspondiente.

La gestión de actividades requiere validar la existencia de las materias. La consulta de agenda utiliza las actividades registradas.

## 3. Vista lógica — Clases de dominio

![Vista lógica](https://raw.githubusercontent.com/M1nzutt/agenda-academica-backend/main/docs/uml/Vista%2003%20-%20logica.jpg)

**Objetivo:** Representar las entidades principales del sistema, sus atributos y relaciones.

### Clase Subject

Representa una materia académica.

**Atributos:**
- `id`: identificador único.
- `name`: nombre de la materia.
- `code`: código académico.
- `teacher`: nombre del docente.

### Clase Activity

Representa una actividad académica.

**Atributos:**
- `id`: identificador único.
- `subjectId`: identificador de la materia asociada.
- `title`: título de la actividad.
- `description`: descripción.
- `type`: tipo de actividad.
- `priority`: prioridad.
- `dueDate`: fecha de entrega.
- `status`: estado.

### Enumeraciones

- **ActivityType:** `TASK`, `EXAM`, `PROJECT`.
- **Priority:** `LOW`, `MEDIUM`, `HIGH`.
- **ActivityStatus:** `PENDING`, `IN_PROGRESS`, `COMPLETED`.

**Relación principal:** Una materia puede tener cero o muchas actividades (`0..*`), mientras que cada actividad pertenece a una sola materia (`1`).

No se incluye una clase `Student` como entidad persistente porque el backend actual no administra cuentas de usuario.

## 4. Vista de desarrollo — Diagrama de clases en capas

![Vista de desarrollo](https://raw.githubusercontent.com/M1nzutt/agenda-academica-backend/main/docs/uml/Vista%2004%20-%20desarrollo%20%28Controller%2C%20Service%2C%20Repository%2C%20Model%29.jpg)

**Objetivo:** Mostrar la organización interna del código y las dependencias entre sus clases.

El backend se organiza en cuatro capas.

### Controller

Recibe las solicitudes HTTP y devuelve las respuestas.

- `SubjectController`
- `ActivityController`
- `AgendaController`

### Service

Contiene las reglas y operaciones del sistema.

- `SubjectService`
- `ActivityService`
- `AgendaService`

### Repository

Permite consultar y almacenar información mediante Spring Data MongoDB.

- `SubjectRepository`
- `ActivityRepository`

### Model

Representa las entidades y sus tipos de datos.

- `Subject`
- `Activity`
- `ActivityType`
- `Priority`
- `ActivityStatus`

### Dependencias entre clases

- `SubjectController` → `SubjectService`
- `ActivityController` → `ActivityService`
- `AgendaController` → `AgendaService`
- `SubjectService` → `SubjectRepository`
- `SubjectService` → `ActivityRepository`
- `ActivityService` → `ActivityRepository`
- `ActivityService` → `SubjectRepository`
- `AgendaService` → `ActivityRepository`

Los repositorios utilizan los modelos correspondientes.

**Regla importante:** Antes de eliminar una materia, `SubjectService` consulta las actividades asociadas. Si existen, la operación se rechaza con HTTP `409 Conflict`.

Las capas representan una organización visual del código. Los elementos del diagrama son clases e interfaces UML, no paquetes.

## 5. Vista de despliegue

![Vista de despliegue](https://raw.githubusercontent.com/M1nzutt/agenda-academica-backend/main/docs/uml/Vista%2005%20-%20despliegue.jpg)

**Objetivo:** Representar la infraestructura donde se ejecuta Agenda Académica.

### Elementos principales

**Cliente Postman**
- Permite enviar solicitudes HTTP para probar las funcionalidades de la API.

**Render**
- Aloja el backend de Agenda Académica.
- Ejecuta la aplicación mediante Docker y Java 21.
- Contiene el artefacto JAR de Spring Boot.

**MongoDB Atlas**
- Aloja la base de datos en la nube.
- Almacena las materias y actividades registradas.

### Conexiones

- **Postman → Render:** solicitudes HTTPS y respuestas JSON.
- **Render → MongoDB Atlas:** conexión segura mediante MongoDB/TLS.
- **Artefacto JAR → Entorno Java:** relación de despliegue `«deploy»`.

**Backend desplegado:**

https://agenda-academica-backend-bz64.onrender.com/

Esta arquitectura permite acceder al sistema desde internet sin ejecutarlo localmente.

---

## 6. Verificación y consistencia

Los diagramas representan el funcionamiento del backend y mantienen coherencia con las funcionalidades implementadas.

**Aspectos comprobados:**
- Creación, consulta, actualización y eliminación de materias.
- Gestión de actividades académicas.
- Cambio de estado de actividades.
- Consulta de agenda y resumen académico.
- Filtrado de actividades.
- Validación de datos incorrectos.
- Respuestas HTTP `400`, `404` y `409`.
- Despliegue de la API en Render y conexión con MongoDB Atlas.

### Archivos del proyecto

**Proyecto UML editable:**

[[Agenda_Academica.vpp](https://github.com/M1nzutt/agenda-academica-backend/blob/main/docs/Agenda_Academica.vpp)](https://github.com/M1nzutt/agenda-academica-backend/blob/main/docs/Agenda_Academica.vpp)

**Imágenes de las cinco vistas:**

[[Carpeta de diagramas UML](https://github.com/M1nzutt/agenda-academica-backend/tree/main/docs/uml)](https://github.com/M1nzutt/agenda-academica-backend/tree/main/docs/uml)

**Documentación técnica:**

[[DIAGRAMAS_UML.md](https://github.com/M1nzutt/agenda-academica-backend/blob/main/docs/DIAGRAMAS_UML.md)](https://github.com/M1nzutt/agenda-academica-backend/blob/main/docs/DIAGRAMAS_UML.md)

**Repositorio principal:**

[[Agenda Académica Backend](https://github.com/M1nzutt/agenda-academica-backend)](https://github.com/M1nzutt/agenda-academica-backend)

---

## 7. Conclusión

Los cinco diagramas UML permiten comprender Agenda Académica desde diferentes perspectivas:

1. **Contexto:** interacción con elementos externos.
2. **Funcional:** componentes y servicios del sistema.
3. **Lógica:** entidades, atributos y relaciones.
4. **Desarrollo:** clases y organización del código.
5. **Despliegue:** infraestructura y ejecución de la aplicación.

En conjunto, documentan la arquitectura del sistema y facilitan su comprensión, mantenimiento y sustentación académica.