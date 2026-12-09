# 02 — Arquitectura de Seguridad y Modelo de Amenazas (Threat Model)

Este documento describe el **Modelo de Amenazas** de **LUM Natural Care**, detallando los puntos de entrada de datos, los límites de confianza (_trust boundaries_), el flujo de autenticación/autorización, el almacenamiento de datos críticos y las mitigaciones alineadas a **STRIDE**, **OWASP Top 10:2025** y la **Ley N° 21.719**.

---

## Diagrama de Flujo de Datos y Fronteras de Confianza

```mermaid
flowchart TB
    subgraph EXT["🌐 Zona Externa (No confiable — Internet Pública)"]
        USER["👤 Administrador LUM\n(Navegador SPA React)"]
        CLIENTA["📧 Clienta Final\n(Enlace baja / feedback)"]
        SHOPIFY["🛒 Shopify\n(Webhooks pedidos/stock)"]
        RESEND_WH["✉️ Resend / Svix\n(Webhooks entrega/rebote)"]
    end

    subgraph EDGE["🛡️ Frontera Perimetral y Autenticación (API NestJS + Fastify)"]
        RL["Rate Limit + @Throttle\n(5–10 req/min en /auth/*\nbodyLimit 10 MB)"]
        AUTH_FLOW["AuthService\n(Supabase Auth + MFA TOTP aal2\nBloqueo 5 fallos / 15 min)"]
        GUARD["SupabaseAuthGuard\n(Verificación JWT + AAL2)"]
        HMAC["Validadores Criptográficos\n(Shopify HMAC-SHA256,\nSvix 5 min, Token HMAC)"]
        ZOD["Validación de Entrada\n(Zod + exceljs / pdfjs-dist)"]
        FILTER["SecurityExceptionFilter\n(Redacción prod + no-store\n+ log SECURITY_REJECT)"]
    end

    subgraph DATA["🔒 Zona de Datos Críticos (Supabase + Observabilidad)"]
        PG[("PostgreSQL (Supabase)\n26/26 tablas public.* con RLS\nKardex append-only + PII")]
        STORAGE[("Supabase Storage\nsupplies: authenticated/service_role\nprivate-pdfs: solo service_role")]
        SENTRY["📡 Sentry\n(lum-api / lum-web)\nErrores 500+ sin PII"]
    end

    USER -->|"HTTPS /api/v1/auth/*"| RL
    RL --> AUTH_FLOW
    AUTH_FLOW -->|"JWT aal2"| USER

    USER -->|"HTTPS Bearer JWT (aal2)\n+ Excel/PDF cotizaciones"| RL
    RL --> GUARD --> ZOD --> PG
    USER -->|"Bearer JWT (authenticated)"| STORAGE

    SHOPIFY -->|"X-Shopify-Hmac-Sha256"| HMAC --> ZOD
    RESEND_WH -->|"svix-signature + timestamp"| HMAC --> ZOD
    CLIENTA -->|"Token HMAC firmado"| HMAC --> ZOD

    ZOD -->|"Transacciones ACID\nFOR UPDATE"| PG
    ZOD -->|"PDFs institucionales"| STORAGE
    GUARD -.->|"401 / 403 / 429"| FILTER
    FILTER -.->|"Errores 500+"| SENTRY
```

---

## Puntos de Entrada de Datos y Validación

| Punto de entrada | Tipo de tráfico | Mecanismo de autenticación / integridad | Validación de payload |
| :--- | :--- | :--- | :--- |
| `/api/v1/auth/*` | Login, MFA TOTP (`enroll` / `verify`) y recuperación | `@Throttle` estricto + bloqueo de `15 min` tras `5` intentos fallidos + Supabase Auth | DTOs validados con Zod y sanitización en frontend |
| `/api/v1/*` (módulos internos) | Gestión de inventario, ventas, CRM, cotizaciones y postventa | `SupabaseAuthGuard` global exigiendo JWT válido con `aal2` | Esquemas Zod + validación de stock transaccional (`FOR UPDATE`) |
| `/api/v1/webhooks/shopify/*` | Eventos de pedidos y stock | Firma `X-Shopify-Hmac-Sha256` sobre `rawBody` (`timingSafeEqual`) | Idempotencia por ID de evento + Zod |
| `/api/v1/webhooks/resend` | Eventos de entrega, rebote y quejas de correo | Firma Svix (`svix-id`, `svix-timestamp`, `svix-signature`, ventana `5 min`) | Validación de estructura del evento |
| `/api/v1/post-sales/public/*` | Baja de correos y feedback de clientas | Token HMAC-SHA256 firmado con `POST_SALES_HMAC_SECRET` | Verificación temporal y de firma antes de escribir |
| Importador Excel / PDF (`web`) | Planillas `.xlsx`, `.csv` y `.pdf` de cotizaciones | Sesión autenticada `aal2` | Parsing seguro en cliente con `exceljs` y `pdfjs-dist` (`0` CVEs en `web`) |
| `/api/v1/health`, `/health/live` y `/metrics` | Monitoreo de disponibilidad y Prometheus | Público solo para liveness/métricas; `/metrics` exento de rate-limit; `/health` redactado en prod | Solo lectura (`GET`) |

