# Nuevas Implementaciones

[← Tecnologías](Tecnologias) · [Siguiente: Mejoras técnicas →](Mejoras-tecnicas)

Este documento detalla todas las funcionalidades incorporadas en el repositorio desde la línea base en Docker Compose hasta la plataforma distribuida actual en Kubernetes, alineadas con `PLATFORM-MIGRATION-PLAN.md` y `docs/CHECKPOINT-FASES-3-6-7-8.md`.

---

## 1. Infraestructura como Código y Despliegue en K3s (Fases 0, 1 y 2)

### Módulos Terraform (`infra/terraform/`)
Se estructuró una arquitectura modular con entornos separados en `infra/terraform/envs/dev` y `infra/terraform/envs/prod`:
* **`modules/k3s-nodes`:** aprovisiona clúster local con Minikube (`dev`) o configura topología y etiquetas de zona en K3s (`prod`). En Minikube ajusta CoreDNS y límites `inotify`.
* **`modules/network`:** parametriza CIDRs de pods/servicios y rangos MetalLB.
* **`modules/storage`:** configura el aprovisionamiento de almacenamiento persistente (`driver.longhorn.io` en `prod`).
* **`modules/flux-bootstrap`:** integra el bootstrap de FluxCD mediante provider oficial (opcional por variable `enable_flux_bootstrap`).

### Workloads y Red en Kubernetes (`deploy/`)
* **Base de aplicación (`deploy/base/`):** `Deployment` y `Service` para `web`, `api` y `worker`, `ConfigMap/store-apps-config`, `Ingress`, `Middleware`, `HPA`, `PDB` y `NetworkPolicy`.
* **Overlays (`deploy/overlays/dev` y `prod`):** separación por entorno con secretos cifrados con SOPS (`data-tier-credentials.enc.yaml`) y marcadores `$imagepolicy` para actualización automática de tags.
* **Almacenamiento replicado (`deploy/platform/longhorn/`):** despliegue de Longhorn `1.13.0` con `StorageClass/store-replicated` restringido a nodos con disco (`desktop` y `debian`).

---

## 2. GitOps con FluxCD y Automatización de Imágenes (Fases 4 y 5)

### Reconciliación declarativa (`clusters/dev/` y `clusters/prod/`)
* **`infrastructure.yaml`:** cadena ordenada mediante `dependsOn` para `platform-operators`, `platform-cert-manager`, `platform-pki`, `platform-longhorn`, `platform-data-tier`, `platform-rabbitmq`, `platform-observability` y `platform-security`.
* **`apps.yaml`:** despliega `store-apps` una vez listos los servicios de datos, mensajería y PKI.
* **`image-automation.yaml`:** define `ImageRepository`, `ImagePolicy` (política numérica sobre timestamp UTC `^sha-(?P<ts>[0-9]{14})-[0-9a-f]{7,40}$`) e `ImageUpdateAutomation` (`fluxcdbot`) para actualizar automáticamente `deploy/overlays/prod/kustomization.yaml`.
* **`notifications.yaml`:** alertas Flux para las Kustomizations de infraestructura y aplicación.

### Pipelines GitHub Actions (`.github/workflows/`)
* **`ci.yml`:** en cada PR a `main` valida sintaxis JS (`node --check`), construye las 3 imágenes (`store-api`, `store-worker`, `store-web`), ejecuta escaneo de vulnerabilidades con **Trivy** y valida renderizado `kubectl kustomize` de los 7 overlays/plataformas.
* **`release.yml`:** en push a `main` (ignorando `deploy/overlays/**` y `docs/**`) compila y publica imágenes en **GHCR**, genera artefactos **SBOM SPDX** (`store-sboms`) y firma con **Cosign**.
* **`terraform.yml`:** ejecuta `terraform fmt -check`, `terraform validate` (`dev` y `prod`), `tflint` y `checkov`.

---

