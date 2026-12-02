# Arquitectura del Sistema

[← Volver a Home](Home) · [Siguiente: Tecnologías →](Tecnologias)

El sistema mantiene dos modos de ejecución en el repositorio:
1. **Arquitectura objetivo en Kubernetes (K3s):** desplegada declarativamente mediante FluxCD desde `clusters/` y `deploy/`.
2. **Entorno local en Docker Compose:** conservado en `docker-compose.yml` para pruebas rápidas en un único host.

---

## 1. Topología física y de nodos (`store-k3s`)

De acuerdo con `docs/runbooks/README.md` y `docs/CHECKPOINT-FASES-3-6-7-8.md`, el clúster **K3s `v1.37.2+k3s1`** opera sobre **3 nodos físicos** interconectados mediante **Tailscale**:

| Nodo | Rol K3s | Zona (`topology.kubernetes.io/zone`) | Recursos y características | Restricciones de scheduling |
|---|---|---|---|---|
| `desktop` | `control-plane` | `zone-a` | 24 GiB RAM, almacenamiento **Longhorn** activo, IP pública Tailscale de Traefik (`100.123.61.16`) | Recibe cargas *stateful* con afinidad preferente (`weight: 100`) y punto de entrada Ingress |
| `debian` | `worker` | `zone-b` | 16 GiB RAM, almacenamiento **Longhorn** activo | Réplica de datos, mensajería y workloads *stateless* |
| `workstation-8gb` | `worker` | `zone-c` | 8 GiB RAM, **sin discos Longhorn**, taint `role=transient-worker:NoSchedule` | Solo ejecuta pods *stateless* (`web`, `api`, `worker`) con tolerancia explícita y DaemonSets de infraestructura (`otel-collector-agent`, `wazuh-agent`) |

### Aislamiento por Namespaces

Los manifiestos en `deploy/` separan las responsabilidades por namespace:
* `flux-system`: controladores de GitOps (`source`, `kustomize`, `helm`, `image-reflector`, `image-automation`, `notification`) y secreto `sops-age`.
* `platform-system`: Traefik, MetalLB (desactivado el pool de Minikube en `prod`) y operadores base.
* `cert-manager` y `longhorn-system`: emisión de certificados TLS (`ClusterIssuer/store-ca-issuer`) y volúmenes replicados (`StorageClass/store-replicated`).
* `data-tier`: MariaDB Galera + MaxScale, MongoDB ReplicaSet `store-rs` y Redis Sentinel `catalog-cache`.
* `messaging`: clúster RabbitMQ `store-rabbitmq` y topología declarativa.
* `store-apps`: workloads de negocio (`web`, `api`, `worker`), `ConfigMap`, `Ingress`, `Middleware`, `HPA`, `PDB` y `NetworkPolicy`.
* `observability`: Loki, Tempo, Mimir, Grafana y OpenTelemetry Collector (`gateway` + `agent`).
* `security`: Wazuh Indexer, Wazuh Manager, Wazuh Dashboard, `wazuh-agent` y PKI dedicada (`wazuh-ca-issuer`).

---

## 2. Diagrama de arquitectura (K3s + GitOps)

```mermaid
flowchart TB
    dev["Desarrollador / GitHub Repo"] -->|Push PR / Main| gha["GitHub Actions<br/>ci.yml · release.yml · terraform.yml"]
    gha -->|Build + SBOM + Cosign| ghcr[("GHCR<br/>store-web · store-api · store-worker")]
    flux["FluxCD v2.10.1<br/>Reconciliación + ImageUpdateAutomation"] -->|Vigila tags UTC| ghcr
    flux -->|Aplica manifiestos + SOPS| k3s

    client["Navegador / Cliente HTTPS"] -->|":443 / :80 (100.123.61.16)"| traefik["Traefik Ingress<br/>TLS cert-manager + RateLimit + Security Headers"]

    subgraph k3s["Clúster K3s (store-k3s · 3 nodos sobre Tailscale)"]
        subgraph apps["Namespace: store-apps (NetworkPolicy default-deny)"]
            web["store-web (Nginx + ngx_otel_module)<br/>2..4 pods · :8080"]
            api["store-api (Node.js 22 ESM)<br/>2..5 pods · :8080"]
            worker["store-worker (Node.js 22 ESM)<br/>2..5 pods · :8081"]
        end

        subgraph msg["Namespace: messaging"]
            rmq["store-rabbitmq (3 réplicas · Quorum Queues)<br/>reviews.created · catalog.changed · catalog.refresh + DLQs"]
        end

        subgraph data["Namespace: data-tier (StorageClass: store-replicated)"]
            maxscale["MaxScale rw-router :3306"] --> galera["MariaDB Galera (3 réplicas)"]
            mongo["MongoDB store-rs (3 miembros · SCRAM)"]
            redis["Redis + Sentinel (3+3 · mymaster)"]
        end

        subgraph obs["Namespace: observability"]
            otelgw["OTel Collector Gateway (:4317/:4318)"]
            otelag["OTel Collector Agent (DaemonSet)"]
            tempo["Tempo (Trazas)"]
            mimir["Mimir (Métricas)"]
            loki["Loki (Logs)"]
            grafana["Grafana (grafana.store.local)"]
        end

        subgraph sec["Namespace: security"]
            wagent["Wazuh Agent (DaemonSet)"] --> wmgr["Wazuh Manager 4.9.2"]
            wmgr --> widx["Wazuh Indexer 4.9.2"]
            wdash["Wazuh Dashboard (wazuh.store.local)"] --> widx
        end
    end

    traefik -->|"store.local (/ y /api)"| web
    traefik -->|"api.store.local"| api
    traefik -->|"grafana.store.local"| grafana
    traefik -->|"wazuh.store.local"| wdash

    web -->|"/api/* + traceparent"| api
    web -->|"/otel/* + browser spans"| otelgw
    api -->|"SELECT catálogo / valida SKU"| maxscale
    api -->|"GET reseñas"| mongo
    api -->|"GET/DEL caché (250 ms timeout)"| redis
    api -->|"Publica eventos (ConfirmChannel)"| rmq
    rmq -->|"Consume colas"| worker
    worker -->|"Upsert idempotente reseñas"| mongo
    worker -->|"Lock NX + warm-up caché"| redis
    worker -->|"Consulta catálogo"| maxscale

    api & worker -->|"OTLP HTTP :4318"| otelgw
    otelag -->|"Logs pods + hostmetrics"| otelgw
    otelgw -->|"Scrape Prometheus :15692"| rmq
    otelgw --> tempo & mimir & loki
    tempo -->|"span-metrics / service-graphs"| mimir
    grafana --> tempo & mimir & loki
```

