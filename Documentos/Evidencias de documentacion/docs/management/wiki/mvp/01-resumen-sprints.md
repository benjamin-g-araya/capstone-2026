# 📊 Resumen de Sprints (Backlog y Burndown) — LUM Natural Care

**Resumen global del ciclo:** 7 Sprints completados · **29 Historias de Usuario** · **66 Tareas** · **95/95 ítems cerrados (100%)** · **10 Historias y 12 Tareas** priorizadas en Backlog Futuro (`Fase-F`)

[[_TOC_]]

## 📌 Resumen Global del Ciclo

| Métrica | Valor |
| :--- | :--- |
| **Sprints completados** | 7 Sprints (`01/10` al `30/11`) |
| **Historias cerradas en Sprints** | 29 Historias de Usuario (`100%`) |
| **Tareas cerradas en Sprints** | 66 Tareas (`100%`) |
| **Total ítems cerrados (MVP)** | **95 / 95 ítems** (🟢 `100%`) |
| **Backlog Futuro (Post-MVP / Fase-F)** | 10 Historias · 12 Tareas · 50 SP · 60 h (🔵 `New`) |

> **Nota:** En `HU-32` a `HU-36` reemplaza el texto por `#ID` en cuanto las importes en Azure DevOps para que se desplieguen como tarjetas interactivas con título y estado en vivo.

---

## 📊 Resumen del Sprint 1

- **Fechas:** `01/10` al `11/10`
- **Objetivo del Sprint:** Construir la base operativa del módulo de Inventario (Productos e Insumos), el motor transaccional de historial de movimientos (Kardex) y el flujo de reposición y ajuste manual de bodega.
- **Avance:** 4 Historias de Usuario · 9 Tareas · **13/13 cerrados (🟢 100%)**

### 🔗 Accesos directos a Boards — Sprint 1

- **Sprint Backlog y Scrumboard:** [Boards > Sprints > Sprint 1 > Taskboard](Pegar_URL_Taskboard_Sprint_1)
- **Burndown Chart:** [Boards > Sprints > Sprint 1 > Analytics](Pegar_URL_Analytics_Sprint_1)

### 📋 Historias comprometidas — Sprint 1

_(Opcional: inserta aquí la consulta dinámica con el botón **"Insert Azure Boards query"** filtrando por `Iteration Path = lum_natural_care\Sprint 1`)_

- #156
  - #157
  - #158
  - #159
- #160
  - #161
  - #162
- #166
  - #167
  - #168
- #172
  - #173
  - #174

---

## 📊 Resumen del Sprint 2

- **Fechas:** `12/10` al `20/10`
- **Objetivo del Sprint:** Implementar los modelos de datos transversales (Clientas, Ventas y Activity Log) junto con la vinculación Producto–Insumo, trazabilidad de lotes FEFO, bandeja de ajustes pendientes de insumos y registro de producción y mermas.
- **Avance:** 5 Historias de Usuario · 10 Tareas · **15/15 cerrados (🟢 100%)**

### 🔗 Accesos directos a Boards — Sprint 2

- **Sprint Backlog y Scrumboard:** [Boards > Sprints > Sprint 2 > Taskboard](Pegar_URL_Taskboard_Sprint_2)
- **Burndown Chart:** [Boards > Sprints > Sprint 2 > Analytics](Pegar_URL_Analytics_Sprint_2)

### 📋 Historias comprometidas — Sprint 2

_(Consulta opcional: `Iteration Path = lum_natural_care\Sprint 2`)_

- #145
  - #147
  - #148
- #163
  - #164
  - #165
- #169
  - #170
  - #171
- **HU-32** — Gestión de Lotes FEFO en Productos e Insumos · 🟢 Closed _(reemplazar por `#ID`)_
  - `T-32.1` — Tablas, Repositorio y API Lotes FEFO
  - `T-32.2` — UI Gestión de Lotes y Alertas de Vencimiento