## 3. Mensajería Asíncrona con RabbitMQ y Microservicio `worker/` (Fase 3)

### Clúster RabbitMQ (`deploy/platform/rabbitmq/`)
* **`rabbitmq-cluster.yaml`:** `RabbitmqCluster/store-rabbitmq` con 3 réplicas, almacenamiento `2Gi` (`store-replicated`), `cluster_partition_handling = pause_minority`, `default_queue_type = quorum`, plugins `rabbitmq_management` y `rabbitmq_prometheus`, y `PodDisruptionBudget` (`minAvailable: 2`).
* **`topology.yaml`:** define mediante `ConfigMap/rabbitmq-topology` (`definitions.json`) y `Job/rabbitmq-bootstrap` los exchanges `store.events` (`topic`) y `store.dlx` (`direct`), las colas quorum `reviews.created`, `catalog.changed`, `catalog.refresh` (con `x-delivery-limit: 5`) y las colas de errores `reviews.dlq` y `catalog.dlq`. Además, sincroniza dinámicamente el secreto `store-apps/rabbitmq-credentials` sin exponer credenciales en Git.

### Nuevo microservicio `worker/` (`ghcr.io/iandiaz05/store-worker`)
* Consume de forma concurrente (`WORKER_PREFETCH=10`) las tres colas operativas:
  1. **`reviews.created`:** valida el esquema, realiza `updateOne(..., { $setOnInsert: review }, { upsert: true })` en MongoDB usando `eventId` para garantizar idempotencia (capturando también race conditions `E11000`). Errores permanentes (`PermanentMessageError`) van directo a `reviews.dlq` (`nack(msg, false, false)`).
  2. **`catalog.changed`:** borra claves en Redis master y opcionalmente dispara `catalog.refresh`.
  3. **`catalog.refresh`:** adquiere un lock distribuido en Redis (`SET catalog:refresh:lock <workerId> NX EX`) para evitar *cache stampedes*, consulta MariaDB y precarga la caché (`TTL 60s`).
* Expone servidor HTTP en `:8081` con `/healthz` y `/readyz` (verificando RabbitMQ, MariaDB, MongoDB y Redis).

---

## 4. Observabilidad Distribuida OpenTelemetry + LGTM (Fase 6)

* **Instrumentación end-to-end (`web/`, `application/`, `worker/`):**
  * **Navegador (`web/catalog.js`):** genera `traceparent` W3C por petición y exporta spans a `/otel/v1/traces`.
  * **Nginx (`web/nginx-main.conf`, `nginx.conf.template`):** usa `ngx_otel_module.so` para propagar contexto, registrar `json_otel` y responder con `X-Trace-ID`.
  * **API y Worker (`telemetry.js`):** inicializan `@opentelemetry/sdk-node` con auto-instrumentación HTTP, MySQL, MongoDB, Redis y AMQP, propagando contexto W3C en las cabeceras de mensajes RabbitMQ (`messaging.system = rabbitmq`).
* **Pipeline OTel Collector (`deploy/platform/observability/otel-collector.yaml`):**
  * `DaemonSet/otel-collector-agent`: recolecta logs de `/var/log/pods` (namespaces `store-apps`, `messaging`, `data-tier`, `security`) y métricas del host (`hostmetrics`) en los 3 nodos.
  * `Deployment/otel-collector-gateway`: aplica `memory_limiter`, `k8sattributes` y `batch`; realiza scrape Prometheus a `store-rabbitmq-server-{0..2}:15692` y exporta trazas a **Tempo**, métricas a **Mimir** y logs a **Loki**.
* **Visualización y Alertas (`grafana.yaml`, `dashboards.yaml`):** datasources correlacionados (Mimir ↔ Tempo ↔ Loki), dashboard `Store Overview` (`distributed-store-overview`) con métricas RED y RabbitMQ, y reglas de alerta para DLQs no vacías, backlog > 100 mensajes y tasa de errores 5xx > 5%.

