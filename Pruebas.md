# Pruebas

Casos de prueba manuales. En la columna **Resultado** se anota `OK` o `FALLA`, y en **Evidencia** se pega la captura (arrastrar la imagen al editor de la wiki).

| ID | Requerimiento | Pasos | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|---|---|
| CP-01 | RF-01 | `POST /ordenes` con placa y cliente | `201`, estado `RECIBIDA`, trae `id` | | |
| CP-02 | RF-01 | `POST /ordenes` sin `placa` | `400` | | |
| CP-03 | RF-02 | `PUT /ordenes/{id}/estado` con `EN_REPARACION` | `200`, estado actualizado | | |
| CP-04 | RF-02 | Repetir `PUT` con `RECIBIDA` | `409`, no cambia | | |
| CP-05 | RF-02 | `PUT` con estado `XYZ` | `400` | | |
| CP-06 | RF-02 | `PUT` con un id inexistente | `404` | | |
| CP-07 | RF-03 | `GET /ordenes` en el puerto 8622 | Lista con la orden creada | | |
| CP-08 | RF-03 | `GET /ordenes?estado=LISTA` | Solo órdenes en `LISTA` | | |
| CP-09 | RF-04 | `GET /ordenes/{id}` | La orden; `404` si no existe | | |
| CP-10 | RF-05, RF-06 | Crear orden y consultar `query_schema.ordenes_vista` en Neon | Aparece el mismo registro | | |
| CP-11 | RF-07 | Dos clientes abiertos; crear orden en uno | El otro muestra `[BROADCAST]` sin intervención | | |
| CP-12 | RF-07 | Tres clientes abiertos; cambiar un estado | Los tres muestran la notificación | | |
| CP-13 | RNF-01 | Detener query-service; crear 2 órdenes | Command sigue respondiendo `201` | | |
| CP-14 | RNF-01, RNF-03 | Reiniciar query-service | Procesa lo pendiente y las 2 órdenes aparecen, sin duplicados | | |
| CP-15 | RF-09 | Revisar las tablas en el panel de Neon | Hay datos en ambos esquemas | | |
| CP-16 | RNF-05 | Buscar contraseñas en el repo (`git grep -i password`) | Solo aparece `${DB_PASSWORD}`, ningún valor real | | |
| CP-17 | RF-08 | Ejecutar el cliente sin tener el código del servidor | Funciona: solo necesita HTTP y Kafka | | |

## Cómo anotar la evidencia

- Capturas de las ventanas de los dos clientes mostrando el `[BROADCAST]`.
- Captura del SQL Editor de Neon con las dos tablas.
- Captura de la respuesta `409` del retroceso de estado.
