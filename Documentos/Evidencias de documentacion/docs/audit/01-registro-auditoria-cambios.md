# 01 — Registro de Auditoría de Cambios y Hardening

| Fecha | Repositorio | Cambio | Verificación |
| :--- | :--- | :--- | :--- |
| 2026-11-30 | `api`, `web` | Integración `feature/post-sale` + `feature/crm-inventory-sync` en `develop`. | `nest build`, `86/86` Jest, `tsc -b && vite build`. |
| 2026-11-30 | `api`, `web` | Hardening OWASP 2025: RLS en `26/26` tablas, policies `supplies`, firma Svix en Resend, `@Throttle` en `/auth/*`, secretos obligatorios en prod, logs `[SECURITY_REJECT]`. | `eslint`, `nest build`, Jest, prueba limpia SQL. |
| 2026-11-30 | `api`, `web` | SCA inicial: migración de `xlsx` a `exceljs` (`web`) y overrides base en `api`. | `pnpm audit`, `vite build`, `86/86` Jest. |
| 2026-12-01 | `api`, `web` | Migración de `api` a **NestJS 11 + Fastify 5**, actualización de CI a **Node.js 22** y **`pnpm` 12**, fijado de todas las GitHub Actions por SHA (Node 24) y cierre de CVEs en `@fastify/middie`, `cross-spawn`, `glob`, `esbuild` y `unzipper`. | `pnpm audit` (`0` CVEs), `eslint`, `nest build`, `vite build`. |
| 2026-12-02 | `api`, `web` | Remediación total de Fiabilidad en SonarCloud (`31` issues en `api`, `180` en `web`: `Number.*`, accesibilidad, `void bootstrap()` y parsers lineales sin backtracking) + override `archiver >=7.0.1` en `web` eliminando `inflight`. | `eslint` (`0` errores), `nest build`, `vite build`, `14/14` suites (`91/91` tests Jest), Snyk `0` issues. |
| 2026-12-02 | `api`, `web`, `documentos` | Instrumentación Prometheus (`/api/v1/metrics` con `allowList` en rate-limit) + Grafana (`docker-compose.monitoring.yml`), pruebas de carga **k6** en vivo (`4.724` reqs, `p95 = 11.63 ms`, `0` errores `5xx`, `2.392` bloqueos `401`/`429`), suite Playwright smoke (`4/4` en `27.2s`) y sincronización automática de evidencias hacia `documentos` vía `DOCS_REPO_TOKEN`. | `pnpm run test:k6` (`exit 0`), proxy Grafana→Prometheus validado, Playwright smoke `4/4` OK, `markdownlint-cli2` `0` errores. |
