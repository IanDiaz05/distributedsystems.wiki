# Mejoras Técnicas, Optimizaciones y Correcciones

[← Nuevas implementaciones](Nuevas-implementaciones) · [Siguiente: Frontend y UI/UX →](Frontend-y-UI-UX)

Esta página resume las optimizaciones arquitectónicas y las correcciones de estabilización aplicadas en el proyecto, especialmente durante el despliegue sobre el clúster real **K3s de 3 nodos (`store-k3s`)** entre noviembre y diciembre de 2026.

---

## 1. Optimizaciones de Resiliencia en Capa de Datos y Aplicación

| Área | Problema previo | Solución implementada | Beneficio |
|---|---|---|---|
| **Caché Redis (`application/catalog-cache.js`)** | Un error de Redis rompía la consulta `/products/cheapest`; la cola offline podía acumular comandos colgados | Timeout de **250 ms** por comando mediante `Promise.race`, límite de **64 operaciones pendientes**, pausa automática si hay timeouts y fallback directo a MariaDB | Degradación elegante: nunca convierte una caída de caché en un error HTTP 500/503 |
| **Protección *Cache Stampede* (`worker/handlers.js`)** | Múltiples misses simultáneos saturaban MariaDB | `handleCatalogRefresh` usa lock distribuido `SET catalog:refresh:lock <workerId> NX EX` (y verifica propiedad antes de `DEL`) | Coalescencia de refrescos concurrentes bajo carga |
| **Consistencia de lectura en Redis (`data-config.js`)** | Lecturas en réplicas asíncronas podían devolver datos obsoletos tras `DEL` | `masterPoolSize: 1`, `replicaPoolSize: 0` en Sentinel | Evita *stale reads* después de invalidaciones manuales o eventos `catalog.changed` |
| **Escritura de reseñas (`application/index.js`, `worker/handlers.js`)** | Escritura síncrona directa a MongoDB acoplaba latencia HTTP al estado del primario | Publicación a RabbitMQ con *confirm channel* (`202 Accepted`), idempotencia con `eventId` (`updateOne` + `upsert` + manejo `E11000`) y `PermanentMessageError` directo a `reviews.dlq` | Desacoplamiento, tolerancia a picos y reintentos seguros sin duplicados |
| **Acceso SQL a Galera (`deploy/platform/data-tier/mariadb.yaml`)** | Conexión directa a `galera1` (sin failover) | `MaxScale` (`rw-router`, puerto `3306`) en K3s y `galera-proxy` (HAProxy + `check-galera.sh` en Compose) | Enrutamiento automático solo hacia nodos Galera `Primary` y `Synced` |

---

## 2. Correcciones de Estabilización en Kubernetes, GitOps y CI/CD

### GitOps y Automatización de Imágenes
* **Política numérica con timestamp UTC (`37f71a9`, `.github/workflows/release.yml`, `clusters/*/image-automation.yaml`):**
  * *Problema:* los tags alfabéticos `sha-<short>` hacían que `ImagePolicy` ordenara léxicamente y dejara `api`/`web` clavados en commits antiguos.
  * *Corrección:* `release.yml` genera tags `sha-YYYYMMDDHHMMSS-<short_sha>` y `ImagePolicy` extrae `$ts` con orden numérico ascendente.
* **Prevención de bucles infinitos de build (`4f18b55`, `.github/workflows/release.yml`):**
  * *Problema:* cada commit automático de Flux (`chore(prod): update store image tags`) en `deploy/overlays/prod/kustomization.yaml` volvía a disparar `release.yml`.
  * *Corrección:* agregado `paths-ignore: ["deploy/overlays/**", "docs/**"]` en el trigger `push` de `release.yml`.
* **Timeouts ampliados en Flux (`9048fd4`, `clusters/prod/`):** incremento de timeouts de reconciliación (`15m` en `platform-observability`, `10m` en `store-apps`) para evitar falsos fallos mientras HelmReleases pesadas completan arranque.

### Almacenamiento, Red y Scheduling Multi-Nodo
* **Longhorn en K3s v1.37 (`ce26f39`, `deploy/platform/longhorn/longhorn.yaml`):** ajuste de `csi.kubeletRootDir` a `/var/lib/kubelet` para compatibilidad con K3s `v1.37.2+k3s1`.
* **Scheduling seguro en clúster heterogéneo (`b7f4a00`, `ec32f18`, `deploy/`):**
  * `workstation-8gb` (8 GiB, sin discos Longhorn) lleva taint `role=transient-worker:NoSchedule`.
  * Solo `web`, `api`, `worker` y DaemonSets toleran dicho taint; los PVCs Longhorn (Galera, MongoDB, RabbitMQ, LGTM, Wazuh) usan afinidad preferida hacia `desktop` (`zone-a`).
