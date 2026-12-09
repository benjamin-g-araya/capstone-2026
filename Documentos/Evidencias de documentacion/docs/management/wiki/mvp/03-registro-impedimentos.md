# 🚧 Registro de Impedimentos — LUM Natural Care

**Resumen del registro:** 10 impedimentos registrados entre Sprint 1 y Sprint 7 · **10/10 Resueltos (🟢 100%)**

[[_TOC_]]

---

## 📌 Sprint 1

### 🟢 Impedimento #01 (`02/10`) — Resuelto

- **Responsable:** @BENJAMIN. GONZALEZ ARAYA
- **Descripción:** Limitaciones en capas gratuitas Cloud y bloqueos con cuentas estudiantiles retrasaron la configuración inicial de entornos, despliegue y base de datos.
- **Plan de acción:** Configurar Supabase local sobre Docker para desarrollo sin consumir cuota en la nube y estandarizar el despliegue sobre Render + GitHub Actions.
- **Ítems afectados:** #139 · #140

### 🟢 Impedimento #02 (`07/10`) — Resuelto

- **Responsable:** @ALEXIS GASTON MARGAS ARCE
- **Descripción:** Cambio de alcance tras reuniones con el cliente: se requirió separar el inventario en Productos e Insumos, añadir políticas RLS en Storage (`supplies`) y corregir desajustes de métodos HTTP (`PUT`/`PATCH`).
- **Plan de acción:** Dividir el modelo en dos entidades independientes, aplicar las políticas RLS sobre `storage.objects` (restringiendo escritura/borrado a `authenticated, service_role`) y soportar `@Put` y `@Patch` en los controladores de inventario.
- **Ítems afectados:** #156 · #160 · #161

---

## 📌 Sprint 2

### 🟢 Impedimento #03 (`15/10`) — Resuelto

- **Responsable:** @ALEXIS GASTON MARGAS ARCE
- **Descripción:** El cliente confirmó que no utiliza recetas fijas exactas por unidad fabricada, sino consumos decimales variables de insumos (ej. 0,05 ml) y control individual por lotes y vencimientos.
- **Plan de acción:** Incorporar la bandeja de ajustes pendientes (`pending_supply_adjustments`, `HU-36`) con consumo decimal en unidad base (`numeric(14,5)`) y trazabilidad FEFO (`product_batches` y `supply_batches`, `HU-32`).
- **Ítems afectados:** #163 · #169 · `HU-32` · `HU-36`

---

## 📌 Sprint 3

### 🟢 Impedimento #04 (`24/10`) — Resuelto

- **Responsable:** @BENJAMIN. GONZALEZ ARAYA
- **Descripción:** Dificultad para validar firmas criptográficas HMAC de webhooks de Shopify en entorno local sin dominio público y riesgo de duplicación de stock por eventos simultáneos (`products/update` e `inventory_levels/update`).
- **Plan de acción:** Habilitar `rawBody` en Fastify, exponer el entorno local mediante túnel `cloudflared` para pruebas reales y aplicar bloqueos transaccionales `FOR UPDATE` con validación de idempotencia.
- **Ítems afectados:** #183 · #184 · #185

---

## 📌 Sprint 4

### 🟢 Impedimento #05 (`02/11`) — Resuelto

- **Responsable:** @BENJAMIN. GONZALEZ ARAYA
- **Descripción:** Decisión arquitectónica pendiente (`PENDIENTE-DECISION`) sobre gestionar la autenticación desde el backend NestJS o usar el cliente de Supabase directo en el frontend, además de proteger el acceso contra fuerza bruta.
- **Plan de acción:** Centralizar el control de acceso en NestJS mediante `SupabaseAuthGuard` global con **MFA TOTP obligatorio (Google Authenticator / `aal2`)**, `@Throttle` estricto en `/auth/*` y bloqueo temporal de 15 min tras 5 intentos fallidos por cuenta.
- **Ítems afectados:** #149 · #150

