# 🎯 Eventos Clave (Review y Retrospective) — LUM Natural Care

**Ciclo documentado:** 7 Sprints cerrados (`11/10` al `30/11`) · **14 ceremonias registradas (7 Reviews + 7 Retrospectives)**

[[_TOC_]]

---

## 📊 Sprint 1 (`11/10`)

### 🔎 Sprint Review — Sprint 1

- **Asistentes:** @ALEXIS GASTON MARGAS ARCE, @BENJAMIN. GONZALEZ ARAYA, @NICOLAS GIOVANNI DIAZ PAVEZ, Luis Marchant (Dueño LUM Natural Care)
- **Evidencia / Demo:** Repositorio API y demo local (Supabase + React/NestJS)
- **Historias revisadas (🟢 Closed):** #139 · #156 · #160 · #166 · #172
- **Feedback recibido:** El cliente validó la separación del inventario en Productos e Insumos por tratarse de flujos operativos distintos. Se solicitó usar el término _Historial de movimientos_ en lugar de _Kardex_ para facilitar la comprensión diaria en bodega, y se aprobó la carga de fotografías y el registro de entradas y salidas con motivo.

### 🔁 Sprint Retrospective — Sprint 1

- **Seguir haciendo:** Validar rápido las pantallas de Productos e Insumos con prototipos visuales antes de cerrar lógica compleja; usar Supabase local en Docker para evitar límites de capas gratuitas.
- **Dejar de hacer:** Subestimar el tiempo de configuración inicial de entornos, políticas RLS de Storage y curva de aprendizaje de Azure DevOps; acumular cambios antes de contrastar supuestos con el cliente.
- **Empezar a hacer:** Dividir trabajo en paralelo según fortalezas técnicas y validar cambios de modelo de datos en reuniones cortas antes de construir las pantallas definitivas.

---

## 📊 Sprint 2 (`20/10`)

### 🔎 Sprint Review — Sprint 2

- **Asistentes:** @ALEXIS GASTON MARGAS ARCE, @BENJAMIN. GONZALEZ ARAYA, @NICOLAS GIOVANNI DIAZ PAVEZ, Luis Marchant (Dueño LUM Natural Care)
- **Evidencia / Demo:** Demo de vinculación Productos–Insumos, lotes FEFO, ajustes pendientes de insumos y registro de producción
- **Historias revisadas (🟢 Closed):** #145 · #163 · #169 · `HU-32` · `HU-36`
- **Diferida a Post-MVP (🔵 Fase-F):** #146
- **Feedback recibido:** El cliente aclaró que en producción trabaja con consumos decimales variables de insumos (ej. 0,05 ml) y requiere control de elaboración y vencimiento por lote. Se validó la trazabilidad FEFO (`HU-32`), la bandeja de ajustes pendientes (`HU-36`) y el modelo base de ventas con precios congelados por línea.

### 🔁 Sprint Retrospective — Sprint 2

- **Seguir haciendo:** Mantener la arquitectura modular en 4 capas (N-Capas) aplicando SRP y DIP (SOLID), que permitió sumar FEFO y ajustes pendientes sin romper endpoints previos.
- **Dejar de hacer:** Asumir reglas de descuento automático de recetas antes de confirmar cómo se miden realmente los insumos en taller.
- **Empezar a hacer:** Mantener la creación de tablas y columnas de forma idempotente y reflejar siempre cada cambio en `supabase_prod_schema.sql`.

---

## 📊 Sprint 3 (`30/10`)

### 🔎 Sprint Review — Sprint 3

- **Asistentes:** @ALEXIS GASTON MARGAS ARCE, @BENJAMIN. GONZALEZ ARAYA, @NICOLAS GIOVANNI DIAZ PAVEZ, Luis Marchant (Dueño LUM Natural Care)
- **Evidencia / Demo:** Pruebas de Webhooks Shopify en vivo vía túnel HTTPS
- **Historias revisadas (🟢 Closed):** #143 · #175 · #179 · #183
- **Feedback recibido:** Se confirmó la recepción en tiempo real de pedidos de Shopify y el registro manual de ventas por WhatsApp/Instagram. Se validó operar el ajuste de stock mediante variaciones transaccionales (+ Agregar / Descontar) para evitar sobrescrituras ante ventas simultáneas.

### 🔁 Sprint Retrospective — Sprint 3

- **Seguir haciendo:** Probar webhooks con tráfico real desde Shopify vía túnel HTTPS para detectar condiciones de carrera (`FOR UPDATE` e idempotencia) a tiempo; respaldar refactorizaciones con Jest.
- **Dejar de hacer:** Depender de pruebas manuales repetitivas para validar flujos conectados entre frontend y backend.
- **Empezar a hacer:** Automatizar pruebas E2E críticas con Playwright por módulo tras cada cierre de funcionalidad.

---

## 📊 Sprint 4 (`08/11`)

### 🔎 Sprint Review — Sprint 4

- **Asistentes:** @ALEXIS GASTON MARGAS ARCE, @BENJAMIN. GONZALEZ ARAYA, @NICOLAS GIOVANNI DIAZ PAVEZ, Luis Marchant (Dueño LUM Natural Care)
- **Evidencia / Demo:** Demo de Login con MFA TOTP, CRM y Creador de Cotizaciones PDF
- **Historias revisadas (🟢 Closed):** #149 · #153 · #197 · #218
- **Diferidas a Post-MVP (🔵 Fase-F):** #187 · #199 · #229
- **Feedback recibido:** El cliente destacó el ahorro de tiempo en el creador de cotizaciones con cálculo reactivo de descuentos mayoristas, envío e IVA (19%) y descarga de PDF institucional. Se priorizaron los precios mayoristas por SKU (`HU-35`) y los Sets/Kits armados a pedido (`HU-33`), dejando Mercado Libre encapsulado para Fase-F.