---

## Activos Críticos Protegidos

- **Datos personales (PII) de clientas:** nombres, correos, teléfonos, direcciones e historial de compras (`customers`, `sales`, `quotations`), protegidos mediante RLS y derecho al olvido irreversible (Ley N° 21.719).
- **Credenciales y secretos operativos:** claves de Supabase (`service_role`), `COOKIE_SECRET`, `POST_SALES_HMAC_SECRET`, secretos HMAC de Shopify y Svix/Resend (obligatorios en producción; jamás expuestos al cliente).
- **Integridad de inventario y contabilidad operativa:** stock de productos, lotes FEFO (`product_batches`, `supply_batches`), Kits/Sets (`product_kit_items`) e historial de movimientos (`product_movements` / `supply_movements` append-only).
- **Documentos y archivos:** imágenes de catálogo (`supplies`) y PDFs institucionales (`private-pdfs`).

---

## Matriz de Amenazas (STRIDE) y Mitigaciones

| Categoría STRIDE | Amenaza concreta | Controles implementados | Riesgo residual |
| :--- | :--- | :--- | :--- |
| **Spoofing** | Acceso no autorizado por credenciales robadas o fuerza bruta; suplantación de webhooks | Supabase Auth + MFA TOTP (`aal2`) obligatorio; `@Throttle` + bloqueo tras `5` fallos (`15 min`); HMAC-SHA256 con `timingSafeEqual` en Shopify y Svix en Resend | Bajo |
| **Tampering** | Manipulación de precios, stock negativo por concurrencia o payloads maliciosos | Validación estricta con Zod; precios congelados por línea de venta; bloqueos `FOR UPDATE` en transacciones ACID; historial de movimientos append-only | Bajo |
| **Repudiation** | Negación de cambios críticos en stock, ventas o anonimizaciones | Registro en `audit_logs`, trazas `[SECURITY_REJECT]` para `401`/`403`/`429`, Sentry y métricas Prometheus/Grafana | Bajo |
| **Information Disclosure** | Exposición de datos vía PostgREST, stack traces, `/health` o fuga de PII | RLS activo en `26/26` tablas `public.*`; `SecurityExceptionFilter` oculta detalles internos en producción; `Cache-Control: no-store` en errores; `/health` redactado en prod; anonimización irreversible | Bajo |
| **Denial of Service** | Saturación de endpoints de login o ráfagas masivas de tráfico | `bodyLimit: 10 MB`, `@fastify/rate-limit` (verificado con k6: `1.724` bloqueos `429` sin caída), `ThrottlerGuard` global y `@Throttle` en `/auth/*` | Bajo |
| **Elevation of Privilege** | Acceso directo a buckets de Storage o rutas administrativas sin MFA | Storage `supplies` restringido a `authenticated, service_role`; `private-pdfs` solo `service_role`; `SupabaseAuthGuard` bloquea tokens `aal1` en rutas protegidas | Bajo |

---

## Automatización de Evidencias de Seguridad en CI/CD

En cada push a `main`/`develop`, tag de release (`v1.x.x`) o ejecución manual (`workflow_dispatch`), el workflow `.github/workflows/security-release-evidence.yml` (presente en `api` y `web`) genera y archiva automáticamente:

- **SCA:** reporte JSON de `pnpm audit` y reportes JSON/SARIF de **Snyk** (`api-snyk-sca.json`, `web-snyk-sca.json`).
- **SAST:** exportación del Quality Gate y métricas desde **SonarCloud** (`api-quality-gate.json`, `web-quality-gate.json`).
- **DAST:** escaneo **OWASP ZAP Baseline** contra la URL desplegada (`ZAP_TARGET_URL`), guardando `*-zap-report.html`, `*-zap-report.json` y `*-zap-report.md`.
- **Secretos:** escaneo del historial Git con **Gitleaks CLI** (`api-gitleaks.json`, `web-gitleaks.json`).
- **Respaldo auditable:** los reportes se suben como artefactos con retención de `90 días`, se sincronizan automáticamente hacia `lum-management-system/documentos` vía `DOCS_REPO_TOKEN` y se adjuntan al **GitHub Release** en tags `v*.*.*`.
