# Evidencia de Prueba de Carga y Observabilidad (k6 + Prometheus + Grafana)

- **Fecha:** 02/12/2026
- **Repositorio / Rama:** `lum-management-system/api` (`develop`, commit `4367d01`)
- **Herramientas:** k6 (`grafana/k6:0.57.0`), Prometheus (`prom/prometheus:v3.2.1`) y Grafana (`grafana/grafana:11.5.2`)
- **Archivo JSON bruto:** [2026-12-02_api_k6-summary.json](./2026-12-02_api_k6-summary.json)
- **Captura Grafana:** [2026-12-02_grafana-api-observability.png](../grafana/2026-12-02_grafana-api-observability.png)

## Resumen de resultados

| Indicador | Resultado | Umbral objetivo | Estado |
| --- | ---: | --- | --- |
| Solicitudes totales (30,1 s) | 4.724 | — | OK |
| Pico de usuarios virtuales (VUs) | 61 VUs | 3 escenarios en paralelo | OK |
| Latencia percentil p95 | 11,63 ms | `< 500 ms` | Aprobado |
| Errores inesperados / `5xx` | 0 (0,00%) | `< 1%` | Aprobado |
| Rechazos de seguridad verificados (`401` / `429`) | 2.392 | `>= 1` | Aprobado |

## Desglose verificado en Prometheus y Grafana (`lum_api_http_requests_total`)

| Ruta | Código HTTP | Cantidad | Interpretación |
| --- | :---: | ---: | --- |
| `GET /api/v1/health/live` | `200` | 2.332 | Respuesta normal `ALIVE` bajo rampa de hasta 50 VUs |
| `GET /api/v1/health/live` | `429` | 1.724 | Protección DDoS (`@fastify/rate-limit`) activada al superar 3.000 req/min |
| `GET /api/v1/products` | `401` | 660 | Guard JWT bloqueó el 100% de peticiones sin token |
| `POST /api/v1/auth/login` | `401` | 4 | Rechazo de credenciales inválidas |
| `POST /api/v1/auth/login` | `429` | 4 | Bloqueo automático anti fuerza bruta desde el 5.º intento fallido |
| `GET /api/v1/metrics` | `200` | Continuo (c/5s) | Exento de rate-limit vía `allowList` en `src/main.ts` |
