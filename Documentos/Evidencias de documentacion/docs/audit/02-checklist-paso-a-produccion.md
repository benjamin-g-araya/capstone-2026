# 02 — Checklist de Paso a Producción

- [ ] Variables en `api` (`NODE_ENV=production`): `DATABASE_URL`, `COOKIE_SECRET` (>= 32 chars), `POST_SALES_HMAC_SECRET`, `SHOPIFY_WEBHOOK_SECRET`, `RESEND_WEBHOOK_SECRET`, `RESEND_API_KEY`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_ADMIN_KEY`, `SENTRY_DSN`, `CORS_ALLOWED_ORIGINS`, `RATE_LIMIT_MAX` (por defecto `300` en prod).
- [ ] Variables en `web`: `VITE_API_URL`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_SENTRY_DSN` (asegurar que `VITE_BYPASS_AUTH_GUARD` **no** esté en `'true'`).
- [ ] Secretos de GitHub Actions (`api` y `web`): `SNYK_TOKEN`, `SONAR_TOKEN`, `SENTRY_AUTH_TOKEN`, `ZAP_TARGET_URL`, `DOCS_REPO_TOKEN` (sincronización automática hacia `lum-management-system/documentos`).
- [ ] Supabase Producción: esquema `supabase_prod_schema.sql` cargado (`26` tablas con RLS habilitado + policies de Storage `supplies` y `private-pdfs` + `[auth.mfa.totp]` habilitado).
- [ ] Observabilidad: Sentry operativo en `duoc-uc-nd` (`0` issues nuevos, releases automáticos solo en `main` y tags `v*.*.*`); `/api/v1/metrics` validado con Prometheus + Grafana y carga k6 aprobada (`p95 < 500 ms`, `0` errores `5xx`).
- [ ] Pruebas y seguridad: `pnpm test` en `api` (`14/14` suites / `91/91` tests), `pnpm run lint` y `pnpm run build` en `api` y `web`, `pnpm audit` y Snyk en `0` CVEs, SonarCloud Quality Gate en `Passed` y suite Playwright smoke en verde.
- [ ] Merge controlado de `develop` → `main` en `api` y `web` y verificación final del despliegue nativo en Render.
