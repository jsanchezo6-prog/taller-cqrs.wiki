# Arquitectura

## 1. Vista general

```mermaid
flowchart TB
    subgraph Clientes["Aplicación cliente (cliente-consola)"]
        C1["Estación 1<br/>menú + escucha Kafka"]
        C2["Estación 2<br/>menú + escucha Kafka"]
    end
    subgraph Servidor["Aplicación servidor"]
        CMD["command-service :8620<br/>escribe"]
        QRY["query-service :8622<br/>lee"]
    end
    K{{"Apache Kafka<br/>topic ordenes-eventos<br/>3 particiones"}}
    subgraph Neon["PostgreSQL en la nube (Neon)"]
        W[("command_schema.ordenes")]
        R[("query_schema.ordenes_vista")]
    end
    C1 -- "POST / PUT" --> CMD
    C2 -- "GET" --> QRY
    CMD --> W
    CMD -- "publica evento" --> K
    K -- "group.id = query-service" --> QRY
    QRY --> R
    K -. "broadcast: un group.id distinto por cliente" .-> C1
    K -. "broadcast" .-> C2
```

## 2. Componentes

| Componente | Responsabilidad | Puerto |
|---|---|---|
| `command-service` | Valida reglas de negocio, guarda en el modelo de escritura y publica eventos. No responde consultas. | 8620 |
| `query-service` | Consume eventos, mantiene el modelo de lectura y responde consultas. No escribe por HTTP. | 8622 |
| Kafka | Transporta los eventos y los entrega a todos los interesados. | 9092 |
| PostgreSQL (Neon) | Almacena los dos modelos, en esquemas separados. | 5432 (SSL) |
| `cliente-consola` | Interfaz de usuario. Llama a la API y escucha eventos en vivo. | n/a |

## 3. Flujo de un mensaje: cambiar el estado de una orden

```mermaid
sequenceDiagram
    participant A as Cliente A (mecánico)
    participant CMD as command-service
    participant DB1 as Postgres (command_schema)
    participant K as Kafka
    participant Q as query-service
    participant DB2 as Postgres (query_schema)
    participant B as Cliente B (recepción)

    A->>CMD: PUT /ordenes/{id}/estado {"estado":"EN_REPARACION"}
    CMD->>CMD: valida el flujo de estados
    CMD->>DB1: UPDATE orden
    CMD->>K: evento OrdenEstadoActualizado (clave = id)
    CMD-->>A: 200 OK con la orden
    K-->>Q: entrega el evento (group query-service)
    Q->>DB2: upsert en ordenes_vista
    K-->>A: broadcast (group propio)
    K-->>B: broadcast (group propio)
    B->>B: muestra la notificación en pantalla
```

## 4. Dos formas de consumir el mismo topic

Esta es la idea central del broadcast:

| Quién | `group.id` | Efecto |
|---|---|---|
| `query-service` | **Fijo** (`query-service`) | Cada evento lo procesa **una sola** réplica. Si hay varias, se reparten las particiones. |
| Cada cliente de consola | **Único** (`cliente-<nombre>-<uuid>`) | Cada cliente es su propio grupo, así que **todos** reciben **todos** los eventos. |

## 5. Eventos

Topic: `ordenes-eventos` (3 particiones, 1 réplica). Clave del mensaje = id de la orden.

```json
{
  "eventType": "OrdenCreada",
  "orden": {
    "id": "b0c1a6c8-3c36-4b8e-9d0f-6b8f3b7a1e55",
    "placa": "ABC123",
    "cliente": "Maria Gomez",
    "descripcion": "Cambio de aceite",
    "estado": "RECIBIDA",
    "creadaEn": "2026-11-18T18:30:00Z",
    "actualizadaEn": "2026-11-18T18:30:00Z"
  },
  "ocurridoEn": "2026-11-18T18:30:00.120Z"
}
```

Tipos: `OrdenCreada` y `OrdenEstadoActualizado`.

## 6. Modelo de datos

```mermaid
erDiagram
    ORDENES_COMMAND {
        varchar id PK
        varchar placa
        varchar cliente
        varchar descripcion
        varchar estado
        timestamp creada_en
        timestamp actualizada_en
    }
    ORDENES_VISTA_QUERY {
        varchar id PK
        varchar placa
        varchar cliente
        varchar descripcion
        varchar estado
        timestamp creada_en
        timestamp actualizada_en
    }
```

Las dos tablas tienen la misma forma por simplicidad, pero **son independientes**: `command_schema.ordenes` y `query_schema.ordenes_vista`. En un caso real, la de lectura se desnormalizaría o indexaría según las consultas más frecuentes.

## 7. Estados de una orden

```mermaid
stateDiagram-v2
    [*] --> RECIBIDA
    RECIBIDA --> EN_REPARACION
    EN_REPARACION --> LISTA
    LISTA --> ENTREGADA
    ENTREGADA --> [*]
```

También se permite saltar hacia adelante (por ejemplo `RECIBIDA → LISTA`). Lo que se rechaza es retroceder o repetir.
