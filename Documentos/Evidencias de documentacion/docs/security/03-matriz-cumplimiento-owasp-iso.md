# 03 — Matriz de Cumplimiento OWASP Top 10:2025 / ISO 27001 / Ley 21.719

| Código OWASP 2025 | Control ISO 27001 (ref.) | Estado | Controles implementados | Brechas / Plan de acción |
| :--- | :--- | :---: | :--- | :--- |
| **A01** Broken Access Control | A.5.15 / A.8.3 | Cubierto *(1 rol)* | `SupabaseAuthGuard` global (`aal2`), RLS en `26/26` tablas `public.*`, Storage `supplies` restringido a `authenticated, service_role`, `@fastify/middie >=9.3.10`. | Agregar `RolesGuard` cuando existan múltiples roles. |
| **A02** Security Misconfiguration | A.8.9 | Cubierto | Helmet, HSTS, CORS estricto, Swagger/Scalar deshabilitados en prod, secretos obligatorios (`COOKIE_SECRET`, `POST_SALES_HMAC_SECRET`), GitHub Actions fijadas por SHA. | Evaluar remover `'unsafe-inline'` en CSP `scriptSrc`. |
| **A03** Software Supply Chain | A.8.8 / A.5.21 | Cubierto | `api` migrada a **NestJS 11 + Fastify 5** (`0` CVEs) y `web` con `0` CVEs (`exceljs` + `archiver >=7.0.1`, `cross-spawn >=7.1.2`, `unzipper >=0.12.5`) validados por Snyk, `pnpm audit` y SonarCloud SCA. | Mantener monitoreo continuo en cada release con sincronización a `documentos`. |
| **A04** Cryptographic Failures | A.8.24 | Parcial | HSTS, `argon2`, `crypto.randomUUID()`, HMAC-SHA256 + `timingSafeEqual`, cifrado en reposo de Supabase. | Evaluar cifrado PII a nivel de columna (`blind_index`, HU-28 en Fase-F). |
| **A05** Injection | A.8.28 | Cubierto | `ZodValidationPipe` global, Drizzle parametrizado, `0` `dangerouslySetInnerHTML`/`eval`, preview email en `<iframe sandbox="">`, parsers lineales sin backtracking. | Reemplazar `sql.raw` de casts de enums por parámetros casteados en refactor futuro. |
| **A06** Insecure Design | A.8.25 | Cubierto | Rate limit global + `@Throttle` en `/auth/*`, `bodyLimit: 10MB`, validación de stock en servidor (`FOR UPDATE`), `POST /orders` bloqueado. | Mantener pruebas de carga k6 en nuevas integraciones. |
| **A07** Authentication Failures | A.8.5 | Cubierto | Supabase Auth + MFA TOTP (`aal2`) obligatorio, sin registro público, `@Throttle` + bloqueo tras `5` fallos verificado en Jest y k6. | Verificar que `VITE_BYPASS_AUTH_GUARD` no exista en builds de prod. |
| **A08** Software & Data Integrity | A.8.26 | Cubierto *(activas)* | Shopify HMAC-SHA256, Resend Svix HMAC-SHA256 (`5 min` replay window), enlaces públicos firmados y Actions por commit SHA. | Agregar verificación de origen al activar el adaptador de Mercado Libre (Fase-F). |
| **A09** Security Logging & Alerting | A.8.15 / A.8.16 | Cubierto | Sentry para `500+` y releases, `audit_logs` de negocio, logs `[SECURITY_REJECT]` para `401`/`403`/`429` y stack Prometheus + Grafana operativo. | Configurar reglas de alerta automática en Sentry/Grafana para producción. |
| **A10** Exceptional Conditions | A.8.28 | Cubierto | `SecurityExceptionFilter` oculta stack traces en prod, `Cache-Control: no-store`, transacciones ACID, `0` errores `5xx` bajo carga k6. | Loguear errores en bloques `ensureSchema`. |

## Cumplimiento Ley N° 21.719 (Protección de Datos Personales — Chile)

- Anonimización irreversible de clientes (`Derecho al Olvido`) preservando métricas de ventas.
- Baja de comunicaciones en 1 clic firmada con HMAC (`GET/POST /api/v1/post-sales/unsubscribe`, RFC 8058).