---

## 3. Flujo de tráfico y separación de rutas

1. **Entrada TLS y dominios (`deploy/base/ingress.yaml`):**
   * `store.local`: enruta `/` y `/api` hacia el servicio `web` (`Nginx`), manteniendo el mismo origen para el navegador y permitiendo que Nginx propague `X-Web-Node`, `X-Trace-ID` y `traceparent`.
   * `api.store.local`: expone directamente el servicio `api` con *rate limit* dedicado (`60 req/min`, burst `120`).
   * `grafana.store.local` y `wazuh.store.local`: exponen los paneles de observabilidad y seguridad con TLS emitido por `cert-manager`.
2. **Aislamiento de red (`deploy/base/network-policies.yaml`):**
   * Se aplica una política `default-deny-all` (Ingress + Egress) en `store-apps`.
   * Cada tier solo tiene acceso explícito: `web` hacia `api:8080`, `api` y `worker` hacia `data-tier` (`3306`, `27017`, `26379`, `6379`) y `messaging` (`5672`), y todo `store-apps` hacia `observability` (`4317`, `4318`) y DNS (`53`).
3. **Resiliencia de pods (`deploy/base/ha.yaml`):**
   * `web`, `api` y `worker` cuentan con `HorizontalPodAutoscaler` (`autoscaling/v2`), `PodDisruptionBudget` (`minAvailable: 1`) y `topologySpreadConstraints` sobre `topology.kubernetes.io/zone`.
4. **Orden de despliegue GitOps (`clusters/prod/infrastructure.yaml` y `apps.yaml`):**
   * Cadena declarativa `dependsOn`: `platform-operators` → `platform-cert-manager` / `platform-longhorn` → `platform-pki` → `platform-data-tier` / `platform-rabbitmq` / `platform-observability` / `platform-security` → `store-apps`.

---

## 4. Comparación: Docker Compose vs. Kubernetes (K3s)

| Dimensión | Modo local (`docker-compose.yml`) | Plataforma actual (K3s + FluxCD) |
|---|---|---|
| **Balanceo y VIP** | 5 contenedores HAProxy + 4 Keepalived VRRP en un solo host | Traefik Ingress Controller (`100.123.61.16` en `prod`, MetalLB en `dev`) + `Service` Kubernetes |
| **Proxy SQL Galera** | Contenedor único `galera-proxy` (`database/galera-proxy/`) | `MaxScale` gestionado por `mariadb-operator` (`mariadb-maxscale.data-tier.svc.cluster.local`) |
| **Gestión de datos** | Scripts shell/JS manuales (`init-replica.js`, `start-node.sh`, `start-sentinel.sh`) | Operadores declarativos (`mariadb-operator`, `mongodb-community-operator`, `redis-operator`) |
| **Escritura de reseñas** | Síncrona directa en `application/index.js` | Asíncrona vía RabbitMQ (`reviews.created`) + `worker` idempotente (en Compose conserva compatibilidad si `RABBITMQ_HOST` no está definido, aunque `POST /reviews` en el código actual requiere broker listo) |
| **Observabilidad** | Nagios (`:8088`) + cabecera `X-Request-Trace` | OpenTelemetry W3C + Tempo + Mimir + Loki + Grafana (Nagios sigue en `nagios/architecture.cfg` para checks externos) |
| **Seguridad** | Redes puente Docker y `.env` local | TLS `cert-manager`, `NetworkPolicy`, SOPS/Age, Wazuh SIEM 4.9.2, Trivy/SBOM/Cosign |
