# Taller CQRS: pila de mensajería con Kafka

Proyecto de la materia **Sistemas Distribuidos**. Es un sistema de **órdenes de servicio de un taller automotriz** que usa:

- **CQRS**: un servicio que escribe (*command*) y otro que lee (*query*), cada uno con su propio modelo.
- **Apache Kafka** como pila de mensajería entre los dos servicios y hacia los clientes.
- **Broadcast**: cada vez que una orden se crea o cambia de estado, **todas** las estaciones conectadas se enteran en vivo.
- **PostgreSQL en la nube (Neon)** como base de datos.
- Una **aplicación cliente de consola**, separada del servidor.

## Contenido de la wiki

| Página | Qué responde |
|---|---|
| [Requerimientos](Requerimientos) | Qué debe hacer el sistema (funcionales, no funcionales, restricciones) |
| [Arquitectura](Arquitectura) | Cómo está armado, diagramas y flujo de un mensaje |
| [Justificación](Justificacion) | Por qué se eligió cada tecnología y **en qué parte del código** se implementa |
| [Instalación y uso](Instalacion-y-uso) | Cómo ponerlo a funcionar y cómo se usa, paso a paso |
| [Referencia de la API](Referencia-API) | Endpoints, JSON de ejemplo y códigos de respuesta |
| [Pruebas](Pruebas) | Casos de prueba y evidencias |

## Resumen en una imagen

```mermaid
flowchart LR
    C1[Cliente consola 1] -->|HTTP POST/PUT| CMD[command-service :8620]
    C2[Cliente consola 2] -->|HTTP GET| QRY[query-service :8622]
    CMD -->|escribe| DBW[(Postgres Neon<br/>command_schema)]
    CMD -->|evento| K{{Kafka<br/>ordenes-eventos}}
    K -->|group query-service| QRY
    QRY -->|upsert| DBR[(Postgres Neon<br/>query_schema)]
    K -.->|broadcast: group único por cliente| C1
    K -.->|broadcast: group único por cliente| C2
```

## Repositorio

```
servidor/command-service   Lado escritura (puerto 8620)
servidor/query-service     Lado lectura (puerto 8622)
cliente-consola            Aplicación cliente (separada del servidor)
db/init.sql                Crea los esquemas en Postgres
scripts/                   Plantilla de variables de entorno
docs/wiki/                 Páginas de esta wiki
```
