# Caso de estudio

## 1. Contexto del problema
Durante un periodo académico un estudiante maneja distintas materias, cada una con entregas, exámenes y proyectos. Es frecuente mantener esas fechas en distintas fuentes: apuntes, mensajes, chats y anuncios de clases. Esta dispersión dificulta recordar compromisos, priorizar actividades y conocer qué está pendiente.

La dificultad principal no consiste en resolver las tareas, sino en **centralizar información mínima y consultarla de forma ordenada**.

## 2. Problema identificado
Se requiere una herramienta que relacione cada compromiso con una materia, conserve su fecha límite, indique el estado de ejecución y permita reconocer retrasos. Un registro aislado de tareas sin relación con las materias impide analizar adecuadamente la carga académica.

## 3. Solución propuesta
Desarrollar una API REST denominada **Agenda Académica Estudiantil**, orientada a:
- Organizar materias con nombre, código y docente.
- Registrar actividades tipo tarea, examen o proyecto con descripción, prioridad y fecha.
- Relacionar cada actividad con una materia existente.
- Consultar y filtrar actividades sin perder su relación académica.
- Marcar avance mediante estados y obtener un resumen de seguimiento.

La API no tiene interfaz visual propia. Los consumidores usan clientes HTTP (por ejemplo, Postman). Los datos se persisten en MongoDB Atlas y el backend se aloja en Render.

## 4. Objetivo general
Construir y desplegar una API REST que permita gestionar materias y actividades académicas, aplicando programación orientada a objetos, arquitectura por capas y persistencia NoSQL.

## 5. Objetivos específicos
1. Implementar operaciones de creación, lectura, actualización y eliminación de materias.
2. Implementar operaciones de creación, lectura, actualización y eliminación de actividades académicas.
3. Validar que una actividad pertenezca a una materia existente.
4. Proporcionar clasificación, prioridad, fechas y control de estados.
5. Ofrecer consultas de agenda cronológica y resumen de actividades.
6. Persistir datos en MongoDB con Spring Data MongoDB.
7. Desplegar la API en Render, configurar secretos y demostrar su funcionamiento.
8. Representar la solución con cinco vistas UML desarrolladas en Visual Paradigm.

## 6. Actor y usuarios previstos
**Actor funcional:** estudiante que consume la API para gestionar su propia planificación. **Actor técnico para la sustentación:** docente/evaluador que utiliza Postman o un cliente HTTP. En esta versión no existe gestión de identidad: todos los consumidores autorizados a acceder a la URL comparten los mismos registros.

## 7. Ejemplo de uso
Un estudiante registra `Arquitectura de Software` (código `ARQ101`) y crea una actividad `Entrega del proyecto final`, tipo `PROJECT`, prioridad `HIGH`, fecha `2026-11-26`. El sistema verifica la materia, registra la actividad inicialmente como `PENDING` y permite consultarla en la agenda. Tras finalizarla, una operación cambia el estado a `COMPLETED`. El resumen disminuye el contador de pendientes y aumenta el de completadas.

Este recorrido fue probado localmente. La lectura de la materia también fue comprobada desde Render.

## 8. Alcance de la entrega
**Dentro:** API REST, gestión de materias, gestión de actividades, filtros, agenda, resumen, errores HTTP, validación de entradas, base de datos remota, despliegue, documentación y vistas de arquitectura. **Fuera:** interfaz web o móvil, cuentas de usuario, autenticación, roles, notas académicas, horarios semanales, notificaciones, importación de calendarios, IA y colaboración multiusuario.

## 9. Justificación tecnológica
Java y Spring Boot permiten separar los endpoints de la lógica de negocio; Spring Data MongoDB proporciona repositorios para colecciones; MongoDB Atlas aloja los datos sin operar un servidor propio; Docker facilita ejecutar la misma aplicación en Render. Esta combinación es apropiada para demostrar integración de componentes sin ampliar innecesariamente el alcance.

## 10. Resultado esperado
API accesible por HTTPS, con persistencia real, operaciones reproducibles y documentación coherente con el código. La disponibilidad en nube no equivale a certificar seguridad o confiabilidad de un producto comercial: se trata de un prototipo académico.
