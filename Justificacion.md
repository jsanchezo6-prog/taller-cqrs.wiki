# Justificación de la solución

Esta página explica **qué se implementó, por qué, en qué parte del código y cómo se usa**.

## 1. Pila de mensajería: Apache Kafka

**Qué es.** Un registro de eventos distribuido: los mensajes se guardan en *topics* divididos en *particiones* y cada consumidor lleva su propia posición de lectura.

**Por qué se eligió.**

| Necesidad del problema | Lo que ofrece Kafka |
|---|---|
| Varios consumidores independientes del mismo evento (servicio de lectura + todas las estaciones) | Los *consumer groups* permiten que cada grupo reciba el flujo completo |
| Que query-service pueda caerse y no perder datos | Kafka retiene los mensajes; al volver, lee desde donde quedó (`auto-offset-reset=earliest` para el primer arranque) |
| Orden de los cambios de una misma orden de servicio | Misma clave ⇒ misma partición ⇒ orden garantizado |
| Escalar la lectura | Más réplicas con el mismo `group.id` se reparten las particiones |

**Alternativas consideradas.** RabbitMQ también sirve para colas y *fan-out*, pero borra el mensaje una vez entregado, así que no se puede reconstruir el modelo de lectura releyendo el historial. Para este proyecto se prefirió Kafka por ese *replay* y porque es el estándar para arquitecturas dirigidas por eventos.

**Dónde está en el código.**

- Productor: `OrdenCommandService.publicar` y `application.properties` de command-service.
- Topic: `KafkaTopicConfig` (3 particiones).
- Consumidor: `OrdenQueryService.alRecibirEvento` (anotación `@KafkaListener`).

**Cómo se usa.** Se levanta un broker (ver [Instalación y uso](Instalacion-y-uso)); el topic se crea solo al arrancar command-service.

## 2. Patrón CQRS (Command Query Responsibility Segregation)

**Qué es.** Separar el modelo que **cambia** el estado (commands) del que **lo consulta** (queries).

**Por qué se eligió.**

- Las escrituras tienen reglas de negocio (por ejemplo, no retroceder el estado); las lecturas solo necesitan velocidad. Cada lado se diseña para lo suyo.
- Se pueden **escalar y desplegar por separado**: muchas consultas no frenan el registro de órdenes.
- Si el servicio de lectura falla, la escritura sigue funcionando (RNF-01).
- Permite que el modelo de lectura se reconstruya releyendo los eventos.

**Costo asumido: consistencia eventual.** Tras crear una orden, el `GET` puede tardar un instante en mostrarla. Es el precio de desacoplar los dos lados, y para un taller es aceptable.

**Dónde está en el código.**

| Lado | Proyecto | Clases clave |
|---|---|---|
| Command | `servidor/command-service` | `OrdenCommandController` (POST/PUT), `OrdenCommandService`, entidad `Orden` |
| Query | `servidor/query-service` | `OrdenQueryController` (GET), `OrdenQueryService`, entidad `OrdenVista` |

Cada proyecto tiene su propio modelo, su propio repositorio y su propio esquema de base de datos.

**Cómo se usa.** Escribir siempre contra el puerto **8620** y leer siempre contra el **8622**.

## 3. Broadcast

**Qué es.** Que un mensaje llegue a **todos** los clientes conectados, no a uno solo.

**Cómo se logra con Kafka.** Un mensaje se entrega a **un** consumidor por *consumer group*. Entonces:

- `query-service` usa un `group.id` **fijo** → el evento lo procesa una sola instancia (cola de trabajo).
- Cada cliente de consola genera un `group.id` **único** → cada cliente es su propio grupo y recibe el evento completo (difusión).

**Dónde está en el código.** `NotificacionesListener`, constructor: `GROUP_ID_CONFIG = "cliente-" + nombre + "-" + uuid`.

**Cómo se usa.** Abrir dos o más clientes: al crear una orden en uno, en los demás aparece una línea `>>> [BROADCAST] ...` sin hacer nada.

## 4. PostgreSQL en la nube (Neon)

**Por qué se eligió.**

- El enunciado exige que la base esté en la nube y sea PostgreSQL.
- Neon es PostgreSQL real, tiene capa gratuita, no pide tarjeta y se conecta con una URL JDBC estándar.
- Cualquier miembro del equipo o el docente puede conectarse sin instalar nada local.

**Cómo se organiza.** Un solo proyecto Neon con dos esquemas: `command_schema` (escritura) y `query_schema` (lectura). Así los modelos quedan separados dentro de la misma instancia. Como cada servicio lee su propia variable `DB_URL`, también se puede apuntar cada uno a una base distinta sin cambiar código.

**Dónde está en el código.** `@Table(schema = "command_schema")` en `Orden` y `@Table(schema = "query_schema")` en `OrdenVista`; credenciales por variables de entorno en `application.properties`.

**Cómo se usa.** Crear el proyecto en Neon, ejecutar `db/init.sql` y definir `DB_URL`, `DB_USER` y `DB_PASSWORD`.

## 4.1 Seguridad de las credenciales

Las contraseñas **no están en el repositorio**: se leen del entorno y el archivo `scripts/variables.ps1` está en `.gitignore`. La conexión usa `sslmode=require`.

## 5. Spring Boot

Se eligió porque integra Kafka (`spring-kafka`), JPA y REST con poca configuración, y es la tecnología vista en el curso. `mvnw` evita tener que instalar Maven.

## 6. Cliente de consola separado

**Por qué.** El enunciado pide una aplicación cliente aparte del servidor. Es un proyecto Maven independiente (`cliente-consola`) sin dependencias de Spring: solo habla con el servidor por HTTP y escucha Kafka. Se eligió consola porque es lo más ligero para demostrar el broadcast: se abren varias ventanas y se ven las notificaciones en paralelo.

## 7. Decisiones de diseño en detalle

| Decisión | Motivo |
|---|---|
| Id de orden = UUID generado en command | No depende de una secuencia de la base y viaja intacto en el evento |
| Clave del mensaje = id de la orden | Garantiza el orden de los eventos de una misma orden |
| `acks=all` en el productor | El mensaje se confirma solo cuando el broker lo guardó |
| `ErrorHandlingDeserializer` | Un mensaje ilegible no bloquea el consumo |
| `save` por id en query | Idempotencia: reprocesar un evento no duplica filas |
| `auto.offset.reset=latest` en clientes | Un cliente nuevo ve solo lo nuevo; el historial lo trae con la opción *Listar* |

## 8. Limitaciones conocidas y mejoras

Es importante ser claros con lo que **no** resuelve este proyecto:

1. **Doble escritura.** Command guarda en la base y luego envía a Kafka. Si el envío falla justo después de guardar, el evento se pierde. La solución profesional es el patrón **Outbox** (guardar el evento en una tabla dentro de la misma transacción y publicarlo aparte).
2. **Un solo broker de Kafka** (1 réplica). En producción serían 3 brokers con replicación.
3. **Sin autenticación ni autorización** en la API ni en Kafka.
4. **Sin cola de mensajes fallidos (DLQ)**: los mensajes ilegibles solo se descartan con un aviso en el log.
5. **Los clientes remotos necesitan acceso al broker.** Con Kafka local, solo los equipos de la misma red lo ven. Una alternativa es un Kafka administrado en la nube.
