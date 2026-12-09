# 02 — Runbook de Incidentes y Respaldos

## Respuesta ante Incidentes

1. Revisar alertas de excepciones en **Sentry** (`duoc-uc-nd`, errores `500+`), logs `[SECURITY_REJECT]` (`401`/`403`/`429`) y el dashboard de **Grafana** (`LUM Natural Care — API Observability`, alimentado desde `GET /api/v1/metrics` vía Prometheus).
2. Confirmar disponibilidad del backend consultando `GET /api/v1/health/live` (respuesta esperada `200 ALIVE`) y el estado del target `lum-api` en Prometheus (`:9090/targets`).
3. Ante sospecha de compromiso de secretos: rotar `COOKIE_SECRET`, `POST_SALES_HMAC_SECRET`, `SHOPIFY_WEBHOOK_SECRET`, `RESEND_WEBHOOK_SECRET`, `DOCS_REPO_TOKEN` y claves de Supabase en Render y GitHub Secrets.

## Respaldos de Base de Datos

- Exportar respaldo periódico con `pg_dump` antes de cualquier migración en producción y validar restauración en entorno aislado.
