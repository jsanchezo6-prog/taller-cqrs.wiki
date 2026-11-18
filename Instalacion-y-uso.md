# Instalación y uso

Guía paso a paso para ponerlo a funcionar en **Windows (PowerShell)**. En Linux o macOS cambian solo las rutas y la forma de definir variables.

## 0. Requisitos previos

- **Java 17 o superior**: comprobar con `java -version`.
- **Apache Kafka 3.9.x** descomprimido en una ruta corta, por ejemplo `C:\kafka`.
- **Cuenta gratuita en [Neon](https://neon.tech)**.
- Este repositorio clonado o descargado.

## 1. Base de datos en la nube (Neon)

1. Entrar a Neon y crear un proyecto (por ejemplo `taller-cqrs`). Anotar el nombre de la base (por defecto `neondb`).
2. En el panel del proyecto abrir **Connect** y **desmarcar "Pooled connection"** (para que el host no contenga `-pooler`).
3. Copiar el host, el usuario y la contraseña. Con esos datos se arma la URL JDBC:

   ```
   jdbc:postgresql://<HOST>/<BASE>?sslmode=require
   ```

   Ejemplo: `jdbc:postgresql://ep-cool-name-123456.us-east-2.aws.neon.tech/neondb?sslmode=require`
4. Abrir el **SQL Editor** de Neon, pegar el contenido de `db/init.sql` y ejecutarlo. Crea los esquemas `command_schema` y `query_schema`:

   ```sql
   CREATE SCHEMA IF NOT EXISTS command_schema;
   CREATE SCHEMA IF NOT EXISTS query_schema;
   ```

Las tablas las crea Hibernate solas la primera vez que arranca cada servicio.

## 2. Variables de entorno

1. Copiar `scripts/variables.ps1.example` como `scripts/variables.ps1` y reemplazar los valores por los de Neon.
2. En **cada ventana de PowerShell** donde se arranque un servicio, ejecutar desde la raíz del repositorio:

   ```powershell
   . .\scripts\variables.ps1
   ```

`variables.ps1` está en `.gitignore`: **no subas tus credenciales a GitHub**.

## 3. Kafka

### Opción A: instalación local en Windows

Una sola vez, formatear el almacenamiento (en `config\kraft\server.properties` conviene cambiar `log.dirs` por `C:/kafka/kafka-logs`):

```powershell
cd C:\kafka
$id = java -cp "C:\kafka\libs\*" kafka.tools.StorageTool random-uuid
java -cp "C:\kafka\libs\*" kafka.tools.StorageTool format -t $id -c C:\kafka\config\kraft\server.properties
```

Arrancar el broker y **dejar esa ventana abierta**:

```powershell
java -Xmx1G -Xms1G "-Dkafka.logs.dir=C:/kafka/logs" "-Dlog4j.configuration=file:C:/kafka/config/log4j.properties" -cp "C:\kafka\libs\*" kafka.Kafka C:\kafka\config\kraft\server.properties
```

Debe aparecer `Kafka Server started`.

> Se arranca con `java -cp` en vez de `kafka-server-start.bat` porque en Windows el `.bat` falla con el error *"La línea escrita es demasiado larga"* al armar el classpath.

### Opción B: Docker (si está instalado)

```powershell
docker compose up -d
```

### Si los clientes están en otras máquinas

En `server.properties` del broker, cambiar a la IP real de la máquina que corre Kafka:

```properties
advertised.listeners=PLAINTEXT://192.168.1.50:9092,CONTROLLER://localhost:9093
```

Y en los clientes usar `KAFKA_BOOTSTRAP=192.168.1.50:9092`. Hay que abrir el puerto 9092 en el firewall.

## 4. Arrancar el servidor

Dos ventanas de PowerShell, una por servicio. En cada una, primero cargar las variables (paso 2).

**Ventana 1: command-service (puerto 8620)**

```powershell
cd servidor\command-service
.\mvnw.cmd spring-boot:run
```

**Ventana 2: query-service (puerto 8622)**

```powershell
cd servidor\query-service
.\mvnw.cmd spring-boot:run
```

La primera vez Maven descarga dependencias y tarda unos minutos. Esperar a ver `Started CommandServiceApplication` y `Started QueryServiceApplication`.

Verificar los puertos:

```powershell
netstat -ano | findstr ":8620 :8622"
```

## 5. Arrancar la aplicación cliente

El cliente es un proyecto aparte. Se compila una vez:

```powershell
cd cliente-consola
.\mvnw.cmd -q package
```

Y se ejecuta (una ventana por estación):

```powershell
java -jar target\cliente-consola.jar
```

Pide el nombre de la estación (por ejemplo `recepcion`). Valores configurables por variable de entorno (todos opcionales):

| Variable | Por defecto |
|---|---|
| `API_COMMAND_URL` | `http://localhost:8620` |
| `API_QUERY_URL` | `http://localhost:8622` |
| `KAFKA_BOOTSTRAP` | `localhost:9092` |
| `CLIENTE_NOMBRE` | se pregunta al iniciar |

## 6. Cómo se usa: demostración del broadcast

1. Abrir **dos clientes** en dos ventanas: `recepcion` y `mecanico`.
2. En `recepcion`, opción **1** y registrar una orden (placa `ABC123`, cliente `Maria Gomez`).
3. En `mecanico` aparece **sin tocar nada**: `>>> [BROADCAST] OrdenCreada | placa ABC123 ...`. Eso es el broadcast.
4. En `mecanico`, opción **3**: la orden aparece listada (viene de `query-service`). Copiar su `id`.
5. En `mecanico`, opción **2**: cambiar el estado a `EN_REPARACION`. En `recepcion` aparece la notificación.
6. Probar un retroceso (`RECIBIDA` otra vez): el servidor responde `409` y el cliente muestra el motivo.
7. Verificar en Neon, en el SQL Editor:

   ```sql
   SELECT * FROM command_schema.ordenes;
   SELECT * FROM query_schema.ordenes_vista;
   ```

   La orden debe estar en las dos tablas con el mismo `id` y `estado`.

### Demostrar el desacoplamiento (CQRS)

1. Detener `query-service` (Ctrl+C).
2. Crear dos órdenes desde un cliente: **siguen funcionando**.
3. Volver a arrancar `query-service`: al iniciar procesa lo pendiente y las dos órdenes aparecen en el listado.

## 7. Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| `Port 8620 was already in use` | Hay otra instancia corriendo. `Get-Process java`, o buscar el PID con `netstat -ano \| findstr :8620` y `Stop-Process -Id <PID> -Force`. |
| La app se apaga al arrancar con `PSQLException` | Revisar `DB_URL`, `DB_USER`, `DB_PASSWORD`. Debe llevar `?sslmode=require`. Verificar que se cargó `variables.ps1` **en esa ventana**. |
| `schema "command_schema" does not exist` | Falta ejecutar `db/init.sql` en Neon. |
| Primera conexión lenta o con timeout | Neon suspende la base si está inactiva. Reintentar. |
| `Connection to node -1 could not be established` | Kafka no está corriendo o `KAFKA_BOOTSTRAP` es incorrecto. |
| Kafka: `Address already in use: bind` (9093) | Ya hay un Kafka corriendo. Usar ese o detenerlo antes. |
| El cliente no recibe notificaciones | Verificar `KAFKA_BOOTSTRAP` y, si es otra máquina, `advertised.listeners`. |
| `GET /ordenes` devuelve `[]` justo después de crear | Consistencia eventual: esperar un par de segundos y repetir. |
| `405 Method Not Allowed` | Se usó el puerto equivocado (escribir en 8620, leer en 8622). |
