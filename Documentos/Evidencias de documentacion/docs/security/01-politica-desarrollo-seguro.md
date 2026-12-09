# 01 — Política de Desarrollo Seguro (SDLC)

## 1. Objetivo

Establecer controles obligatorios de seguridad en el ciclo de vida de desarrollo de los repositorios `api`, `web` y `documentos` de **LUM Natural Care**, alineados con **OWASP Top 10:2025**, **ISO/IEC 27001** y la **Ley N° 21.719 (Chile)**.

## 2. Reglas Obligatorias de Código y Repositorios

1. **Gestión de secretos:** Prohibido versionar `.env`, tokens OAuth, claves `service_role` o secretos HMAC en Git. En `NODE_ENV=production`, la API debe fallar al iniciar si faltan `COOKIE_SECRET`, `POST_SALES_HMAC_SECRET`, `SHOPIFY_WEBHOOK_SECRET` o `RESEND_WEBHOOK_SECRET`. Gitleaks CLI valida el historial en CI.
2. **Validación de entradas:** Todo payload externo debe validarse con `ZodValidationPipe` en backend y consultas parametrizadas en Drizzle ORM.
3. **Autenticación y acceso:** Todas las rutas de negocio requieren JWT válido de Supabase Auth con segundo factor TOTP verificado (`aal2`), salvo rutas explícitamente `@Public()` (webhooks firmados, health, metrics, login y enlaces HMAC).
4. **Control de dependencias (SCA):** Ejecutar **Snyk**, `pnpm audit` y **SonarCloud SCA** antes de liberar a producción; fijar overrides seguros en `pnpm-workspace.yaml` y evitar librerías sin mantenimiento (ej. `xlsx` reemplazada por `exceljs` con `archiver >=7.0.1`).
5. **Seguridad en CI/CD:** Fijar todas las GitHub Actions de terceros por commit SHA completo (compatibles con Node 24), restringir `permissions` por job y evitar evaluar `secrets.*` dentro de expresiones `if:`.
6. **Flujo de ramas:** Desarrollo integrado y verificado en `develop`; merges a `main` solo tras pasar lint, build, pruebas automatizadas (`jest` + `playwright`) y controles de seguridad.