- **HU-36** — Bandeja de Ajustes Pendientes de Insumos al Reponer Stock · 🟢 Closed _(reemplazar por `#ID`)_
  - `T-36.1` — Tabla y API de Ajustes Pendientes de Insumos
  - `T-36.2` — UI Pestaña de Ajustes Pendientes y Descuento de Insumos

---

## 📊 Resumen del Sprint 3

- **Fechas:** `21/10` al `30/10`
- **Objetivo del Sprint:** Habilitar el motor de trabajos asíncronos en segundo plano y poner en marcha el flujo completo de Ventas (vista general con reversiones, venta manual asistida por WhatsApp/Instagram y recepción automática vía Webhooks de Shopify).
- **Avance:** 4 Historias de Usuario · 10 Tareas · **14/14 cerrados (🟢 100%)**

### 🔗 Accesos directos a Boards — Sprint 3

- **Sprint Backlog y Scrumboard:** [Boards > Sprints > Sprint 3 > Taskboard](Pegar_URL_Taskboard_Sprint_3)
- **Burndown Chart:** [Boards > Sprints > Sprint 3 > Analytics](Pegar_URL_Analytics_Sprint_3)

### 📋 Historias comprometidas — Sprint 3

_(Consulta opcional: `Iteration Path = lum_natural_care\Sprint 3`)_

- #143
  - #144
- #175
  - #176
  - #177
  - #178
- #179
  - #180
  - #181
  - #182
- #183
  - #184
  - #185
  - #186

---

## 📊 Resumen del Sprint 4

- **Fechas:** `31/10` al `08/11`
- **Objetivo del Sprint:** Asegurar el acceso con Supabase Auth + MFA TOTP obligatorio (`aal2`) y bloqueo tras 5 intentos fallidos, desplegar Configuración Global, Directorio CRM y Creador de Cotizaciones con cálculo reactivo y PDF institucional.
- **Avance:** 4 Historias de Usuario · 10 Tareas · **14/14 cerrados (🟢 100%)**

### 🔗 Accesos directos a Boards — Sprint 4

- **Sprint Backlog y Scrumboard:** [Boards > Sprints > Sprint 4 > Taskboard](Pegar_URL_Taskboard_Sprint_4)
- **Burndown Chart:** [Boards > Sprints > Sprint 4 > Analytics](Pegar_URL_Analytics_Sprint_4)

### 📋 Historias comprometidas — Sprint 4

_(Consulta opcional: `Iteration Path = lum_natural_care\Sprint 4`)_

- #149
  - #150
  - #151
  - #152
- #153
  - #154
  - #155
- #197
  - #198
  - #200
- #218
  - #219
  - #220
  - #221

---

## 📊 Resumen del Sprint 5

- **Fechas:** `09/11` al `16/11`
- **Objetivo del Sprint:** Completar la sincronización push hacia Shopify e implementar la Ficha detallada de Clienta con historial de compras multicanal y anonimización conforme a la Ley N° 21.719.
- **Avance:** 2 Historias de Usuario · 5 Tareas · **7/7 cerrados (🟢 100%)**

### 🔗 Accesos directos a Boards — Sprint 5

- **Sprint Backlog y Scrumboard:** [Boards > Sprints > Sprint 5 > Taskboard](Pegar_URL_Taskboard_Sprint_5)
- **Burndown Chart:** [Boards > Sprints > Sprint 5 > Analytics](Pegar_URL_Analytics_Sprint_5)

### 📋 Historias comprometidas — Sprint 5

_(Consulta opcional: `Iteration Path = lum_natural_care\Sprint 5`)_

- #193
  - #194
  - #195
  - #196
- #201
  - #202
  - #203

---

## 📊 Resumen del Sprint 6

- **Fechas:** `17/11` al `23/11`
- **Objetivo del Sprint:** Implementar de extremo a extremo el módulo de Post-Venta: generación automática tras despacho, envío programado vía Resend, campañas con editor visual modular de plantillas y panel de gestión y resolución de casos.
- **Avance:** 4 Historias de Usuario · 9 Tareas · **13/13 cerrados (🟢 100%)**

### 🔗 Accesos directos a Boards — Sprint 6