### 🔁 Sprint Retrospective — Sprint 4

- **Seguir haciendo:** Paralelizar CRM, Autenticación y Cotizaciones para mantener el cronograma; centralizar el acceso en NestJS con Supabase Auth + MFA TOTP (`aal2`), `@Throttle` y bloqueo por 5 intentos fallidos.
- **Dejar de hacer:** Mantener múltiples ramas paralelas en `api` y `web` sin una cadencia fija de integración.
- **Empezar a hacer:** Unificar la integración en `develop`, depurar ramas antiguas y revisar `git diff --stat` antes de cada merge.

---

## 📊 Sprint 5 (`16/11`)

### 🔎 Sprint Review — Sprint 5

- **Asistentes:** @ALEXIS GASTON MARGAS ARCE, @BENJAMIN. GONZALEZ ARAYA, @NICOLAS GIOVANNI DIAZ PAVEZ, Luis Marchant (Dueño LUM Natural Care)
- **Evidencia / Demo:** Demo de ficha de clienta, anonimización y sincronización push con Shopify
- **Historias revisadas (🟢 Closed):** #193 · #201
- **Diferidas a Post-MVP (🔵 Fase-F):** #190 · #256
- **Feedback recibido:** Se validó la ficha de clienta con historial multicanal agrupado por transacción y el flujo irreversible de anonimización (Ley N° 21.719). Se ajustó el ancho del modal de historial y la visualización de hora local de Chile.

### 🔁 Sprint Retrospective — Sprint 5

- **Seguir haciendo:** Refactorización SOLID de `customers`, `inventory` y `sales` y uso de componentes UI compartidos con soporte consistente de modo claro y oscuro.
- **Dejar de hacer:** Acumular cambios de diseño en componentes transversales sin verificar su impacto en las vistas de los demás módulos.
- **Empezar a hacer:** Ejecutar `pnpm run build` y revisión visual en ambos temas antes de subir cambios a la rama compartida.

---

## 📊 Sprint 6 (`23/11`)

### 🔎 Sprint Review — Sprint 6

- **Asistentes:** @ALEXIS GASTON MARGAS ARCE, @BENJAMIN. GONZALEZ ARAYA, @NICOLAS GIOVANNI DIAZ PAVEZ, Luis Marchant (Dueño LUM Natural Care)
- **Evidencia / Demo:** Demo de Seguimiento Post-Venta, editor visual de plantillas y envíos programados vía Resend
- **Historias revisadas (🟢 Closed):** #204 · #207 · #210 · `HU-34`
- **Diferida a Post-MVP (🔵 Fase-F):** #209
- **Feedback recibido:** Tras evaluar los costos de plantillas HSM de Meta, el cliente aprobó operar seguimientos y campañas vía Resend (`HU-34`), valorando el editor visual modular con vista previa segura y el enlace de baja firmado conforme a la Ley N° 21.719.

### 🔁 Sprint Retrospective — Sprint 6

- **Seguir haciendo:** Transparentar el impacto económico de APIs externas para pivotear a soluciones sostenibles sin costos fijos; mantener autonomía y coordinación para cerrar módulos completos.
- **Dejar de hacer:** Dejar pruebas E2E desactualizadas cuando cambian etiquetas o controles en la UI.
- **Empezar a hacer:** Actualizar selectores de Playwright y tests unitarios de Jest dentro de la misma iteración de cambio.

---

## 📊 Sprint 7 (`30/11`)

### 🔎 Sprint Review — Sprint 7

- **Asistentes:** @ALEXIS GASTON MARGAS ARCE, @BENJAMIN. GONZALEZ ARAYA, @NICOLAS GIOVANNI DIAZ PAVEZ, Luis Marchant (Dueño LUM Natural Care)
- **Evidencia / Demo:** Demo integral de cierre, esquema final de 26 tablas con RLS, Sentry (`lum-api` / `lum-web`) y reporte QA
- **Historias revisadas (🟢 Closed):** #215 · #222 · #227 · #233 · `HU-33` · `HU-35`
- **Diferidas a Post-MVP (🔵 Fase-F):** #231 · #236 · #251
- **Feedback recibido:** Aprobación integral de Cotizaciones (`HU-22`, `HU-35`) con bloqueo estricto por falta de stock, descuentos mayoristas por SKU, modo histórico (`is_historical`) y sincronización CRM solo en cotizaciones `Pagada`. Validación exitosa de plantillas `.xlsx` (migradas 100% a `exceljs`), `.csv` y `.pdf`, y despliegue de Sets/Kits (`HU-33`) en Inventario e Historial CRM.

### 🔁 Sprint Retrospective — Sprint 7

- **Seguir haciendo:** Auditoría automatizada previa al cierre (`build`, `ESLint`, `86/86` tests Jest/SOLID, Playwright, hardening OWASP Top 10:2025, `0` CVEs en `web` y monitoreo activo en Sentry) junto con documentación centralizada en `documentos/docs/` y ramas limpias en `develop`.
- **Dejar de hacer:** Mantener librerías con CVEs sin parche (`xlsx@0.18.5`) y postergar controles transversales como RLS en `public.*` o firma Svix en webhooks de Resend.
- **Empezar a hacer:** Mantener `build` + `lint` + `jest` + `pnpm audit` + Playwright como compuerta obligatoria antes de cada merge a `main`.
