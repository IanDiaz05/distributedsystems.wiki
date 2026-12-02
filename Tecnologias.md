# Tecnologías y Dependencias

[← Arquitectura](Arquitectura) · [Siguiente: Nuevas implementaciones →](Nuevas-implementaciones)

A continuación se detalla el stack tecnológico real verificado en los manifiestos de despliegue, módulos Terraform, workflows de CI/CD y archivos `package.json` del repositorio.

---

## 1. Infraestructura, Orquestación y GitOps

| Categoría | Tecnología | Versión / Referencia en el repo | Ubicación |
|---|---|---|---|
| **Clúster Kubernetes** | K3s (`store-k3s`) / Minikube (`dev`) | `v1.37.2+k3s1` (docs/runbooks) | `infra/terraform/modules/k3s-nodes/` |
| **IaC** | Terraform | Providers `hashicorp/helm`, `hashicorp/kubernetes`, `fluxcd/flux` | `infra/terraform/` |
| **GitOps** | FluxCD | `v2.10.1` (`gotk-components.yaml`) | `clusters/dev/`, `clusters/prod/` |
| **Cifrado de secretos** | SOPS + Age | Configurado en `.sops.yaml` y `decryption.provider: sops` | `.sops.yaml`, `deploy/overlays/*/data-tier-credentials.enc.yaml` |
| **Almacenamiento distribuido** | Longhorn | Chart `1.13.0` (`StorageClass: store-replicated`) | `deploy/platform/longhorn/longhorn.yaml` |
| **Ingress / Load Balancing** | Traefik + MetalLB | Traefik chart `42.4.3` · MetalLB chart `0.16.2` | `deploy/platform/operators/` |
| **Certificados / PKI** | cert-manager | Chart `v1.21.3` (`store-ca-issuer`, `wazuh-ca-issuer`) | `deploy/platform/cert-manager/`, `deploy/platform/pki/` |

---

## 2. Aplicaciones y Runtime

### Backend API (`application/` — `store-catalog-api`)
* **Runtime:** Node.js `22` (`node:22-alpine` en `Dockerfile`, ES Modules `"type": "module"`).
* **Dependencias (`application/package.json`):**
  * `mysql2`: `^3.14.1` (pool de conexiones hacia Galera / MaxScale)
  * `mongodb`: `^6.17.0` (cliente oficial con *write concern* `majority`)
  * `redis`: `^5.5.6` (cliente con `createSentinel`)
  * `amqplib`: `^0.10.5` (publicador AMQP con *confirm channel*)
  * `@opentelemetry/api`: `^1.9.0`
  * `@opentelemetry/sdk-node`: `^0.52.1`
  * `@opentelemetry/auto-instrumentations-node`: `^0.50.0`
  * `@opentelemetry/exporter-trace-otlp-http`: `^0.52.1`
  * `@opentelemetry/exporter-metrics-otlp-http`: `^0.52.1`

### Microservicio Worker (`worker/` — `store-worker`)
* **Runtime:** Node.js `22` (`node:22-alpine`, ejecución no-root `USER node`, puerto HTTP `8081`).
* **Dependencias (`worker/package.json`):** mismas versiones de `amqplib`, `mongodb`, `mysql2`, `redis` y `@opentelemetry/*` que `application/`.

### Frontend (`web/` — `store-web`)
* **Servidor web:** Multi-stage build con `nginx:1.27-alpine-otel` (para extraer `ngx_otel_module.so` y sus dependencias compartidas) sobre `nginxinc/nginx-unprivileged:1.27-alpine` (ejecución no-root `USER nginx`, puerto `8080`).
* **Cliente web:** HTML5 semántico, CSS3 (`web/catalog.css` con Flexbox responsivo) y JavaScript ES6+ (`web/catalog.js` con Fetch API y exportación directa OTLP/HTTP JSON).

---

## 3. Operadores de Datos y Mensajería

| Servicio | Operador / Chart | Versión | Configuración principal |
|---|---|---|---|
| **MariaDB Galera + MaxScale** | `mariadb-operator` + `mariadb-operator-crds` | Chart `26.10.2` | 3 réplicas Galera (`2Gi` PVC `store-replicated`) + 1 `MaxScale` (`rw-router` en `:3306`) + `SqlJob` |
| **MongoDB ReplicaSet** | `community-operator` (MongoDB Community) | Chart `0.13.0` · MongoDB `8.0.4` | `MongoDBCommunity/store-rs`, 3 miembros, autenticación `SCRAM`, usuario app `readWrite` en `store_reviews` |
| **Redis + Sentinel** | Spotahome `redis-operator` | Chart `3.3.0` | `RedisFailover/catalog-cache`, 3 Redis + 3 Sentinel (`mymaster`), `allkeys-lru` `128mb`, sin RDB/AOF |
| **RabbitMQ** | RabbitMQ Cluster Operator | `v2.23.3` (`v0.23.0` CRDs) | `RabbitmqCluster/store-rabbitmq`, 3 réplicas, `2Gi` PVC, *quorum queues*, plugins `management` y `prometheus` |

---

## 4. Observabilidad y Seguridad

### Stack LGTM + OpenTelemetry (`deploy/platform/observability/`)
* **OpenTelemetry Collector:** `otel/opentelemetry-collector-contrib:0.118.0` en dos topologías (`Deployment/otel-collector-gateway` y `DaemonSet/otel-collector-agent`).
* **Grafana:** Chart `>=8.0.0 <9.0.0` (con sidecar de dashboards y alertas unificadas).
* **Loki:** Chart `>=6.0.0 <7.0.0` (`SingleBinary`, esquema `v13` TSDB, retención `168h`, PVC `5Gi`).
* **Tempo:** Chart `>=1.10.0 <2.0.0` (retención `72h`, `metricsGenerator` con `service-graphs` y `span-metrics` hacia Mimir, PVC `5Gi`).
* **Mimir:** `grafana/mimir:2.15.0` (`StatefulSet` monolítico `target: all`, TSDB `72h`, PVC `5Gi`).

### Seguridad y SIEM (`deploy/platform/wazuh/`)
* **Wazuh Stack:** `wazuh/wazuh-indexer:4.9.2`, `wazuh/wazuh-manager:4.9.2`, `wazuh/wazuh-dashboard:4.9.2`, `wazuh-agent` `4.9.2-1` (instalado sobre `debian:bookworm-slim` vía repositorio oficial APT de Wazuh 4.x en DaemonSet).
* **Inicializadores:** `curlimages/curl:8.11.1`, `busybox:1.37`, `alpine:3.20`.

---

## 5. CI/CD, Calidad y Testing

* **GitHub Actions:**
  * `ci.yml`: `actions/setup-node@v4` (Node 22), `docker build`, `aquasecurity/trivy-action@0.28.0`, `azure/setup-kubectl@v4` (`kubectl kustomize`).
  * `release.yml`: `docker/build-push-action@v6` hacia `ghcr.io`, `anchore/sbom-action@v0` (formato `spdx-json`), `sigstore/cosign-installer@v3` (firma *keyless* OIDC).
  * `terraform.yml`: `hashicorp/setup-terraform@v3`, `terraform-linters/setup-tflint@v4` (`.tflint.hcl`), `checkov`.
* **Laboratorio de resiliencia y caos:**
  * Kubernetes: scripts Bash en `scripts/chaos/` usando `kubectl`, `curl` y `jq`/POSIX tools.
  * Compose (`resilience-lab/`): Python Flask dashboard, ApacheBench, Siege, JMeter y Chaos Monkey.
  * Monitorización externa heredada: Nagios (`nagios/architecture.cfg`).
