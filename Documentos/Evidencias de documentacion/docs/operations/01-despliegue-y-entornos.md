# 01 — Despliegue y Entornos

- **Repositorios:** `api` (NestJS 11 + Fastify 5), `web` (React 19 + Vite 8), `documentos` (documentación técnica y evidencias automatizadas).
- **Runtime y gestor:** Node.js 22 LTS y `pnpm` 12+ en desarrollo y GitHub Actions (acciones fijadas por SHA con soporte Node 24).
- **Ramas activas:** `main` (producción en Render y releases automáticos en Sentry) y `develop` (integración, pruebas y validación continua).
- **Despliegue productivo:** Servicios nativos independientes en **Render** (Frontend estático/SPA y Backend Node.js sin Dockerfiles).
- **Servicios externos y observabilidad:** Supabase (PostgreSQL + Auth MFA `aal2` + Storage), Shopify Admin REST + Webhooks HMAC, Resend + Webhooks Svix, Sentry (`duoc-uc-nd`), Prometheus (`:9090`) + Grafana (`:3001`) y k6 vía Docker en local.
- **Sincronización de evidencias:** GitHub Actions en `api` y `web` publican automáticamente reportes Jest, Snyk, SonarCloud, OWASP ZAP y Gitleaks hacia `lum-management-system/documentos` mediante `DOCS_REPO_TOKEN`.
