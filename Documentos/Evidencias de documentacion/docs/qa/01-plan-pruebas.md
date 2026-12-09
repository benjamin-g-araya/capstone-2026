# 01 — Plan de Pruebas (QA)

## Niveles de Prueba

1. **Pruebas Unitarias y de Arquitectura (`api/`):** Jest (`14` suites / `91` tests), incluyendo validación de límites de N-Capas y principios SOLID —con énfasis en `S` (SRP) y `D` (DIP) en el MVP— (`test/architecture/architecture-solid.spec.ts`) y métricas Prometheus (`metrics.service.spec.ts`).
2. **Pruebas End-to-End (`web/`):** Playwright en TypeScript (`.spec.ts`):
   - **Suite smoke CI (`tests/smoke/ci-smoke.spec.ts`):** `4/4` pruebas autocontenidas en Chromium (~27s) para login claro/oscuro, rutas protegidas, 2FA mockeado y vista móvil.
   - **Suites completas (`tests/auth`, `tests/customers`, `tests/inventory`, `tests/overview`, `tests/post-sales`, `tests/sales`, `tests/responsive`, `tests/security`):** Ejecución contra API + Supabase local.
3. **Pruebas de Carga y Estrés (`api/test/k6/load-test.js`):** k6 vía Docker (`pnpm run test:k6`) validando `health_stress` (hasta 50 VUs), barrera JWT (`401`) y bloqueo por fuerza bruta (`429`) con umbral `p95 < 500 ms` y `< 1%` de errores inesperados.
4. **Pruebas de Base de Datos:** Carga limpia de `supabase_prod_schema.sql` con `psql -v ON_ERROR_STOP=1` validando `26` tablas, Foreign Keys, triggers y RLS.
