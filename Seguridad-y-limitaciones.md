# Seguridad y limitaciones

## Nivel de seguridad de la versión 1.0
Este sistema es un **prototipo académico** de una agenda compartida. La API no implementa autenticación ni autorización. Por tanto, **cualquier persona que conozca la URL pública puede consultar, crear, cambiar y eliminar registros**. No utilizar datos personales reales ni exponerlo como producto para estudiantes.

## Medidas presentes
- El acceso a la API en Render utiliza HTTPS.
- La conexión MongoDB Atlas puede establecerse por TLS según el cliente/URI SRV.
- La variable `MONGODB_URI` se configura fuera del código en el entorno.
- DTOs con Jakarta Validation protegen algunos tipos y longitudes de entrada.
- El proceso Docker final se ejecuta como usuario no root.
- Atlas tiene lista de IPs autorizadas.

## Riesgos y límites conocidos
| Riesgo | Estado | Efecto |
|---|---|---|
| Ausencia de usuarios/JWT | No implementado | No hay separación ni privacidad de datos |
| API pública con endpoints mutables | Presente | Cambios externos no autorizados a la agenda compartida |
| Uso de rangos IP compartidos de Render | Configuración actual | La IP no identifica de manera exclusiva el servicio; las credenciales siguen siendo esenciales |
| URI/contraseña en historial o captura | Ocurrió durante configuración | Rotación de secretos recomendada; no republicar logs sensibles |
| Consultas `findAll()` en memoria | Implementado | Escalabilidad limitada con muchos documentos |
| No hay paginación ni rate limiting | No implementado | Riesgo de abuso/carga |
| `LocalDate.now()` sin zona horaria de negocio | Implementado | Posibles diferencias de vencimiento cerca de medianoche |
| Sin transacciones ni control de concurrencia | No implementado | Riesgos en carreras de lectura/escritura |
| Falta de verificación integral de endpoints | Pendiente | No existe evidencia completa de regresión |

## Controles mínimos de operación
1. Mantener las credenciales solo en variables de entorno.
2. Rotar contraseñas reveladas y actualizar Render.
3. Evitar `0.0.0.0/0` en Atlas salvo necesidad temporal justificada; utilizar rangos del servicio.
4. Usar datos ficticios para la demostración.
5. Revisar errores en los logs de Render, especialmente fallos de autenticación y acceso a Atlas.

## Mejoras posteriores (no implementadas)
Autenticación por usuario, autorización por propiedad de recursos, CORS restrictivo cuando exista frontend, paginación, consultas MongoDB eficientes, límites de solicitudes, auditoría de cambios, pruebas de integración y observabilidad. Registrar estas ideas como mejoras futuras, no como logros ya realizados.
