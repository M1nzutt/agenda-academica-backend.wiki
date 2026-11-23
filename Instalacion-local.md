# Instalación y ejecución local

## Requisitos
- JDK 21 (comprobado en Windows con Eclipse Temurin).
- Maven accesible como `mvn`.
- VS Code o IDE Java equivalente.
- MongoDB Atlas y usuario de base de datos; alternativamente MongoDB local en `localhost:27017`.
- Acceso a terminal PowerShell (comandos ilustrados para Windows).

## Compilar
Desde la carpeta que contiene `pom.xml`:
```powershell
java -version
mvn -version
mvn clean package
```
La construcción se verificó previamente con `BUILD SUCCESS`; hay dos clases de prueba en `src/test/java/.../service`.

## Configurar Atlas sin publicar secretos
La aplicación lee `spring.data.mongodb.uri` de la variable de entorno `MONGODB_URI`. El valor por defecto apunta a MongoDB local. Para Atlas, la URI debe incluir **un nombre de base de datos**, por ejemplo `/agenda_academica`.

En PowerShell:
```powershell
$env:MONGODB_URI = Read-Host 'Pega la URI de MongoDB (no la compartas)'
```
Al solicitarlo, pega una URI con la forma `mongodb+srv://USUARIO:CLAVE@HOST/agenda_academica` (sin comillas). Si la contraseña incluye caracteres reservados de URL, usa codificación porcentual o restablécela de forma segura. Evita poner una URI con contraseña en un comando escrito en el historial, en capturas o en Git.

## Ejecutar
```powershell
mvn spring-boot:run
```
El proceso **debe permanecer ejecutándose** en la terminal. Por defecto escucha en puerto 8080. En otra terminal:
```powershell
Invoke-RestMethod http://localhost:8080/actuator/health
Invoke-RestMethod http://localhost:8080/api/subjects
```

## Errores habituales ya encontrados
| Síntoma | Causa observada | Corrección |
|---|---|---|
| `mvn` no se reconoce | Maven no estaba en PATH | Instalar Maven y agregar su carpeta `bin` a PATH |
| `Connection strings must start...` | URI incompleta o mal asignada | Verificar que empiece por `mongodb://` o `mongodb+srv://` |
| `Database name must not be empty` | Falta `/agenda_academica` en URI | Añadir base lógica tras `.mongodb.net/` |
| `bad auth` / error 8000 | Credenciales rechazadas | Restablecer usuario/contraseña en Atlas y actualizar variable |
| `Database name is too long` | La URI mezcló segmentos de credenciales y nombre DB | Corregir separadores `:`, `@`, `/` |
| `HTTP 500` en Render | Puede ser error de acceso a MongoDB | Revisar los logs del momento del fallo, no solo `Live` |

## Comprobación de persistencia
Crear una materia por `POST /api/subjects` y consultarla por `GET /api/subjects`. Si vuelve a aparecer con `id`, la escritura/lectura se confirmó; un `UP` de Actuator por sí solo no lo prueba.
