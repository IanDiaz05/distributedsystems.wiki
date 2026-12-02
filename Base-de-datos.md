# Base de Datos y Almacenamiento

[← Backend y API](Backend-y-API) · [Siguiente: Pruebas →](Pruebas)

La capa de datos se ejecuta en el namespace `data-tier` sobre volúmenes replicados **Longhorn** (`StorageClass: store-replicated`), administrada por operadores Kubernetes nativos en `deploy/platform/data-tier/`. En entorno local Compose se mantienen `database/catalog.sql`, `database/galera-proxy/`, `mongodb/init-replica.js` y `redis/`.

---

## 1. MariaDB Galera + MaxScale (Catálogo relacional)

Archivos: `deploy/platform/data-tier/mariadb.yaml`, `database/catalog.sql`.

* **Clúster:** recurso `MariaDB/mariadb-galera` (`k8s.mariadb.com/v1alpha1`) con **3 réplicas**, `galera.enabled: true` y almacenamiento `2Gi` (`store-replicated`).
* **Parámetros `my.cnf`:** `max_connections = 150`, `innodb_buffer_pool_size = 128M`, `ignore-db-dir=lost+found`.
* **Sondas ajustadas para SST:** `startupProbe` (`initialDelaySeconds: 20`, `periodSeconds: 10`, `failureThreshold: 60`) y `livenessProbe` (`failureThreshold: 40`) para dar margen a transferencias `mariabackup` sin reiniciar joiners.
* **Enrutamiento (`MaxScale/mariadb-maxscale`):** 1 réplica con servicio `rw-router` (`readconnroute`, `router_options: "master"`) en el puerto `3306` (`mariadb-maxscale.data-tier.svc.cluster.local`).
* **Inicialización (`SqlJob/mariadb-catalog-init`) y Esquema (`products`):**

```sql
CREATE TABLE IF NOT EXISTS products (
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    sku VARCHAR(32) NOT NULL UNIQUE,
    name VARCHAR(120) NOT NULL,
    description VARCHAR(500) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CHECK (price >= 0)
);
```

Incluye 12 productos iniciales (`ST-001` a `ST-012`, precios desde `$3.49` hasta `$39.95`).

---

## 2. MongoDB ReplicaSet `store-rs` (Reseñas de productos)

Archivos: `deploy/platform/data-tier/mongodb.yaml`, `worker/index.js`, `application/index.js`.

* **Clúster:** `MongoDBCommunity/store-rs` (`mongodbcommunity.mongodb.com/v1`), **3 miembros**, versión `8.0.4`, autenticación **`SCRAM`**.
* **Cuentas de seguridad (mínimo privilegio):**
  * `store_admin`: rol `root` en `admin`.
  * `store_reviews_app`: rol `readWrite` únicamente sobre la base `store_reviews` (autenticando contra `authSource=admin`).
* **Seguridad de pod:** `runAsNonRoot: true`, `runAsUser: 2000`, `fsGroup: 2000`, `seccompProfile: RuntimeDefault`.
* **Colección `store_reviews.product_reviews`:**
  * Documentos con `{ eventId, sku, reviewer, rating, comment, createdAt }`.
  * **Índices creados por `worker/index.js` al arranque:**
    1. `{ eventId: 1 }` (`unique: true, sparse: true`) — asegura idempotencia ante reintentos de RabbitMQ.
    2. `{ sku: 1, createdAt: -1 }` — optimiza `GET /products/{sku}/reviews` (orden descendente, límite 50).
  * **URI y consistencia (`application/data-config.js`):** `readPreference=primary&w=majority&retryWrites=true` (`wtimeoutMS: 5000`).

---

## 3. Redis + Sentinel `catalog-cache` (Caché descartable)

Archivos: `deploy/platform/data-tier/redis.yaml`, `deploy/base/configmap.yaml`, `application/catalog-cache.js`.

* **Clúster:** `RedisFailover/catalog-cache` (`databases.spotahome.com/v1`) con **3 nodos Redis** y **3 procesos Sentinel**.
* **Nombre de monitor Sentinel:** `mymaster` en K8s (`REDIS_MASTER_NAME: mymaster`), `down-after-milliseconds 5000`, `failover-timeout 30000`, `parallel-syncs 1`.
* **Política explícita de caché descartable:**
  * `save ""` (sin snapshots RDB) y `appendonly no` (sin AOF).
  * `maxmemory 128mb` y `maxmemory-policy allkeys-lru`.
  * Clave principal: `store:products:cheapest` con TTL de **60 segundos**.
  * Lock distribuido de refresco: `catalog:refresh:lock` (`NX EX`).
* **Modo de lectura/escritura:** el cliente Sentinel configura `masterPoolSize: 1, replicaPoolSize: 0` para evitar leer datos obsoletos de réplicas asíncronas después de invalidar la caché.

---

## 4. Capacidad y Brechas Pendientes

* **Presupuesto de conexiones SQL:** en `store-apps-config`, cada pod `api` tiene `DB_POOL_LIMIT=10` (cola `20`), y cada `worker` usa por defecto `5` conexiones (`max_connections = 150` en Galera).
* **Brechas pendientes (según `BACKLOG.md` y `CHECKPOINT-FASES-3-6-7-8.md`):**
  * No existe todavía un calendario de respaldos externos automatizados (p. ej. Velero + MinIO o `Backup` CRDs de MariaDB Operator) ni pruebas periódicas de restauración ejecutadas en vivo.
  * No se ha adoptado una herramienta de migración de esquemas versionada (p. ej. Flyway / Liquibase) más allá del `SqlJob` inicial idempotente.
  * Falta configurar ACL/autenticación en Redis.
