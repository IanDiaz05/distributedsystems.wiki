# Bloque 0 — Línea base

**Objetivo:** comprobar que la tienda está operativa antes de inyectar fallos y que el balanceo distribuye las peticiones.

**Procedimiento:** [00-INSTRUCCIONES-PANEL.md](./00-INSTRUCCIONES-PANEL.md), bloque 0. El checkpoint CP-B0 se omite aquí porque no se registraron incidencias, según lo indicado por el autor.

## T00 — Salud y round-robin

La API respondió `{"status":"ok","cache":"available"}`. Las cabeceras `X-Request-Trace` mostraron rotación entre `webnode1/2/3` y `app1/2/3`. También respondieron los endpoints del catálogo y de reseñas. La captura de Nagios corresponde a la vista Service Detail sin estados CRITICAL.

![Tienda online](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T00-salud-1.png)

![Estado inicial de Nagios](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T00-salud-2.png)

## Análisis

La ruta de usuario, la API y las consultas básicas de catálogo y reseñas estaban disponibles. La rotación observada confirma el balanceo en la capa web y de aplicación. Es una línea base funcional en Compose sobre un único host; no demuestra tolerancia a la pérdida del host.