---

## 5. Seguridad y Auditoría en Profundidad (Fase 7)

* **PKI y TLS (`deploy/platform/pki/`, `deploy/base/ingress.yaml`):** `ClusterIssuer/store-ca-issuer` emite `Certificate/store-tls` cubriendo `store.local`, `api.store.local`, `localhost` y la IP Tailscale `100.123.61.16`.
* **Traefik Hardening (`deploy/base/middlewares.yaml`):** rate limiting (`100 req/min` web, `60 req/min` API) y cabeceras HSTS, `nosniff`, `frameDeny`, XSS y `Referrer-Policy`.
* **SIEM Wazuh 4.9.2 (`deploy/platform/wazuh/`):**
  * PKI interna con `cert-manager` (`certs.yaml`).
  * `Job/wazuh-credentials-init` para generar `Secret/wazuh-credentials` en runtime sin contraseñas en Git.
  * `wazuh-indexer`, `wazuh-manager` (FIM, `vulnerability-detection`, `rootcheck`, SCA y reglas locales `100100`–`100102` para eventos K8s/Traefik 429/DLQ), `wazuh-dashboard` (`https://wazuh.store.local`) y `DaemonSet/wazuh-agent` montando `/host/etc`, `/host/var/log` y `/host/var/lib/rancher/k3s/server/logs/audit.log` en solo lectura.

---

## 6. Resiliencia, Caos y Runbooks (Fase 8)

* **Scripts de failover (`scripts/chaos/`):** automatizan caída y recuperación de Galera (`01`), MongoDB primario (`02`), Redis master (`03`), nodo RabbitMQ (`04`) y desconexión controlada del nodo `debian` (`05-simulate-debian-disconnect.sh` para demo en clase).
* **Runbooks operativos (`docs/runbooks/`):** 6 guías paso a paso para despliegue/GitOps, rollback, pérdida de nodo, failover/backup de datos, backlog/DLQ y respuesta a incidentes en Wazuh.

---

## 7. Estado: Implementado vs. Pendiente

| Estado | Elementos verificados en el proyecto |
|---|---|
| **Implementado en código y manifiestos** | Módulos Terraform, manifiestos Kustomize (`base`, `dev`, `prod`, `platform/*`), FluxCD `dev`/`prod`, CI/CD (`ci.yml`, `release.yml`, `terraform.yml`), `store-rabbitmq`, microservicio `worker/`, API asíncrona + `/healthz` + `/readyz`, instrumentación OTel web/API/worker, stack LGTM, Wazuh SIEM 4.9.2, scripts `scripts/chaos/` y `docs/runbooks/`. |
| **Pendiente / Backlog (`CHECKPOINT-FASES-3-6-7-8.md`, `BACKLOG.md`, `ToDo.md`)** | • Promoción de `prod` por SemVer `vX.Y.Z` (actualmente `prod` sigue tags `sha-*` en `main`).<br>• Respaldo/restauración automatizada de MariaDB/MongoDB (Velero + MinIO + pruebas periódicas de restore).<br>• Exporters dedicados de MariaDB y Redis para `cache hit rate` y salud Galera en Grafana.<br>• Alertas SLO *burn-rate* multi-ventana y migración de `nagios/architecture.cfg` a checks externos HTTPS/TLS/K8s API.<br>• `kubeconform` en `ci.yml`, `terraform plan/apply` con backend S3 en `terraform.yml`, Kyverno para verificación `cosign`, PSA `restricted` + `readOnlyRootFilesystem` en `store-apps`, ACL en Redis, autenticación de API, habilitación de `audit-log-path` en `desktop` y reemplazo completo de `X-Request-Trace` por `@opentelemetry/sdk-trace-web`.<br>• Reparar `application/data-ha.test.js` (4 casos rotos por ESM) y re-ejecutar `scripts/chaos/run-all-failover-tests.sh` en vivo. |
