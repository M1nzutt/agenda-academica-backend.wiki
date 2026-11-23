# Despliegue — Docker, Render y MongoDB Atlas

## Vista física
**Cliente HTTP** → HTTPS → **API Spring Boot en Render** → MongoDB/TLS → **MongoDB Atlas**.

El repositorio GitHub almacena el código y el Dockerfile. Render aloja **la aplicación**, mientras Atlas aloja **la base de datos**. No existe un segundo despliegue de MongoDB en Render.

## Componentes y estado
| Componente | Plataforma | Estado comprobado |
|---|---|---|
| Código | GitHub `Mlnzutt/agenda-academica-backend` | Push a rama `main` observado |
| Imagen/servicio | Render, Docker, plan Free | Mensaje `Your service is live` observado |
| Base de datos | MongoDB Atlas, cluster `AgendaAcademica` | Lectura y escritura locales; lectura desde Render confirmada |
| API pública | `https://agenda-academica-backend-bz64.onrender.com` | `/api/subjects` devolvió JSON después de corregir URI |

## Dockerfile real (resumen)
1. `maven:3.9-eclipse-temurin-21` compila el proyecto (`-DskipTests package`).
2. `eclipse-temurin:21-jre` ejecuta el JAR final.
3. El proceso usa el usuario `agenda` sin privilegios de root.
4. `ENTRYPOINT` inicia `java -jar /app/app.jar`.

El Dockerfile declara `EXPOSE 8080`, pero la aplicación respeta la variable `PORT` proporcionada por Render; en los registros se observó Tomcat escuchando en 10000.

## Variables requeridas
| Variable | Responsable | Uso |
|---|---|---|
| `MONGODB_URI` | Render Environment | Conectar a Atlas, con usuario/contraseña y `/agenda_academica` |
| `PORT` | Render (automática) | Puerto del proceso HTTP |

**Nunca** subir `MONGODB_URI` a README, Git o wiki. Si una clave se mostró en capturas, **rotarla** en Atlas y actualizar Render.

## Configuración de Red
Atlas limita acceso por lista de IP. En el proceso se autorizaron los rangos de salida indicados por Render: `74.220.49.0/24` y `74.220.57.0/24`. Estos rangos eran los expuestos para el servicio durante la configuración; **pueden cambiar**, por lo que deben consultarse de nuevo en `Connect → Outbound IP Addresses` si la conexión vuelve a fallar. No son direcciones exclusivas del proyecto.

## Procedimiento reproducible
1. Crear un cluster gratuito en Atlas y usuario de base de datos.
2. Configurar acceso de red únicamente para IPs necesarias.
3. Copiar URI SRV, incorporar el nombre `/agenda_academica` y codificar caracteres especiales si aplica.
4. Conectar repositorio `main` a Render como Web Service Docker.
5. Elegir región US East compatible con Atlas; Root Directory vacío.
6. Seleccionar instancia Free si procede y añadir `MONGODB_URI` como secreto.
7. Desplegar, observar `Live` y verificar `/actuator/health`.
8. Ejecutar **una consulta real** de `/api/subjects` para comprobar MongoDB.
9. Probar un flujo CRUD con datos ficticios de demostración.

## Limitaciones operativas del plan Free
El proceso puede suspenderse por inactividad y tener inicio lento. El despliegue exitoso no significa disponibilidad continua ni capacidad productiva. Evitar almacenar datos privados en una API sin autenticación.

## Incidentes registrados y resolución
- **500 inicial:** Atlas bloqueaba IPs de Render; se añadieron rangos de salida.
- **500 posterior con `bad auth`:** se revisaron/restablecieron las credenciales del usuario MongoDB.
- **500 posterior con `Database name is too long`:** se detectó URI mal estructurada; se corrigió el segmento de base de datos.
- **Verificación final:** `GET /api/subjects` desde Render devolvió el registro de prueba previamente guardado.

## Criterio de verificación del despliegue
`Live` + aplicación iniciada + consulta con datos desde Render. Los dos primeros sin el tercero no acreditan acceso completo a la base de datos.
