# Historial de Cambios

[← Pruebas](Pruebas) · [Volver a Home](Home)

Evolución cronológica verificada en el historial Git de [`IanDiaz05/distributedsystems`](https://github.com/IanDiaz05/distributedsystems) (excluyendo los commits automáticos `chore(prod): update store image tags` generados por `ImageUpdateAutomation` de Flux).

---

## Etapa 1 — Línea Base Docker Compose y Pruebas B0–B5 (2026-10-22 al 2026-10-28)

* **`399ff7a` / `de421ed` / `92afcb0` / `aaf0087`:** Estructura inicial de tienda de tres capas en Docker Compose, diagrama de arquitectura, ajuste de `presentation-entry` + Keepalived y estrategia HA/DR (`ESTRATEGIA-HA-DR.md`).
* **`641b580` (2026-10-23):** Endurecimiento inicial en Compose: MongoDB ReplicaSet `store-rs`, Redis + Sentinel como caché descartable y `galera-proxy` SQL (`DATA-HA.md`, `CAMBIOS_IMPLEMENTADOS.md`).
* **`1939d30` .. `c608d34` (2026-10-25 – 2026-10-26):** Ejecución y documentación de los bloques de prueba `B0` a `B5` (`docs/pruebas/`, `docs/tests/EVIDENCIAS.md`, `README.md`).
* **`ecb3838` / `17366b1` (2026-10-28):** Primeros manifiestos base hacia Kubernetes, `PLATFORM-MIGRATION-PLAN.md` y `BACKLOG.md`.

---

## Etapa 2 — Terraform, FluxCD y Operadores de Datos (2026-11-23 al 2026-11-29)

* **`ae0af55` / `2132122` (2026-11-24):** Preparación de contenedores no-root (`store-api`, `store-web`) y módulos Terraform (`k3s-nodes`, `network`, `storage`, `flux-bootstrap`).
* **`f6b440e` / `73a726a` / `5ba9a7b` / `d337771` (2026-11-24):** Bootstrap de FluxCD v2.10.1, configuración `.sops.yaml` y fixes de APIs v1/DNS en Minikube.
* **`949c4a9` / `0e98b4c` / `24d59a3` (2026-11-25):** Operadores de plataforma (MetalLB, Traefik, MariaDB, MongoDB, Redis, RabbitMQ) y manifiestos HA de `data-tier`.
* **`bad0789` .. `6dd8e19` (2026-11-25 – 2026-11-26):** Ajustes de RBAC, Pod Security Admission y permisos de ejecución para MariaDB Galera y MongoDB.
* **`db367fa` / `3d7ec62` (2026-11-28):** Workloads `web` y `api`, `Ingress`, `HPA`, `PDB` y `NetworkPolicy` en `store-apps`.
* **`b7f4a00` / `80b3a81` / `523536c` / `378481f` (2026-11-29):** Adaptación de infraestructura, Longhorn, Traefik sobre Tailscale (`100.123.61.16`) y CI/CD para el clúster físico K3s.

---

## Etapa 3 — Fases 3, 6, 7 y 8: RabbitMQ, LGTM/OTel, Wazuh y Chaos (2026-11-30)

* **`ce26f39` / `5c57304` (2026-11-30):** Ajuste `csi.kubeletRootDir=/var/lib/kubelet` en Longhorn para K3s v1.37 y privilegios de namespaces.
* **`ec32f18` / `d1eeb39` / `d55be5b` (2026-11-30):**
  * **Fase 3:** `RabbitmqCluster/store-rabbitmq`, topología quorum + DLQ, microservicio `worker/` y refactorización asíncrona + `/healthz` + `/readyz` en `application/`.
  * **Fase 6:** Stack Grafana LGTM (Loki, Grafana, Tempo, Mimir), OTel Collector (`gateway` + `agent`), `ngx_otel_module` en `web/` y spans de navegador en `web/catalog.js`.
  * **Fase 7:** PKI `cert-manager` (`store-ca-issuer`), middlewares Traefik (`rateLimit`, `security-headers`) y stack SIEM Wazuh (`indexer`, `manager`, `dashboard`, `agent`).
  * **Fase 8:** Scripts `scripts/chaos/` (`01`–`05`), `docs/runbooks/` (`01`–`06`) y reporte inicial `docs/tests/k8s-failover-report.md`.

---

## Etapa 4 — Estabilización en Clúster Real `store-k3s` (2026-11-30 al 2026-12-02)

* **`ecbb213`:** Multi-stage build en `web/Dockerfile` conservando `nginxinc/nginx-unprivileged` con `ngx_otel_module.so`.
* **`91e25b6` / `9048fd4`:** Correcciones en `store-rabbitmq`, alineación de `REDIS_MASTER_NAME=mymaster` y ampliación de timeouts de Flux.
* **`37f71a9` / `4f18b55`:** Tagging con timestamp UTC (`sha-YYYYMMDDHHMMSS-<sha>`) para orden numérico en Flux y `paths-ignore` en `release.yml` para evitar rebuilds en bucle.
* **`154b641` / `2e65a48` / `c91b380`:** Permisos y ruta `/data/metrics-activity.log` en Mimir 2.15, ajuste de recursos de `otel-collector-agent` y ampliación de `startupProbe` en Galera para transferencias SST.
* **`8c66baf` / `290a47c` / `c302b52` / `b19b691` / `04ea24f` (2026-11-30 – 2026-12-01):** Afinidad de observabilidad en `desktop`, URLs internas de Loki/Tempo/Grafana, separación de dominios `store.local`/`api.store.local`/`grafana.store.local` y más recursos para `otel-collector`.
* **`f3f5934` / `9eda078` / `dfe9dfb` / `0d5a0cc` / `5161baf` (2026-12-02):** Alineación de credenciales y sondas de Wazuh 4.9.2, uso de imágenes válidas, clave PKCS8 en `wazuh-indexer`, saneamiento de puerto `1514` en `wazuh-agent` y permisos finales de `wazuh-indexer`, culminando en `5161baf` (`chore(prod): update store image tags`).
