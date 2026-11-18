# Referencia de la API

El servidor expone **dos APIs REST**, una por lado de CQRS.

## Command service: `http://localhost:8620`

### Crear una orden

`POST /ordenes`  ·  Header `Content-Type: application/json`

```json
{
  "placa": "ABC123",
  "cliente": "Maria Gomez",
  "descripcion": "Cambio de aceite"
}
```

Respuesta `201 Created`:

```json
{
  "id": "b0c1a6c8-3c36-4b8e-9d0f-6b8f3b7a1e55",
  "placa": "ABC123",
  "cliente": "Maria Gomez",
  "descripcion": "Cambio de aceite",
  "estado": "RECIBIDA",
  "creadaEn": "2026-11-18T18:30:00Z",
  "actualizadaEn": "2026-11-18T18:30:00Z"
}
```

| Código | Cuándo |
|---|---|
| 201 | Orden creada |
| 400 | Falta `placa` o `cliente` |

### Cambiar el estado

`PUT /ordenes/{id}/estado`

```json
{ "estado": "EN_REPARACION" }
```

Estados válidos: `RECIBIDA`, `EN_REPARACION`, `LISTA`, `ENTREGADA`.

| Código | Cuándo |
|---|---|
| 200 | Estado actualizado |
| 400 | Estado desconocido |
| 404 | No existe la orden |
| 409 | Intento de retroceder o repetir el estado |

## Query service: `http://localhost:8622`

| Método y ruta | Descripción |
|---|---|
| `GET /ordenes` | Todas las órdenes, las más recientes primero |
| `GET /ordenes?estado=LISTA` | Filtradas por estado |
| `GET /ordenes/{id}` | Una orden (`404` si no existe) |

## Ejemplos con PowerShell

```powershell
# Crear
$body = @{ placa="ABC123"; cliente="Maria Gomez"; descripcion="Cambio de aceite" } | ConvertTo-Json
$orden = Invoke-RestMethod -Method Post -Uri http://localhost:8620/ordenes -ContentType "application/json" -Body $body
$orden.id

# Cambiar estado
$b = @{ estado="EN_REPARACION" } | ConvertTo-Json
Invoke-RestMethod -Method Put -Uri "http://localhost:8620/ordenes/$($orden.id)/estado" -ContentType "application/json" -Body $b

# Consultar
Invoke-RestMethod -Uri http://localhost:8622/ordenes
```

> Una `GET` al puerto 8620 o una `POST` al 8622 responde `405 Method Not Allowed`: es CQRS funcionando, cada puerto hace una sola cosa.
