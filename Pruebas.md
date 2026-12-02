# Pruebas y Verificaciones

[← Base de datos](Base-de-datos) · [Siguiente: Historial de cambios →](Historial-de-cambios)

Este resumen distingue claramente entre:
1. **Validaciones automáticas y unitarias ejecutadas**,
2. **Pruebas de caos en Kubernetes (`scripts/chaos/`) y su estado actual**, y
3. **Pruebas históricas de la línea base Docker Compose (`B0`–`B5`)**.

---

## 1. Pruebas Unitarias y Validaciones Locales / CI

### Suite `application/data-ha.test.js` (ejecución observada)
Al ejecutar `node --test application/data-ha.test.js` sobre el código actual:
* **Resultado observado:** **15 pruebas aprobadas**, **4 pruebas fallidas** (total 19, duración ~122 ms).
* **Qué pasa (15/19):** validación de configuración (`data-config.js`), bypass y timeout de caché (`catalog-cache.js`), 9 escenarios del comprobador `check-galera.sh` y bootstrap idempotente de MongoDB.
* **Qué falla (4/19) y por qué:** los 4 casos que instancian la API vía `vm.runInNewContext` (`makeApi` en líneas 144–170) fallan con `SyntaxError: Cannot use import statement outside a module` porque `application/index.js` fue migrado a **ES Modules** (`import ...`), mientras el arnés `vm.runInNewContext` en `data-ha.test.js` todavía espera código sin `import` de módulo.

### Validaciones de CI en GitHub Actions
* **`.github/workflows/ci.yml`:**
  * `node --check` sobre los 11 archivos JS (`application/*.js`, `worker/*.js`, `web/catalog.js`).
  * `docker build` para `store-api:ci`, `store-worker:ci` y `store-web:ci`.
  * Escaneo **Trivy** (`aquasecurity/trivy-action@0.28.0`) sobre las tres imágenes.
  * Validación `kubectl kustomize` sobre `deploy/platform/{cert-manager,pki,rabbitmq,observability,wazuh}` y `deploy/overlays/{dev,prod}`.
* **`.github/workflows/terraform.yml`:**
  * `terraform fmt -check -recursive infra/terraform`, `terraform validate` (`dev` y `prod`), `tflint --recursive` y `checkov -d infra/terraform`.

---

## 2. Pruebas de Failover y Chaos Engineering en Kubernetes (`scripts/chaos/`)

Se implementaron 5 escenarios automatizados más un orquestador (`scripts/chaos/run-all-failover-tests.sh`) contra `STORE_URL`:

| Script | Escenario | Qué valida |
|---|---|---|
| `01-failover-galera.sh` | Caída forzada de un pod `mariadb-galera` | Continuidad de `/products/cheapest`, recuperación de `wsrep_cluster_size=3` y enrutamiento de `MaxScale` |
| `02-failover-mongodb.sh` | Eliminación del miembro `PRIMARY` de `store-rs` | Elección de nuevo primario, respuesta `202 Accepted` en `POST /products/ST-001/reviews` y persistencia idempotente por `eventId` |
| `03-failover-redis.sh` | Eliminación del pod master actual vía Sentinel | Degradación elegante (`200 OK` desde MariaDB sin errores HTTP) y promoción de nuevo master en Sentinel |
| `04-failover-rabbitmq.sh` | Eliminación de un pod de `store-rabbitmq` | Continuidad de publicación/consumo de *quorum queues* bajo quórum 2/3 |
| `05-simulate-debian-disconnect.sh` | Simulación de desconexión del nodo `debian` | `kubectl cordon` + `drain` con sonda HTTP continua y `uncordon` automático garantizado mediante `trap` |

### Estado actual del reporte (`docs/tests/k8s-failover-report.md`)
La ejecución registrada el `2026-11-30T06:47:41Z` contra `https://100.123.61.16` (commit `d1eeb39`, previa a los ajustes de estabilización de diciembre 2026 en RabbitMQ, Mimir, Grafana, Ingress y Wazuh) terminó con **`FAIL`** en los 5 escenarios (`01` a `05`).

> **Pendiente:** re-ejecutar `STORE_URL=https://100.123.61.16 ./scripts/chaos/run-all-failover-tests.sh` sobre el clúster en vivo ya estabilizado y actualizar `docs/tests/k8s-failover-report.md`.

---

## 3. Línea Base Histórica (Docker Compose)

Las pruebas funcionales y de carga ejecutadas anteriormente sobre el stack Compose de 32 servicios (con `resilience-lab/` y Nagios) siguen disponibles en esta Wiki:
* [B0 ‐ Línea base](B0-%E2%80%90-L%C3%ADnea-base) (`T00`)
* [B1 ‐ Rendimiento](B1-%E2%80%90-Rendimiento) (`T01`–`T04`)
* [B2 ‐ Failovers presentación y aplicación](B2-%E2%80%90-Failovers-presentaci%C3%B3n-y-aplicaci%C3%B3n) (`T07`–`T13`)
* [B3 ‐ Failovers datos](B3-%E2%80%90-Failovers-datos) (`T14`–`T19`)
* [B4 ‐ Chaos Engineering](B4-%E2%80%90-Chaos-Engineering) (`T20`–`T24`)
* [B5 ‐ Observabilidad](B5-%E2%80%90-Observabilidad) (`T25`–`T26`)
