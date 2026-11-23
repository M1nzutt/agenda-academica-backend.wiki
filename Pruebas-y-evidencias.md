# Plan de pruebas y evidencias

## Alcance de las pruebas realizadas
**Local observado en la conversación:** `mvn clean package` → `BUILD SUCCESS`; arranque de Spring Boot; `GET /actuator/health` → `UP`; creación de materia (con id); listado de materia; creación de actividad asociada; resumen inicial total=1, pending=1, completed=0, overdue=0; PATCH a COMPLETED; resumen posterior total=1, pending=0, completed=1, overdue=0.

**Producción observada:** Render reportó `Live`; después de corregir credenciales y URI, `GET /api/subjects` devolvió la materia `Arquitectura de Software` con el mismo id consultado localmente.

No afirmar que *todos* los endpoints se ejecutaron en producción: solo se verificó expresamente el listado de materias.

## Matriz de casos (resultado, no solo intención)
| ID | Caso | Resultado esperado | Evidencia |
|---|---|---|---|
| CP-01 | Compilar con Maven | BUILD SUCCESS | **Aprobado local** |
| CP-02 | Health check local | `UP` | **Aprobado local** |
| CP-03 | Crear materia válida | 201 y id | **Aprobado local** |
| CP-04 | Listar materias | Aparece materia | **Aprobado local y Render** |
| CP-05 | Crear actividad vinculada | 201, subjectId correcto, PENDING | **Aprobado local** |
| CP-06 | Resumen inicial | total=1, pending=1 | **Aprobado local** |
| CP-07 | Cambiar estado a COMPLETED | Respuesta con COMPLETED | **Aprobado local** |
| CP-08 | Resumen después del cambio | completed=1, pending=0 | **Aprobado local** |
| CP-09 | Actualizar materia | 200 y persistencia | Pendiente |
| CP-10 | Borrar materia con actividad | 409 y conserva materia | Pendiente |
| CP-11 | Borrar materia sin actividad | 204 | Pendiente |
| CP-12 | Buscar materia/actividad inexistente | 404 | Pendiente |
| CP-13 | Enviar formulario inválido | 400 | Pendiente |
| CP-14 | Filtrar por subjectId/status/type | Solo registros coincidentes | Pendiente |
| CP-15 | Ordenar agenda por fecha | Orden creciente | Pendiente |
| CP-16 | Actividad vencida no completada | overdue aumenta | Pendiente |
| CP-17 | Actualizar actividad | 200 y cambios persistidos | Pendiente |
| CP-18 | Eliminar actividad | 204 y desaparece | Pendiente |
| CP-19 | Repetir flujo de actividades en Render | CRUD remoto | Pendiente |

## Pruebas automatizadas incluidas
- `AgendaServiceTest.java`: prueba lógica de resumen con datos simulados.
- `ActivityServiceTest.java`: comprueba creación de actividad pendiente con repositorios simulados.

El `BUILD SUCCESS` confirma que la ejecución de Maven culminó; no se adjuntó en esta wiki un reporte independiente de cobertura de pruebas. El Dockerfile compila con `-DskipTests`, así que **el despliegue por Docker no equivale a ejecutar automáticamente el suite**.

## Ejemplo de prueba negativa importante
**Eliminar una materia con actividades existentes:**
1. Crear una materia de prueba.
2. Crear una actividad asociada a la materia.
3. Solicitar `DELETE /api/subjects/{id}`.
4. Esperar HTTP 409 y el mensaje `No se puede eliminar una materia que tiene actividades`.
5. Comprobar que ambas entidades permanecen.

## Recomendaciones de evidencias de entrega
Capturar consola de Maven, health, solicitudes y respuestas de Postman, listado de documentos en Atlas, Render en estado Live, respuesta JSON desde URL pública y archivo `.vpp` abierto en Visual Paradigm. Ocultar credenciales, URI y direcciones sensibles antes de compartir capturas.
