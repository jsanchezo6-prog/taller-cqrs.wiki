# Requerimientos

## 1. Problema y contexto

En un taller automotriz, la recepción registra las órdenes de servicio y los mecánicos las van avanzando. Hoy cada estación consulta por su cuenta y nadie se entera a tiempo de los cambios. Se necesita un sistema donde **todas las estaciones vean los cambios al instante** y donde registrar órdenes no se bloquee porque alguien esté consultando.

## 2. Actores

| Actor | Descripción |
|---|---|
| Estación de recepción | Crea órdenes y las entrega al cliente |
| Estación de mecánico | Cambia el estado de las órdenes en las que trabaja |
| Cualquier estación | Consulta órdenes y recibe notificaciones en vivo |

Cada estación es una instancia de la **aplicación cliente de consola**.

## 3. Requerimientos funcionales

| ID | Requerimiento | Componente |
|---|---|---|
| RF-01 | Crear una orden con placa, cliente y descripción. Queda en estado `RECIBIDA`. | command-service |
| RF-02 | Cambiar el estado de una orden siguiendo el flujo `RECIBIDA → EN_REPARACION → LISTA → ENTREGADA`. No se permite retroceder ni repetir un estado. | command-service |
| RF-03 | Listar las órdenes, con filtro opcional por estado. | query-service |
| RF-04 | Consultar una orden por su id. | query-service |
| RF-05 | Cada creación o cambio de estado se publica como evento en Kafka. | command-service |
| RF-06 | Los eventos actualizan el modelo de lectura sin intervención del usuario. | query-service |
| RF-07 | **Broadcast**: todos los clientes conectados reciben en vivo cada evento. | cliente-consola + Kafka |
| RF-08 | La aplicación cliente es independiente del servidor y se comunica solo por HTTP y Kafka. | cliente-consola |
| RF-09 | Los datos se guardan en PostgreSQL en la nube. | ambos servicios |

## 4. Requerimientos no funcionales

| ID | Requerimiento | Cómo se cumple |
|---|---|---|
| RNF-01 | **Desacoplamiento**: si query-service se cae, command-service sigue registrando órdenes. | Comunicación asíncrona por Kafka |
| RNF-02 | **Consistencia eventual**: la lectura puede tardar unos segundos en reflejar una escritura. | Es un efecto aceptado de CQRS (ver [Justificación](Justificacion)) |
| RNF-03 | **Idempotencia**: procesar dos veces el mismo evento no duplica datos. | `save` por id en query-service |
| RNF-04 | **Orden de eventos por orden de servicio**. | La clave del mensaje es el id de la orden |
| RNF-05 | **Seguridad de credenciales**: nada de contraseñas en el repositorio. | Variables de entorno; `scripts/variables.ps1` en `.gitignore` |
| RNF-06 | **Conexión cifrada a la base de datos**. | `sslmode=require` en la URL de Neon |
| RNF-07 | **Tolerancia a mensajes dañados**: un mensaje ilegible no detiene el consumo. | `ErrorHandlingDeserializer` |
| RNF-08 | **Portabilidad**: corre en Windows, Linux o macOS con Java 17. | Maven Wrapper incluido |
| RNF-09 | **Escalabilidad de lectura**: se pueden levantar varias réplicas de query-service. | Mismo `group.id`: Kafka reparte las particiones |

## 5. Restricciones y supuestos

- Lenguaje: Java 17. Framework: Spring Boot 3.3.5.
- Mensajería: Apache Kafka 3.9 (un solo broker, modo KRaft, sin Zookeeper).
- Base de datos: PostgreSQL en **Neon** (nube).
- Sin autenticación de usuarios (alcance académico). Se menciona como mejora futura.
- Kafka corre en una máquina accesible por los clientes. Para clientes en otras máquinas hay que ajustar `advertised.listeners` (ver [Instalación y uso](Instalacion-y-uso)).

## 6. Requerimientos del entorno

| Herramienta | Versión | Para qué |
|---|---|---|
| Java (JDK) | 17 o superior | Compilar y ejecutar servidor y cliente |
| Apache Kafka | 3.9.x | Pila de mensajería |
| Cuenta de Neon | gratuita | PostgreSQL en la nube |
| Maven | No hace falta instalarlo | Cada proyecto trae `mvnw` |
| Postman / Talend / curl | Cualquiera | Probar la API (opcional) |

## 7. Trazabilidad

| Requerimiento | Dónde se implementa |
|---|---|
| RF-01, RF-02 | `OrdenCommandService.crear` y `cambiarEstado` |
| RF-03, RF-04 | `OrdenQueryController` y `OrdenQueryService` |
| RF-05 | `OrdenCommandService.publicar` |
| RF-06, RNF-03 | `OrdenQueryService.alRecibirEvento` |
| RF-07 | `NotificacionesListener` (group único por cliente) |
| RF-08 | Carpeta `cliente-consola`, proyecto Maven aparte |
| RF-09, RNF-05, RNF-06 | `application.properties` + variables de entorno |
