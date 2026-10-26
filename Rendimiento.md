# Bloque 1 — Rendimiento

**Objetivo:** medir la respuesta bajo carga y estrés con ApacheBench, Siege y JMeter, y comparar la carga del catálogo antes y después de limpiar la caché.

**Procedimiento:** [00-INSTRUCCIONES-PANEL.md](./00-INSTRUCCIONES-PANEL.md), bloque 1. Criterios de referencia del plan: p95 < 200 ms y disponibilidad ≥ 99,9% en baseline.

## Resultados y evidencias

| Prueba | Resultado real y lectura breve |
|---|---|
| **T01 — ab Smoke** | 100 peticiones, 0 fallidas ni respuestas no-2xx; 4.644,25 req/s, media 1,077 ms, p95 1 ms. [Captura](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T01-ab-smoke-1.png) |
| **T02 — ab Load** | 5.000 peticiones, 0 fallidas ni no-2xx; 4.846,22 req/s, media 10,317 ms, p95 16 ms. [Captura](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T02-ab-load-1.png) |
| **T03 — ab Stress** | 20.000 peticiones, 0 fallidas ni no-2xx; 4.472,16 req/s, media 44,721 ms, p95 58 ms. La latencia subió respecto a T02, sin errores. [Captura](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T03-ab-stress-1.png) |
| **T04 — Siege Load** | 60 s, concurrencia 50: 108.838 transacciones, disponibilidad 100%, 0 fallidas, media 0,03 s y 1.806,44 transacciones/s. [Captura](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T04-siege-load-1.png) |
| **T05 — JMeter Load** | 93.651 muestras, 0 errores, 1.563,64 req/s; p95 102 ms y p99 191 ms. Cumple el umbral p95. [Panel](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T05-jmeter-load-1.png) · [Informe HTML](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T05-jmeter-load-2.png) |
| **T06 — JMeter Stress** | 149.975 muestras, 0 errores, 1.667,19 req/s; p95 342 ms, p99 669 ms y máximo 1.398 ms. La latencia creció y el p95 superó 200 ms bajo estrés. [Panel](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T06-jmeter-stress-1.png) · [Informe HTML](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T06-jmeter-stress-2.png) |
| **T07 — Efecto de la caché** | Ambos runs terminaron sin fallos. Según la aclaración del autor, el run A (`20261026-005818-3869`) es el de caché caliente: 2.519,27 req/s, media 19,847 ms, p95 32 ms. El run B (`20261026-005731-9071`), posterior a limpiar la caché: 2.336,84 req/s, media 21,396 ms, p95 35 ms. La respuesta del comando de limpieza no quedó registrada. [Run A](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T07-cachefx-1.png) · [Run B](https://raw.githubusercontent.com/IanDiaz05/distributedsystems/main/docs/tests/evidencias/img/T07-cachefx-2.png) |

## Análisis

Las pruebas funcionales y de carga medida cumplen los umbrales disponibles: T01–T05 no superan 200 ms de p95 y Siege informa 100% de disponibilidad. T06 muestra el coste del estrés en latencia, aunque no reporta errores. En T07 la caché caliente presenta una mejora modesta; al no conservarse la respuesta de limpieza, el estado de caché de B no puede verificarse independientemente de la aclaración del autor.
