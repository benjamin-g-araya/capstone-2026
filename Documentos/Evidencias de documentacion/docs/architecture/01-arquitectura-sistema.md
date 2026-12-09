# 01 — Arquitectura del Sistema (LUM Natural Care)

## Enfoque Arquitectónico Oficial

El sistema **LUM Natural Care** sigue un modelo **Cliente-Servidor en 3 Niveles (3-Tier)** con un backend diseñado como **Monolito Modular**, organizado por dominios mediante **Screaming Architecture** y estructurado internamente en **N-Capas (4 capas por módulo)** más una **capa transversal de Infraestructura**.

En cuanto a principios de diseño **SOLID**, la estrategia del proyecto es adoptarlos en su totalidad de manera progresiva; **para este MVP se priorizaron `S` (Single Responsibility Principle — SRP) y `D` (Dependency Inversion Principle — DIP)**, verificados de forma continua mediante pruebas automatizadas (`test/architecture/architecture-solid.spec.ts`).

## Vista de Niveles y Capas (3-Tier + N-Capas + Infraestructura Transversal)

```text
+-------------------------------------------------------------------------+
|                  TIER 1 — INTERFAZ DE USUARIO (UI)                      |
|           SPA React 19 + Vite 8 + TanStack Query (web/, Render)         |
+------------------------------------+------------------------------------+
                                     | HTTPS / JSON (/api/v1, JWT AAL2)
                                     v
+-------------------------------------------------------------------------+
|       TIER 2 — BACKEND / LÓGICA DE NEGOCIO (Monolito Modular)           |
|              NestJS 11 + Fastify 5 (api/, Render)                       |
|                                                                         |
|  Módulos por Screaming Architecture:                                    |
|    customers/  |  inventory/  |  sales/  |  post-sales/                 |
|                                                                         |
|  4 Capas internas por módulo (N-Capas + SOLID S y D):                   |
|    1. Presentation  (presentation/: Controllers REST, DTOs, Zod)        |
|    2. Application   (application/: Services / Casos de Uso)             |
|    3. Domain Model  (domain/: Entidades puras, reglas e interfaces DIP) |
|    4. Persistence   (infrastructure/: Repositorios Drizzle y esquemas)  |
+-------------------+-----------------------------------+-----------------+
                    | SQL parametrizado (Drizzle ORM)   | Capa Transversal
                    v                                   v
+--------------------------------------+  +-------------------------------+
|      TIER 3 — DATA / BASE DE DATOS   |  |  INFRAESTRUCTURA TRANSVERSAL  |
|   Supabase PostgreSQL (26 tablas     |  |  - api/src/core/ (DB, Auth    |
|   con RLS) + Supabase Storage        |  |    JWT/MFA AAL2, Helmet,      |
|                                      |  |    Rate-Limit, /metrics)      |
|                                      |  |  - Externos: Shopify, Resend, |
|                                      |  |    Sentry, Prometheus/Grafana |
+--------------------------------------+  +-------------------------------+
```

## Detalle de las 4 Capas del Tier 2 (`api/src/modules/*`)

- **1. Presentation (`presentation/`):** Controladores REST (`/api/v1/*`) y DTOs de entrada/salida validados con Zod. No ejecuta SQL ni lógica de negocio (SRP).
- **2. Application (`application/`):** Servicios de casos de uso y orquestación transaccional (`products`, `inventory-movements`, `quotes`, `customers`, `post-sales`). Depende de interfaces definidas en `domain/` (DIP).
- **3. Domain Model (`domain/`):** Entidades puras en TypeScript, reglas e invariantes de negocio (FEFO, kits, márgenes, IVA) e interfaces de repositorio (`*.port.ts`) que invierten la dependencia hacia la capa de persistencia (DIP). Sin dependencias de NestJS ni Drizzle.
- **4. Persistence (`infrastructure/`):** Implementación concreta de las interfaces de repositorio mediante Drizzle ORM (`drizzle-*.repository.ts`), esquemas relacionales PostgreSQL (`*.schema.ts`) y clientes de integración.

## Capa Transversal de Infraestructura (`api/src/core/`)

Agrupa servicios compartidos por todos los módulos de negocio: conexión y pool de base de datos (`database/`), autenticación y autorización global (`security/auth/` con Supabase Auth JWT + MFA `aal2`), manejo centralizado de excepciones (`SecurityExceptionFilter`), salud del sistema (`health/`), paginación (`pagination/`) y métricas Prometheus (`metrics/`).

## Estrategia de Principios SOLID (Proyecto vs. MVP)

- **Visión del proyecto:** Adoptar progresivamente los **5 principios SOLID** (`S`, `O`, `L`, `I`, `D`) en backend y frontend.
- **Énfasis del MVP (`S` y `D`):**
  - **`S` (Single Responsibility Principle):** separación estricta entre capa HTTP, casos de uso, reglas de dominio y acceso a datos.
  - **`D` (Dependency Inversion Principle):** los servicios de `application/` dependen de abstracciones (`*.port.ts` inyectadas por tokens `Symbol`) y no de Drizzle/PostgreSQL directamente.
- **Evolución post-MVP (`O`, `L`, `I`):** aplicados de forma inicial en controles UI extensibles y DTOs acotados, con consolidación progresiva en fases posteriores.
