# Distributed Systems — Tienda Distribuida en K3s con GitOps, Mensajería, Observabilidad y Seguridad

**Repositorio:** [`IanDiaz05/distributedsystems`](https://github.com/IanDiaz05/distributedsystems) (fork evolucionado desde [`tuxtter/distributedsystems`](https://github.com/tuxtter/distributedsystems))  
**Autores:** Ian Diaz (`230301007`) · Gustavo Gama (`230300791`)

---

## 1. Presentación general

Este proyecto implementa una **tienda online distribuida** diseñada para demostrar tolerancia a fallos, alta disponibilidad, entrega continua mediante GitOps, procesamiento asíncrono orientado a eventos, observabilidad distribuida y seguridad en profundidad.

El sistema nació como un entorno académico de tres capas sobre **Docker Compose** en un único host (`docker-compose.yml`, 32 servicios con HAProxy, Keepalived y Nagios) y evolucionó hacia una **plataforma productiva en Kubernetes (K3s v1.37)** desplegada sobre un clúster físico de **3 nodos conectados por Tailscale** (`store-k3s`), manteniendo Docker Compose como entorno local de desarrollo.

---

## 2. Capacidades principales actuales

| Área | Implementación actual en el repositorio | Documentación detallada |
|---|---|---|
| **Orquestación e IaC** | Clúster K3s de 3 nodos (`desktop`, `debian`, `workstation-8gb`), almacenamiento replicado Longhorn (`store-replicated`) y módulos Terraform (`infra/terraform/`) | [Arquitectura](Arquitectura) · [Tecnologías](Tecnologias) |
| **GitOps y CI/CD** | FluxCD v2.10.1 (`clusters/dev`, `clusters/prod`), cifrado SOPS/Age, automatización de imágenes en GHCR y workflows de GitHub Actions (`ci.yml`, `release.yml`, `terraform.yml`) | [Nuevas implementaciones](Nuevas-implementaciones) |
| **Presentación y API** | Frontend Nginx no privilegiado con módulo OpenTelemetry (`store-web`), API Node.js 22 ESM (`store-catalog-api`) con probes `/healthz` y `/readyz` | [Frontend y UI/UX](Frontend-y-UI-UX) · [Backend y API](Backend-y-API) |
| **Mensajería asíncrona** | Clúster RabbitMQ de 3 réplicas con *quorum queues* y Dead-Letter Queues + microservicio `worker/` (`store-worker`) con idempotencia y protección *cache stampede* | [Backend y API](Backend-y-API) · [Nuevas implementaciones](Nuevas-implementaciones) |
| **Capa de datos HA** | Operadores Kubernetes para MariaDB Galera (3 nodos + MaxScale), MongoDB ReplicaSet `store-rs` (3 miembros) y Redis Sentinel `catalog-cache` (3+3) | [Base de datos](Base-de-datos) |
| **Observabilidad** | Instrumentación end-to-end con OpenTelemetry (navegador, Nginx, API, Worker) + stack Grafana LGTM (Loki, Grafana, Tempo, Mimir) y OTel Collector (Gateway + Agent) | [Nuevas implementaciones](Nuevas-implementaciones) · [Mejoras técnicas](Mejoras-tecnicas) |
| **Seguridad y auditoría** | PKI interna con `cert-manager`, TLS en Traefik, *rate limiting* y cabeceras HTTP, `NetworkPolicy` *default-deny* y SIEM Wazuh 4.9.2 (`indexer`, `manager`, `dashboard`, `agent`) | [Arquitectura](Arquitectura) · [Mejoras técnicas](Mejoras-tecnicas) |
| **Resiliencia y operación** | Scripts de chaos engineering (`scripts/chaos/`), 6 runbooks operativos (`docs/runbooks/`) y pruebas unitarias/CI | [Pruebas](Pruebas) |

---

## 3. Mapa de navegación de la Wiki

### Documentación de la plataforma actual
1. **[Arquitectura](Arquitectura):** Topología de 3 nodos, namespaces, flujo de tráfico, almacenamiento y comparación Compose vs. K3s.
2. **[Tecnologías](Tecnologias):** Inventario técnico y versiones de infraestructura, operadores, runtime y librerías.
3. **[Nuevas implementaciones](Nuevas-implementaciones):** Detalle de las fases migradas (Terraform, FluxCD, RabbitMQ + Worker, OTel + LGTM, Wazuh, Chaos y Runbooks) y brechas pendientes.
4. **[Mejoras técnicas](Mejoras-tecnicas):** Optimizaciones de resiliencia en datos, correcciones de estabilización en K3s/Wazuh/LGTM/CI y decisiones técnicas.
5. **[Frontend y UI/UX](Frontend-y-UI-UX):** Interfaz de catálogo, API Explorer, trazas visuales, módulo `ngx_otel_module` y telemetría de navegador.
6. **[Backend y API](Backend-y-API):** Endpoints de `application/`, arquitectura del nuevo servicio `worker/` y topología de colas RabbitMQ.
7. **[Base de datos](Base-de-datos):** Esquema SQL, colección MongoDB, políticas de caché Redis y configuración de operadores en `data-tier`.
8. **[Pruebas](Pruebas):** Resultados observados en pruebas unitarias, validaciones de CI, scripts de failover en Kubernetes y estado actual.
9. **[Historial de cambios](Historial-de-cambios):** Cronología verificada desde el fork base hasta los últimos ajustes en `main` (`5161baf`).

---

## 4. Documentación histórica de la línea base (Docker Compose)

Se conservan íntegras las páginas de pruebas ejecutadas sobre la arquitectura original de **32 servicios en Docker Compose** (antes de la migración a Kubernetes):

* [B0 ‐ Línea base](B0-%E2%80%90-L%C3%ADnea-base) — Verificación inicial de salud y balanceo *round-robin* (`T00`).
* [B1 ‐ Rendimiento](B1-%E2%80%90-Rendimiento) — Pruebas de carga con ApacheBench, Siege y JMeter (`T01`–`T04`).
* [B2 ‐ Failovers presentación y aplicación](B2-%E2%80%90-Failovers-presentaci%C3%B3n-y-aplicaci%C3%B3n) — Caída de HAProxy, Keepalived, Nginx y APIs (`T07`–`T13`).
* [B3 ‐ Failovers datos](B3-%E2%80%90-Failovers-datos) — Fallos en MariaDB Galera, MongoDB y Redis (`T14`–`T19`).
* [B4 ‐ Chaos Engineering](B4-%E2%80%90-Chaos-Engineering) — Escenarios de caos aleatorios en Compose (`T20`–`T24`).
* [B5 ‐ Observabilidad](B5-%E2%80%90-Observabilidad) — Detección mediante Nagios e historial del panel (`T25`–`T26`).