- **Sprint Backlog y Scrumboard:** [Boards > Sprints > Sprint 6 > Taskboard](Pegar_URL_Taskboard_Sprint_6)
- **Burndown Chart:** [Boards > Sprints > Sprint 6 > Analytics](Pegar_URL_Analytics_Sprint_6)

### 📋 Historias comprometidas — Sprint 6

_(Consulta opcional: `Iteration Path = lum_natural_care\Sprint 6`)_

- #204
  - #205
  - #206
- #207
  - #208
- #210
  - #211
  - #212
  - #213
  - #214
- **HU-34** — Campañas y Editor Visual de Plantillas Resend en Postventa · 🟢 Closed _(reemplazar por `#ID`)_
  - `T-34.1` — API Campañas, Builder HTML Resend y Envíos Programados
  - `T-34.2` — UI Submenú Campañas y Editor Visual de Plantillas

---

## 📊 Resumen del Sprint 7

- **Fechas:** `24/11` al `30/11`
- **Objetivo del Sprint:** Consolidar Cotizaciones (esquema JSONB, estados con validación de stock, descuentos mayoristas por SKU, importación/exportación PDF/Excel con `exceljs` y Sets/Kits armados a pedido), entregar el Dashboard de Resumen General, aplicar hardening OWASP Top 10:2025 + Sentry y cerrar QA automatizado.
- **Avance:** 6 Historias de Usuario · 13 Tareas · **19/19 cerrados (🟢 100%)**

### 🔗 Accesos directos a Boards — Sprint 7

- **Sprint Backlog y Scrumboard:** [Boards > Sprints > Sprint 7 > Taskboard](Pegar_URL_Taskboard_Sprint_7)
- **Burndown Chart:** [Boards > Sprints > Sprint 7 > Analytics](Pegar_URL_Analytics_Sprint_7)

### 📋 Historias comprometidas — Sprint 7

_(Consulta opcional: `Iteration Path = lum_natural_care\Sprint 7`)_

- #215
  - #216
  - #217
- #222
  - #223
  - #224
  - #225
  - #226
- #227
  - #228
- #233
  - #234
  - #235
- **HU-33** — Sets y Kits de Productos (Armado a Pedido) · 🟢 Closed _(reemplazar por `#ID`)_
  - `T-33.1` — Tabla `product_kit_items` y Descuento en Cascada
  - `T-33.2` — UI Selector de Componentes y Vista de Kits
- **HU-35** — Descuentos Mayoristas por SKU e Importador Universal PDF/Excel de Cotizaciones · 🟢 Closed _(reemplazar por `#ID`)_
  - `T-35.1` — API Reglas Mayoristas por SKU y Modo Histórico en Cotizaciones
  - `T-35.2` — UI Modal Mayoristas e Importador/Exportador PDF y Excel

---

## 🗺️ Product Backlog Priorizado (Post-MVP / Mejoras Futuras — Fase-F)

- **Resumen:** 10 Historias de Usuario · 12 Tareas · **50 Story Points** · **60 h estimadas** · Estado: 🔵 `New` · Etiqueta: `Fase-F`

### 🔗 Acceso directo al Backlog Futuro

- **Backlog Priorizado:** [Boards > Backlogs > Backlog (Fase-F)](Pegar_URL_Backlog_Fase_F)

### 📋 Listado priorizado (Fase-F)

_(Consulta opcional: `Tags Contains Fase-F`)_

- #187 (`8 SP` · `10 h`)
  - #188
  - #189
- #190 (`5 SP` · `7 h`)
  - #191
  - #192
- #251 (`5 SP` · `6 h`)
  - #252
- #229 (`3 SP` · `4 h`)
  - #230
- #231 (`3 SP` · `5 h`)
  - #232
- #236 (`3 SP` · `4 h`)
  - #237
- #146 (`5 SP` · `4 h`)
  - #253
- #199 (`5 SP` · `6 h`)
  - #254
- #209 (`8 SP` · `8 h`)
  - #255
- #256 (`5 SP` · `6 h`)
  - #250