* **Traefik sobre Tailscale (`b7f4a00`, `clusters/prod/infrastructure.yaml`):** dado que el L2 ARP de MetalLB no cruza `tailscale0`, se eliminan los objetos `store-dev-pool`/`store-dev-l2` en `prod` y se publica Traefik mediante `externalIPs: ["100.123.61.16"]` en `desktop`.
* **Separación de dominios Ingress (`c302b52`, `deploy/base/ingress.yaml`):** separación explícita de `store.local`, `api.store.local` y `grafana.store.local` para evitar colisiones de enrutamiento y respetar orígenes del SPA.

---

## 3. Correcciones Críticas en Servicios de Plataforma

### MariaDB Galera y Redis Sentinel
* **Sonda `startupProbe` para SST en Galera (`c91b380`, `deploy/platform/data-tier/mariadb.yaml`):**
  * *Problema:* el `startupProbe` por defecto mataba con `SIGKILL` al pod `mariadb-galera-1` mientras ejecutaba transferencia de estado (`mariabackup` SST), dejando al *donor* desincronizado.
  * *Corrección:* ampliación a `initialDelaySeconds: 20`, `periodSeconds: 10`, `failureThreshold: 60` (10 min de ventana) y `livenessProbe` con `failureThreshold: 40`.
* **Nombre de monitor Sentinel (`9048fd4`, `deploy/base/configmap.yaml`):** Spotahome `redis-operator` siempre registra el clúster en Sentinel como `mymaster` (independientemente del nombre del CR `catalog-cache`). Se actualizó `REDIS_MASTER_NAME: mymaster` en K8s manteniendo `catalog-cache` en Compose.

### Frontend Nginx + OpenTelemetry
* **Build multi-stage unprivileged con `ngx_otel_module` (`ecbb213`, `web/Dockerfile`):**
  * *Problema:* la imagen `nginx:1.27-alpine-otel` corría como `root`, mientras `nginxinc/nginx-unprivileged:1.27-alpine` no incluía el módulo OTel.
  * *Corrección:* etapa 1 extrae `ngx_otel_module.so` y sus bibliotecas compartidas vía `ldd`; etapa 2 las copia sobre `nginxinc/nginx-unprivileged:1.27-alpine` corriendo como `USER nginx` en `:8080`.
* **Resolución DNS dinámica para `/otel/` (`web/nginx.conf.template`):** `ngx_otel_module` usa hostname sustituido por `envsubst` en `otel_exporter`, mientras `location /otel/` usa `resolver 10.43.0.10` (CoreDNS K3s) y mapeo `$otel_http_upstream` con fallback `error_page 502 503 504 =204` para no romper la UI si el collector aún no está listo.

### Stack LGTM (Observabilidad)
* **Permisos de escritura en Mimir 2.15 (`154b641`, `2e65a48`, `deploy/platform/observability/mimir.yaml`):** Mimir como UID `10001` fallaba intentando escribir `metrics-activity.log` en directorio solo lectura; se configuró `activity_tracker.filepath: /data/metrics-activity.log` e initContainer de permisos sobre `/data`.
* **Recursos del agente OTel (`154b641`, `04ea24f`, `otel-collector.yaml`):** ajuste de requests/limits para que `DaemonSet/otel-collector-agent` programe sin quedar `Pending` en `workstation-8gb` y soporte carga de recolección en `worker`.
* **Alineación de URLs y nombres de servicio (`290a47c`, `b19b691`, `grafana.yaml`, `dashboards.yaml`):** corrección de URLs internas (`observability-loki`, `observability-tempo`, `mimir:8080/prometheus`), nombre del servicio de Grafana y consultas PromQL del dashboard `Store Overview`.

### Wazuh SIEM 4.9.2
* **Alineación integral (`f3f5934`, `9eda078`, `dfe9dfb`, `0d5a0cc` en `deploy/platform/wazuh/`):**
  * Corrección de imágenes oficiales `4.9.2` (`wazuh/wazuh-indexer:4.9.2`, `wazuh/wazuh-manager:4.9.2`, `wazuh/wazuh-dashboard:4.9.2` y agente Debian `4.9.2-1`).
  * Claves privadas en formato **PKCS8** (`encoding: PKCS8` en `certs.yaml`) exigidas por OpenSearch/Wazuh Indexer y ajustes de permisos en volúmenes/certificados.
  * Saneamiento de `WAZUH_MANAGER_PORT` en `agent-daemonset.yaml` (Kubernetes inyecta `tcp://<ip>:1514` como variable de entorno del `Service`, lo que rompía `<port>` en `ossec.conf`; el entrypoint fuerza puerto numérico `1514` y protocolo `tcp`).
