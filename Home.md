# Tienda de tres capas sobre Docker Compose

---

## 1. Visión general

Es **una tienda online de tres capas** (presentación, aplicación, datos) desplegada
como un único proyecto de **Docker Compose en un solo host**. El proyecto
`distributed-three-tier` define **32 servicios**: **29 contenedores en ejecución**
más **3 trabajos de inicialización** que terminan con estado `Exited (0)`
(`catalog-init`, `mongodb-init`, `mongodb-keyfile`).

El objetivo académico es demostrar **redundancia a nivel de proceso y failover
detectable**, no alta disponibilidad del host: cada componente crítico aparece
duplicado o triplicado dentro del mismo motor Docker, con mecanismos de detección
y conmutación (VIP VRRP, health checks de HAProxy, quorum de Galera, mayoría de
MongoDB, quorum de Sentinel).

Además del stack principal existen dos piezas auxiliares:

| Pieza | Puerto | Función |
|---|---|---|
| `nagios` (servicio del stack) | `8088 → 80` | Comprobaciones de estado de todos los servicios |
| `resilience-lab/` (proyecto Compose separado) | `8090` | Panel de pruebas: ApacheBench, Siege, JMeter y Chaos Monkey. Se conecta a la red `distributed-three-tier_edge` |

---

## 2. Diagrama de Arquitectura

```mermaid
flowchart LR
    browser["Navegador"]

    subgraph presentation["Capa de presentación · red edge"]
        entry["presentation-entry<br/>HAProxy · publica puerto 80"]
        pVip(["VIP presentación<br/>172.30.0.250 · Keepalived"])
        pMaster["presentation-lb-master<br/>HAProxy"]
        pBackup["presentation-lb-backup<br/>HAProxy"]
        web["Nginx · 3 instancias<br/>sitios web"]

        entry --> pVip
        pVip -->|"activo"| pMaster
        pVip -.->|"respaldo / failover"| pBackup
        pMaster -->|"balanceo + health checks"| web
        pBackup -.->|"respaldo"| web
    end

    subgraph application["Capa de aplicación · red interna"]
        aVip(["VIP aplicación<br/>172.31.0.250 · Keepalived"])
        aMaster["application-lb-master<br/>HAProxy"]
        aBackup["application-lb-backup<br/>HAProxy"]
        app["API Node.js · 3 instancias"]

        aVip -->|"activo"| aMaster
        aVip -.->|"respaldo / failover"| aBackup
        aMaster -->|"balanceo + health checks"| app
        aBackup -.->|"respaldo"| app
    end

    subgraph data["Capa de datos · red interna"]
        redis["Redis · 3 instancias<br/>1 master + 2 réplicas<br/>caché descartable"]
        sentinel["Redis Sentinel · 3 instancias<br/>quorum 2 · detecta y promueve master"]
        sqlProxy["galera-proxy<br/>HAProxy SQL · selección de nodo sano"]
        galera["MariaDB Galera · 3 nodos<br/>catálogo · replicación síncrona · quorum 2/3"]
        mongo["MongoDB replica set store-rs · 3 miembros<br/>1 PRIMARY + 2 SECONDARY · reseñas"]
        keyfile["mongodb-keyfile<br/>genera la clave compartida de autenticación"]
        mongoInit["mongodb-init<br/>configura / valida el replica set"]
        catalogInit["catalog-init<br/>inicializa esquema y datos de la aplicación"]

        sentinel -.->|"supervisa y promueve réplicas"| redis
        sqlProxy -->|"preferencia y failover"| galera
        keyfile -.->|"clave compartida, solo lectura"| mongo
        mongoInit -.->|"inicialización"| mongo
        catalogInit -.->|"esquema del catálogo"| galera
        catalogInit -.->|"índices y reseñas iniciales"| mongo
    end

    nagios["Nagios<br/>monitorización · puerto 8088"]

    browser -->|"HTTP :80"| entry
    web -->|"solicitudes /api"| aVip
    app -->|"consulta / invalida caché"| redis
    app -->|"descubre el master"| sentinel
    app -->|"consultas del catálogo"| sqlProxy
    app -->|"lectura y escritura de reseñas"| mongo

    nagios -.->|"comprobaciones"| pMaster
    nagios -.-> aMaster
    nagios -.-> web
    nagios -.-> app
    nagios -.-> galera
    nagios -.-> mongo
    nagios -.-> redis

    classDef entryStyle fill:#fff1f0,stroke:#cf1322,stroke-width:2px;
    classDef addedStyle fill:#e6f4ff,stroke:#1677ff,stroke-width:1px;
    class entry entryStyle;
    class sentinel,sqlProxy,keyfile,mongoInit,catalogInit addedStyle;
```

---


## 3. Infraestructura como código (IaC)

Todo el sistema es reproducible a partir de archivos versionados; no hay
configuración manual dentro de los contenedores.

| Archivo / carpeta | Qué controla |
|---|---|
| `docker-compose.yml` | Los 32 servicios, 3 redes, 13 volúmenes, healthchecks y dependencias de arranque |
| `.env` (desde `.env.example`) | Credenciales y parámetros (fuera del control de versiones) |
| `haproxy/*.cfg` | 5 balanceadores: entry, presentación maestro/respaldo, aplicación maestro/respaldo |
| `database/galera-proxy/` | Imagen y script de comprobación SQL externa de Galera |
| `keepalived/` | Dockerfile + configuración VRRP de cada par (master/backup, presentación/aplicación) |
| `web/nginx.conf`, `web/site1-3/` | Configuración y contenidos de los 3 Nginx |
| `application/` | API Node.js, `init-db.js`, pruebas `node --test application/data-ha.test.js` |
| `database/catalog.sql` | Esquema y datos de muestra del catálogo |
| `mongodb/init-replica.js` | Inicialización idempotente del replica set |
| `redis/start-node.sh`, `redis/start-sentinel.sh` | Arranque con detección de rol master/réplica/sentinel |
| `nagios/architecture.cfg` | Comprobaciones de Nagios (sin notificaciones) |
| `resilience-lab/` | Proyecto Compose del laboratorio de pruebas |
| `DATA-HA.md`, `docs/START-DOWN.md` | Decisiones de disponibilidad de datos y arranque/parada ordenada |

---

## 4. Modelo de redundancia

| Componente | Mecanismo | Qué tolera | Qué **no** tolera |
|---|---|---|---|
| Balanceadores (×2 por capa) | VIP VRRP + health checks HAProxy | Caída del HAProxy maestro (VIP al backup en pocos segundos) | Caída de los dos LB a la vez; pérdida del host |
| Nginx (×3) | Round-robin con health check; `X-Request-Trace` lo demuestra | 1 o 2 nodos caídos (T10/T11) | Pérdida de los tres; saturación (ver curva de T03) |
| APIs (×3) | Estado stateless detrás del LB | 1 o 2 APIs caídas (T12) | — |
| Galera (×3) | Quorum 2/3 + `galera-proxy` con comprobación SQL cada 3 s | 1 nodo caído con quorum conservado (T14/T15) | 2 nodos caídos (pierde quorum); caída del propio `galera-proxy` (SPOF) |
| MongoDB (×3) | Mayoría 2/3, elección automática de primario | Caída del primario con elección (T16) | 2 miembros caídos: sin primario, escrituras fallan visiblemente (T17) |
| Redis (×3) + Sentinel (×3) | Quorum 2, promoción automática | Caída del master (T18) o de un Sentinel (T19) | Pérdida total de la caché es aceptable por diseño: es descartable |
| Nagios (×1) | Comprobaciones periódicas | — | Es único y **no notifica**; solo comprueba (T25) |


