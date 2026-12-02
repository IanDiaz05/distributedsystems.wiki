# Frontend y UI/UX (`web/`)

[← Mejoras técnicas](Mejoras-tecnicas) · [Siguiente: Backend y API →](Backend-y-API)

La capa de presentación está compuesta por tres variantes de sitio estático (`web/site1/`, `web/site2/`, `web/site3/`) con recursos compartidos (`web/catalog.js`, `web/catalog.css`) servidos por **Nginx unprivileged (`1.27-alpine`)** con instrumentación **OpenTelemetry**.

---

## 1. Experiencia de Usuario y Componentes Visuales

Archivos involucrados: `web/site1/index.html` (y equivalentes `site2`, `site3`), `web/catalog.css`, `web/catalog.js`.

### Secciones principales de la interfaz
1. **API Explorer interactivo (`#api-explorer-title`):**
   * Selector `<select id="api-endpoint">` para consultar en vivo:
     * `GET /products/cheapest`
     * `GET /products/ST-001/reviews`
     * `GET /`
     * `GET /health`
   * Botón **Query endpoint** (`#query-api`) y botón **Clear Redis catalog cache** (`#clear-cache`, envía `POST /api/cache/clear`).
   * Panel de estado (`role="status"`), pipeline visual de saltos (`#api-trace`) y visor JSON formateado (`<pre id="api-result" aria-live="polite">`).
2. **Live Request Traces (`#request-flow-title`):**
   * Muestra de forma visual el recorrido real de cada petición (`#products-trace` y `#reviews-trace`) combinando el `traceId` W3C (`w3c-trace:<traceId>`) y los saltos de infraestructura de la cabecera `X-Request-Trace`.
3. **Catálogo y Reseñas:**
   * Carga paralela inicial (`Promise.all([loadProducts(), loadReviews()])`) de los 10 productos más económicos y las reseñas de `ST-001`.

### Diseño y CSS (`web/catalog.css`)
* Tipografía del sistema (`system-ui, sans-serif`), ancho máximo centrado (`64rem`) y bloques `<pre>` con fondo `#f3f5f7`.
* **Componente `.pipeline`:** lista Flexbox que representa cada nodo/servicio atravesado como una tarjeta azul (`#e8f1fb`, borde `#9bb9d8`) conectada por flechas horizontales (`\2192`). En pantallas pequeñas (`@media (max-width: 38rem)`), el flujo cambia automáticamente a columna vertical con flechas descendentes (`\2193`).

---

## 2. Instrumentación OpenTelemetry en Navegador y Nginx

### Telemetría en el cliente (`web/catalog.js`)
Cada llamada HTTP del navegador pasa por `tracedFetch(url, options)`:
1. Genera un `traceId` (16 bytes hex) y `spanId` (8 bytes hex) usando `crypto.getRandomValues`.
2. Inyecta la cabecera W3C **`traceparent: 00-${traceId}-${spanId}-01`**.
3. Mide inicio/fin en nanosegundos (`performance.timeOrigin + performance.now()`) y envía de forma asíncrona (`keepalive: true`) un payload OTLP/HTTP JSON (`service.name: "store-web-browser"`) hacia **`/otel/v1/traces`**.
4. Si la exportación falla, el error se silencia para no degradar la experiencia de la tienda.

### Proxy e Instrumentación Nginx (`web/nginx-main.conf`, `web/nginx.conf.template`, `web/Dockerfile`)
* **`web/nginx-main.conf`:** carga `ngx_otel_module.so` y define `log_format json_otel` con campos JSON estructurados (`timestamp`, `trace_id`, `span_id`, `parent_id`, `status`, `request_time`, `upstream_addr`).
* **`web/nginx.conf.template`:**
  * Configura `otel_exporter` hacia `${OTEL_COLLECTOR_GRPC}` (`otel-collector-gateway.observability.svc.cluster.local:4317`) y `otel_service_name "store-web"`.
  * En `location /api/`: activa `otel_trace on`, `otel_trace_context propagate`, añade atributos (`http.route`, `web.node`), reenvía `X-Web-Node $hostname` y expone `X-Trace-ID $otel_trace_id` al cliente.
  * En `location /otel/`: reescribe y proxea hacia `${OTEL_COLLECTOR_HTTP}` (`:4318`) devolviendo `204` (`@otel_unavailable`) si el collector no responde.
* **Contenedor multi-stage (`web/Dockerfile`):** extrae `ngx_otel_module.so` de `nginx:1.27-alpine-otel` y lo ejecuta dentro de `nginxinc/nginx-unprivileged:1.27-alpine` como usuario no-root `nginx` en el puerto `8080`.

---

## 3. Pendiente en Frontend

* Según `PLATFORM-MIGRATION-PLAN.md` y `docs/CHECKPOINT-FASES-3-6-7-8.md`, queda pendiente sustituir la generación manual de `traceparent` + payload OTLP artesanal y la cabecera `X-Request-Trace` por `@opentelemetry/sdk-trace-web` si se requiere instrumentación automática completa del ciclo de vida del navegador.
