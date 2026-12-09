# 🗓️ Registro de Reuniones de Seguimiento (Daily / Weekly Meetings) — LUM Natural Care

**Cobertura del registro:** Fase 0 a Sprint 7 (`17/08` al `30/11`) · **10 sesiones de sincronización documentadas**

[[_TOC_]]

> Debido a la modalidad académica del equipo y al trabajo en paralelo, las instancias de sincronización Scrum se realizaron con cadencia semanal y de control intermedio por iteración, desde el levantamiento inicial hasta el cierre del Sprint 7.

---

## 📌 Fase 0 — Levantamiento y Preparación (`17/08` al `30/09`)

### 🕒 Sesión 24/08

- **Avance:** Levantamiento inicial de requerimientos con Luis Marchant, revisión de planillas operativas de LUM Natural Care y definición del alcance MVP.
- **Siguiente jornada:** Formalizar el Product Backlog en Azure DevOps, definir la arquitectura Cliente-Servidor en 3 niveles y N-Capas (NestJS + React) y estructurar el modelo relacional base.
- **Ítems vinculados:** #138 · #139

### 🕒 Sesión 14/09

- **Avance:** Definición de repositorios, convención de ramas Git, gestión de variables sensibles y levantamiento del entorno base de desarrollo con NestJS y Vite.
- **Siguiente jornada:** Configurar Supabase local sobre Docker para trabajar sin restricciones de capas gratuitas en la nube y preparar el inicio del Sprint 1.
- **Ítems vinculados:** #139 · #140 · #141 · #142

---

## 📌 Sprints 1 y 2 — Inventario, Lotes FEFO, Modelos Base y Producción (`01/10` al `20/10`)

### 🕒 Sesión 05/10

- **Avance:** Separación del modelo de Inventario en Productos e Insumos según retroalimentación del cliente y aplicación de políticas RLS en Storage.
- **Siguiente jornada:** Completar el motor transaccional de Historial de Movimientos y el modal de reposición y ajuste manual de bodega.
- **Ítems vinculados:** #156 · #160 · #161 · #166 · #172

### 🕒 Sesión 15/10

- **Avance:** Implementación de modelos base de Ventas y Activity Log; levantamiento en taller de consumos decimales variables de insumos y control de vencimientos por lote.
- **Siguiente jornada:** Incorporar trazabilidad de lotes FEFO (`HU-32`), bandeja de ajustes pendientes de insumos (`HU-36`) y cerrar el flujo de producción y mermas.
- **Ítems vinculados:** #145 · #147 · #148 · #163 · #169 · `HU-32` · `HU-36`

---

## 📌 Sprints 3 y 4 — Ventas, Shopify, Seguridad y Cotizaciones (`21/10` al `08/11`)

### 🕒 Sesión 26/10

- **Avance:** Habilitación del motor de trabajos asíncronos, registro de ventas manuales (WhatsApp/Instagram) y túnel HTTPS para probar webhooks reales de Shopify.
- **Siguiente jornada:** Blindar la concurrencia de stock mediante bloqueos transaccionales `FOR UPDATE`, validación de idempotencia y pruebas unitarias en Jest.
- **Ítems vinculados:** #143 · #175 · #179 · #183 · #184 · #185

### 🕒 Sesión 03/11

- **Avance:** Definición de autenticación centralizada en NestJS con Supabase Auth + MFA TOTP obligatorio (Google Authenticator / `aal2`) y avance en configuración global y directorio CRM.
- **Siguiente jornada:** Cerrar el flujo de login con `@Throttle` y bloqueo por 5 intentos fallidos (15 min), completar el creador de cotizaciones con PDF institucional y diferir Mercado Libre y Kanban a Fase-F.
- **Ítems vinculados:** #149 · #153 · #197 · #218 · #221

---

## 📌 Sprints 5 y 6 — CRM, Ley 21.719, Post-Venta y Campañas Resend (`09/11` al `23/11`)

### 🕒 Sesión 12/11

- **Avance:** Consolidación del flujo de integración en rama compartida para resolver conflictos en componentes UI transversales y refactorización SOLID en frontend.
- **Siguiente jornada:** Finalizar la sincronización push hacia Shopify, completar la ficha detallada de clienta con anonimización (Ley N° 21.719) y validar modo claro/oscuro.
- **Ítems vinculados:** #193 · #195 · #201 · #202 · #203

### 🕒 Sesión 19/11

- **Avance:** Revisión de costos de plantillas HSM de Meta con el cliente y aprobación del pivote hacia envíos automatizados de correo y campañas mediante Resend (`HU-34`).
- **Siguiente jornada:** Completar el editor visual modular de plantillas, los envíos programados con firma Svix en webhooks, la tabla de priorización de casos y diferir WhatsApp API a Fase-F.
- **Ítems vinculados:** #204 · #207 · #208 · #210 · #211 · #212 · `HU-34`

---

## 📌 Sprint 7 — Kits/Sets, Mayoristas, Hardening OWASP y Cierre QA (`24/11` al `30/11`)

### 🕒 Sesión 26/11

- **Avance:** Integración del esquema dinámico JSONB de cotizaciones, descuentos mayoristas por SKU (`HU-35`), validación estricta de stock al confirmar pagos y corrección del importador de planillas Excel y PDF.
- **Siguiente jornada:** Migrar la lectura y generación Excel 100% a `exceljs` (eliminando `xlsx@0.18.5` vulnerable) y conectar los indicadores y gráficos del Dashboard.
- **Ítems vinculados:** #215 · #222 · #223 · #227 · #233 · `HU-35`

### 🕒 Sesión 29/11

- **Avance:** Corrección de vinculación de componentes de Kits/Sets (`HU-33`), limpieza de límites de N-Capas y principios SOLID (`S` y `D`), hardening OWASP Top 10:2025 (RLS en 26/26 tablas, `/health` seguro en prod, Sentry en `lum-api`/`lum-web`) y unificación en rama `develop`.
- **Siguiente jornada:** Ejecutar auditoría final de compilación, ESLint, 86/86 pruebas Jest/SOLID, `pnpm audit` (`0` CVEs en `web`) y suite E2E Playwright para cerrar el Sprint 7 y formalizar el backlog Post-MVP (Fase-F).
- **Ítems vinculados:** #222 · #225 · #233 · #234 · #235 · `HU-33` · `HU-35`