### 🟢 Impedimento #06 (`05/11`) — Resuelto _(diferido a Fase-F)_

- **Responsable:** @NICOLAS GIOVANNI DIAZ PAVEZ
- **Descripción:** Restricciones de credenciales productivas y entorno sandbox de Mercado Libre impidieron validar en vivo el flujo OAuth2 y recepción de webhooks IPN.
- **Plan de acción:** Dejar normalizado el origen `MERCADO_LIBRE` en el esquema de productos/ventas y encapsulado el controlador receptor para activación futura sin bloquear la sincronización operativa de Shopify (diferida a Backlog Futuro Post-MVP / Fase-F).
- **Ítems afectados:** #187 · #188 · #189 · #256

---

## 📌 Sprint 5

### 🟢 Impedimento #07 (`12/11`) — Resuelto

- **Responsable:** @ALEXIS GASTON MARGAS ARCE
- **Descripción:** Proliferación de ramas paralelas en los repositorios `api` y `web`, generando conflictos al integrar cambios compartidos en componentes UI (`Select`, `Modal`) y dependencias entre módulos.
- **Plan de acción:** Unificar el flujo de integración en `develop` (depurando ramas obsoletas locales y remotas), auditar diferencias previas con `git diff --stat` y refactorizar `customers`, `inventory` y `sales` bajo estructura SOLID modular.
- **Ítems afectados:** #193 · #196 · #201

---

## 📌 Sprint 6

### 🟢 Impedimento #08 (`18/11`) — Resuelto _(diferido a Fase-F)_

- **Responsable:** @NICOLAS GIOVANNI DIAZ PAVEZ
- **Descripción:** Política de cobro de Meta por plantillas utilitarias (HSM) de WhatsApp Business API (`PENDIENTE-DECISION`), incompatible con la restricción de operar sin costos fijos mensuales solicitada por el cliente.
- **Plan de acción:** Validar el impacto con LUM Natural Care; pivotear el envío automatizado de seguimientos y campañas a correo electrónico vía Resend con editor visual modular (`HU-34`) y firma Svix en webhooks, manteniendo WhatsApp como canal asistido (integración Meta diferida a Backlog Futuro Fase-F).
- **Ítems afectados:** #207 · #209 · `HU-34`

---

## 📌 Sprint 7

### 🟢 Impedimento #09 (`25/11`) — Resuelto

- **Responsable:** @ALEXIS GASTON MARGAS ARCE
- **Descripción:** Fallos al importar planillas `.xlsx` guardadas desde Excel en español (filas agrupadas en Columna A por separador `;`), PDFs comprimidos de Office, alertas de reparación OpenXML y vulnerabilidades sin parche en `xlsx@0.18.5`.
- **Plan de acción:** Integrar `pdfjs-dist` para lectura real de PDFs, normalizar filas empaquetadas en `quote-import-parser.ts` y migrar tanto la generación como la lectura `.xlsx` 100% a `exceljs`, eliminando `xlsx@0.18.5` (`0` CVEs en `web`).
- **Ítems afectados:** #218 · #222 · `HU-35`

### 🟢 Impedimento #10 (`28/11`) — Resuelto

- **Responsable:** @ALEXIS GASTON MARGAS ARCE
- **Descripción:** Fallo en vinculación de componentes de Kits/Sets (`product_kit_items`), columnas `NOT NULL` faltantes (`code`, `origin`) al insertar en `sales_channels`, exposición de telemetría en `GET /health` y violaciones de límites de N-Capas detectadas en pruebas automatizadas.
- **Plan de acción:** Reemplazar arreglos SQL crudos por `inArray()` en Drizzle, completar campos obligatorios en `sales_channels`, acotar `GET /health` en producción, habilitar RLS en las 26/26 tablas `public.*`, conectar Sentry (`lum-api`/`lum-web`) y validar cierre con 86/86 tests Jest/SOLID en verde.
- **Ítems afectados:** #222 · #223 · #225 · `HU-33`
