# Backend, API y Microservicio Worker

[← Frontend y UI/UX](Frontend-y-UI-UX) · [Siguiente: Base de datos →](Base-de-datos)

La lógica de negocio se divide ahora en dos servicios Node.js 22 (ESM) con inicialización OpenTelemetry previa mediante `node --import ./telemetry.js index.js`:
1. **`store-catalog-api` (`application/`):** API HTTP en el puerto `8080`.
2. **`store-worker` (`worker/`):** consumidor asíncrono de RabbitMQ con servidor de sondas en el puerto `8081`.

---

## 1. Endpoints de la API (`application/index.js`)

| Método y Ruta | Comportamiento | Códigos HTTP | Trazabilidad (`X-Request-Trace` / W3C) |
|---|---|---|---|
| `GET /` | Metadatos del servicio y rutas disponibles | `200` | `lb -> web -> app-lb -> app-node` |
| `GET /health` | Compatibilidad Docker Compose: ejecuta `SELECT 1` (MariaDB) y `ping` (MongoDB); reporta estado de Redis vía `redis.isReady` | `200`, `503` | Añade `galera-proxy`, `mongodb replica set` |
| `GET /healthz` | Liveness probe para Kubernetes (sin dependencias externas) | `200` | Incluye cabeceras `traceparent` y `x-trace-id` |
| `GET /readyz` | Readiness probe para Kubernetes: verifica MariaDB + MongoDB y reporta estado de `redis` y `rabbitmq` (`available`/`degraded`/`disabled`) | `200`, `503` | Incluye objeto `dependencies` |
| `GET /products/cheapest` | Consulta caché `store:products:cheapest` en Redis (`250 ms` timeout). En miss o fallo, consulta los 10 productos más baratos en MariaDB y escribe en Redis (`EX 60`). Si no pudo guardar en Redis y RabbitMQ está listo, publica `catalog.refresh` | `200`, `503` | Indica `redis (cache hit/miss/unavailable)` y `galera-proxy` |
| `POST /cache/clear` | Elimina únicamente `store:products:cheapest` en Redis y publica evento `catalog.changed` (`refresh: true`) en RabbitMQ | `200`, `503` | `redis (delete catalog cache)`, `rabbitmq (catalog.changed)` |
| `POST /catalog/refresh` | Publica evento `catalog.refresh` en RabbitMQ para precargar caché desde el worker | `202`, `503` | `rabbitmq (catalog.refresh)` |
| `GET /products/{sku}/reviews` | Lee hasta 50 reseñas recientes en MongoDB (`store_reviews.product_reviews`) ordenadas por `createdAt: -1` | `200`, `503` | Añade `mongodb` |
| `POST /products/{sku}/reviews` | Valida `Content-Type: application/json`, tamaño `<= 16 KiB`, `reviewer` (1–80), `rating` entero (1–5), `comment` (1–1000) y existencia del `sku` en MariaDB. Genera `eventId` (desde cabecera `Idempotency-Key` o `randomUUID()`) y publica en `reviews.created` | `202`, `400`, `404`, `413`, `415`, `503` | `galera-proxy (product lookup) -> rabbitmq (reviews.created)` |

### Ejemplo de respuesta `POST /products/ST-001/reviews` (`202 Accepted`)

```json
{
  "status": "queued",
  "queue": "reviews.created",
  "eventId": "9f8c2f3e-...",
  "sku": "ST-001",
  "reviewer": "Ana",
  "rating": 5,
  "comment": "Excelente calidad",
  "createdAt": "2026-12-02T06:00:00.000Z"
}
```

---

## 2. Integración con RabbitMQ (`application/rabbitmq.js` y `worker/`)

### Topología declarativa (`worker/topology.js` y `deploy/platform/rabbitmq/topology.yaml`)
* **Exchanges durables:**
  * `store.events` (`topic`)
  * `store.dlx` (`direct`)
* **Quorum Queues con Dead-Lettering (`x-delivery-limit: 5`):**
  * `reviews.created` → DLX `store.dlx` (`reviews.dlq`)
  * `catalog.changed` → DLX `store.dlx` (`catalog.dlq`)
  * `catalog.refresh` → DLX `store.dlx` (`catalog.dlq`)
  * `reviews.dlq` y `catalog.dlq` (`x-queue-type: quorum`)

### Publicador resiliente (`application/rabbitmq.js`)
* Usa `confirmChannel` (`persistent: true`, `contentType: "application/json"`, `messageId: eventId`) e inyecta headers W3C (`traceparent`, `tracestate`).
* Reconexión automática con *backoff* exponencial (`1s` hasta `30s`).
* Si RabbitMQ cae, la API devuelve `503` controlado en `POST /reviews` y `POST /catalog/refresh` sin tumbar el proceso ni fallar `/healthz`.

### Consumidor Worker (`worker/index.js` y `worker/handlers.js`)
* **Extracción de contexto distribuido:** `runInExtractedContext()` normaliza cabeceras AMQP, extrae `traceparent` y abre un span `SpanKind.CONSUMER` (`<queueName> process`) por mensaje.
* **Control de errores y reintentos:**
  * `PermanentMessageError` (JSON inválido o esquema inválido) ejecuta `channel.nack(msg, false, false)` enviando inmediatamente a DLQ.
  * Errores transitorios ejecutan `channel.nack(msg, false, true)` hasta alcanzar `x-delivery-limit: 5`, tras lo cual RabbitMQ los mueve a la DLQ correspondiente.
* **Idempotencia y Cache Stampede:**
  * `handleReviewCreated`: `updateOne({ eventId }, { $setOnInsert: review }, { upsert: true })` con índice único `{ eventId: 1 }` en MongoDB y captura de código `11000`.
  * `handleCatalogRefresh`: adquiere lock distribuido `catalog:refresh:lock` (`NX EX`), consulta MariaDB y guarda `store:products:cheapest` con TTL `60s`.
* **Sondas HTTP (`:8081`):** `GET /healthz` (proceso vivo) y `GET /readyz` (verifica RabbitMQ conectado, `SELECT 1` en MariaDB, `ping` en MongoDB y `redis.ping()` en Redis Sentinel).
