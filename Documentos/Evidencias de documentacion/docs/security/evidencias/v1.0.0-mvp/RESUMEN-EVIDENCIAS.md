# Resumen de Evidencias de Seguridad y Calidad — Release `v1.0.0-mvp`

**Fecha de corte:** `2026-12-02` · **Rama verificada:** `develop` (listo para merge a `main`) · **Alcance:** `api` (NestJS 11 + Fastify 5) y `web` (React 19 + Vite 8)

## Estado Consolidado de las Etapas DevSecOps

| # | Etapa | Herramienta | Resultado `api` | Resultado `web` | Respaldo oficial |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Calidad de código (SAST)** | SonarCloud + ESLint | Quality Gate **PASSED** · 31 bugs Fiabilidad corregidos · ESLint 0 errores | Quality Gate **PASSED** · 180 bugs Fiabilidad corregidos · ESLint 0 errores | `sast-sonarqube/latest-*/` |
| 2 | **Seguridad dependencias (SCA)** | Snyk + `pnpm audit` + SonarCloud SCA | **0 CVEs** (NestJS 11 + Fastify 5, `@fastify/middie >=9.3.10`, `glob >=14.0.6`, `esbuild >=0.25.0`) | **0 CVEs** (`cross-spawn >=7.1.2`, `unzipper >=0.12.5`, `archiver >=7.0.1` eliminando `inflight`) | `sca-snyk-dependabot/latest-*/` |
| 3 | **Pruebas funcionales y unitarias** | Jest + Playwright | `14/14` suites Jest (`91/91` tests, incluye SOLID y Metrics) | Suite smoke CI `4/4` en `27.2s` (Chromium) + suites E2E completas en `.spec.ts` | `qa/evidencias/jest/`, reporte HTML Playwright |
| 4 | **Pruebas de carga y estrés** | k6 (`api/test/k6/load-test.js`) | `4.724` reqs en `30.1s` · `p95 = 11.63 ms` · `0` errores `5xx` · `2.392` bloqueos `401`/`429` | N/A (API target) | `qa/evidencias/k6/2026-12-02_api_k6-summary.json` |
| 5 | **Métricas e infraestructura** | Prometheus + Grafana | `GET /api/v1/metrics` (`UP` c/5s, exento de rate-limit) + Dashboard preconfigurado | N/A | `qa/evidencias/grafana/2026-12-02_grafana-api-observability.png` |
| 6 | **Errores en vivo y Releases** | Sentry (`duoc-uc-nd`) | `lum-api` · 0 issues nuevos · Releases automáticos en `main` y tags `v*.*.*` | `lum-web` · 0 issues nuevos · Sourcemaps automáticos en `main` y tags `v*.*.*` | Panel Sentry (`Releases` + `Issues`) |
| 7 | **Secretos y DAST** | Gitleaks CLI + OWASP ZAP | **0 secretos** + reporte ZAP | **0 secretos** + reporte ZAP | `secrets-gitleaks/latest-*/`, `dast-owasp-zap/latest-*/` |

## Sincronización y archivos sellados de este Release

- Los workflows de GitHub Actions sincronizan automáticamente los reportes más recientes hacia `docs/security/evidencias/*/latest-{api,web}/` y `docs/qa/evidencias/jest/` mediante `DOCS_REPO_TOKEN`.
- Al sellar el tag `v1.0.0`, los paquetes consolidados se adjuntan automáticamente al GitHub Release correspondiente:
  - `lum-api-security-evidence-v1.0.0.zip`
  - `lum-web-security-evidence-v1.0.0.zip`
