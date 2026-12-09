# PROYECTO CAPSTONE - LUM NATURAL CARE | ASEGURAMIENTO DE CALIDAD Y SEGURIDAD

## Informe de Auditoría Técnica, Calidad de Software y Gestión de Defectos

**Versión 1.1 (Cierre de Remediaciones y Re-verificación en `develop`)** — Basado en ISO/IEC/IEEE 29119-3, ISO/IEC 25010 y OWASP Top 10

---

## 1. Control Documental y Ficha Técnica de la Auditoría

### 1.1 Identificación general de la auditoría

| Campo | Detalle registrado |
| --- | --- |
| Proyecto / Sistema auditado | Plataforma Web Integrada CRM + ERP - LUM Natural Care |
| Código y versión del documento | LUM-QA-AUD-001 \| Versión 1.1 - Cierre de Remediaciones y Pruebas (Rama `develop`) |
| Repositorios y rama evaluada | `lum-management-system/api` (NestJS 11 / Fastify 5) y `lum-management-system/web` (React 19 / Vite 8) — Corte inicial en `main`; remediaciones y pruebas verificadas en `develop` (últimos commits: `4367d01` en `api` y `8b1ce60` en `web`) \| Últimos releases Sentry (`production`): `6b25fb9e3e1d` (`lum-api`) / `d8d9c84e982a` (`lum-web`) |
| Período de ejecución | Corte inicial: 01/12/2026 \| Remediación, pruebas y re-verificación: 02/12/2026 |
| Responsable de auditoría (QA / Seguridad) | Benjamín Emiliano González Araya |
| Responsables de corrección técnica | Benjamín Emiliano González Araya y equipo de desarrollo LUM Natural Care |
| Marco de trabajo ágil | Scrum - Compuerta de validación previa a despliegue productivo (Definition of Done) |
| Estándares y guías de referencia | ISO/IEC/IEEE 29119-3:2021, ISO/IEC 25010:2023, OWASP Top 10:2021 y OWASP ASVS |

### 1.2 Control de versiones del informe

| Versión | Fecha | Autor | Resumen de modificaciones | Estado |
| --- | --- | --- | --- | --- |
| 0.1 | 30/11/2026 | Benjamín González | Estructura base del informe según ISO/IEC/IEEE 29119-3, ISO 25010 y OWASP Top 10. | Completada |
| 1.0 | 01/12/2026 | Benjamín González | Registro inicial de hallazgos de Dependabot, Snyk, SonarCloud y estado de Sentry (k6 y Prometheus/Grafana pendientes). | Completada |
| 1.1 | 02/12/2026 | Benjamín González | Registro de todas las correcciones aplicadas en `api` y `web` sobre `develop`, resultados reales de k6, Prometheus, Grafana y Playwright, incidentes encontrados durante las correcciones y dictamen de cierre previo a merge a `main`. | Completada |

---

## 2. Marco Normativo y Justificación Metodológica

Scrum ordena el trabajo por iteraciones y define criterios de terminado (Definition of Done), pero no trae una plantilla formal para registrar auditorías técnicas ni el ciclo completo de un defecto. Por eso este informe combina partes puntuales de normas conocidas para dejar constancia de qué se encontró, por qué pasó, cómo se corrigió en Git y cómo se volvió a probar antes de pasar los cambios a producción en Render.

### 2.1 Correspondencia entre estándares y secciones del informe

| Estándar / Marco | Aporte específico a la auditoría | Aplicación directa en este documento |
| --- | --- | --- |
| ISO/IEC/IEEE 29119-3:2021 | Define cómo documentar resúmenes de pruebas y reportes de incidentes o defectos. | Secciones 1, 3, 4 y 5 (alcance, entorno, registro de hallazgos, causa raíz, corrección y re-verificación). |
| ISO/IEC 25010:2023 | Agrupa la calidad del software en atributos medibles: Seguridad, Eficiencia de Desempeño, Fiabilidad, Mantenibilidad y Adecuación Funcional. | Secciones 4.2 y 6 (clasificación de hallazgos y lectura de métricas de carga). |
| OWASP Top 10:2021 / ASVS | Lista los riesgos de seguridad más frecuentes en aplicaciones web y APIs REST. | Secciones 5 y 7 (revisión A01–A10, vulnerabilidades en librerías y controles de acceso). |
| Scrum (Guía 2020) | Define la Definition of Done y el manejo de pendientes no bloqueantes en el Product Backlog. | Sección 8 (checklist previo al paso a producción y traspaso de ítems menores a Fase-F). |

---

## 3. Alcance, Entorno de Pruebas y Herramientas de Auditoría

### 3.1 Alcance evaluado y exclusiones declaradas

| Componente / Capa | Elementos incluidos en el alcance | Exclusiones (Backlog Fase-F) |
| --- | --- | --- |
| Backend (`api`) | Tier 2 — Monolito Modular en NestJS 11.2.12 + Fastify 5.12.8 organizado por Screaming Architecture y N-Capas (4 capas por módulo + infraestructura transversal `src/core/`, aplicando SOLID con énfasis en S y D para el MVP): autenticación JWT/MFA AAL2, inventario (productos, insumos, lotes FEFO, kits), ventas, cotizaciones, CRM, post-venta, Drizzle ORM, webhooks Shopify/Resend y `/api/v1/metrics`. | Adaptadores productivos de Mercado Libre (HU-12, HU-23 ML, HU-31), WhatsApp Cloud API Meta (HU-30) y cifrado PII `blind_index` (HU-28). |
| Frontend (`web`) | SPA React 19 + Vite 8, cliente HTTP con renovación de sesión, formularios, tablas, importación/exportación con ExcelJS y PDF.js, y pruebas E2E Playwright. | Vista Tablero Kanban CRM (HU-29), alertas automáticas VIP (HU-24), escáner QR (HU-27) y exportación CSV streaming (HU-25). |
| Infraestructura y Datos | PostgreSQL y Storage en Supabase, políticas RLS, despliegue nativo en Render, workflows de GitHub Actions y stack local de observabilidad (Prometheus + Grafana + k6 en Docker). | Entornos de alta disponibilidad multi-región fuera del plan productivo definido para LUM Natural Care. |

### 3.2 Entorno técnico de ejecución

| Parámetro del entorno | Especificación registrada |
| --- | --- |
| Entorno de pruebas | CI/CD en GitHub Actions (rama `develop`), entorno local Windows + Docker Desktop (Supabase local, Prometheus, Grafana y k6) y despliegue productivo en Render |
| Runtime y gestor de paquetes | Actualizado de Node.js 20 a Node.js 22 LTS en CI (por compatibilidad con `argon2@0.45.1` y `file-type@22.3.0`) y `pnpm` v12 (`pnpm-lock.yaml`, `pnpm-workspace.yaml`) |
| Sistema operativo / Runner CI | Runners `ubuntu-latest` en GitHub Actions (con Actions actualizadas a Node 24) y estación local Windows |
| Conjunto de datos de prueba | Repositorios `lum-management-system/api` (41k LOC) y `lum-management-system/web` (67k LOC); prueba de carga k6 con 4.724 solicitudes en 30,1 s |

### 3.3 Inventario de herramientas y tipos de auditoría ejecutados

| Dimensión evaluada | Herramienta / Suite | Propósito y alcance de la validación | Estado al cierre v1.1 |
| --- | --- | --- | --- |
| Seguridad estática (SAST) y OWASP | SonarCloud + Gitleaks + OWASP ZAP | Revisión de vulnerabilidades de código, Security Hotspots (100% revisados), secretos en historial y escaneo dinámico básico. | Activo en GitHub Actions y verificado en `develop` |
| Vulnerabilidades en dependencias (SCA) | Snyk + `pnpm audit` + SonarCloud SCA (Dependabot retirado tras limpieza) | Revisión de CVEs en dependencias directas y transitivas (`package.json`, `pnpm-lock.yaml`) y en GitHub Actions. | Activo — `0` vulnerabilidades en `pnpm audit` y Snyk (`api` y `web`) |
| Rendimiento, carga y estrés | k6 (Docker `grafana/k6:0.57.0`) | Simulación de concurrencia, medición de latencia p95 y verificación de bloqueos de seguridad (`401` y `429`) bajo carga. | Ejecutado en vivo — 4.724 reqs, p95 11,63 ms, 0% errores inesperados |
| Calidad estática y Arquitectura | SonarCloud + ESLint + TypeScript (`tsc`) + Jest | Revisión de bugs de fiabilidad, mantenibilidad (Rating A), duplicación, tipado, 91 pruebas unitarias y reglas de arquitectura SOLID. | Activo — Lint 0 errores, Build OK, 14/14 suites Jest (91/91 tests) |
| Pruebas funcionales E2E | Playwright | Validación automatizada de pantallas, login/2FA, protección de rutas y vista móvil en navegador real. | Activo — Suite smoke CI en 27,2 s (4/4 OK en Chromium) |
| Observabilidad y Monitoreo | Sentry + Prometheus + Grafana | Sentry captura excepciones y releases por commit en producción; Prometheus recolecta `/api/v1/metrics` y Grafana muestra el dashboard del servicio. | Operativos los tres — Sentry (0 issues) + Prometheus (`UP`) + Grafana con datos en vivo |

---

## 4. Resumen Ejecutivo de Hallazgos y Métricas de Calidad

En el primer corte del 01/12/2026 la foto era mala en dependencias y calidad estática: Dependabot tenía 48 alertas en `api` y 2 en `web`, Snyk marcaba 42 vulnerabilidades en `api` (9 críticas y 17 altas) y 2 medias en `web`, y SonarCloud tenía el Quality Gate en rojo en ambos repositorios por temas de seguridad (Rating C) y fiabilidad (31 issues en `api` y 180 en `web`). Además faltaba levantar Prometheus con Grafana y correr las pruebas de carga con k6.

Entre el 01 y el 02/12/2026 se trabajó sobre la rama `develop` de ambos repositorios para corregir los 12 hallazgos registrados (AUD-01 a AUD-12). Lo más pesado fue actualizar el backend a NestJS 11 + Fastify 5, fijar overrides precisos en `pnpm-workspace.yaml` para limpiar dependencias transitivas sin romper herramientas como ESLint 8, endurecer los workflows de GitHub Actions y corregir todas las alertas de fiabilidad en `api` y `web` (accesibilidad, parsers con expresiones regulares lentas y funciones numéricas globales).

También aparecieron problemas reales durante la corrección que se documentan aquí: `argon2` y `file-type` dejaron de compilar en Node 20 (hubo que subir CI a Node 22), un override global de `minimatch` rompió ESLint 8 hasta que se acotó por rango de versión, el workflow de evidencias fallaba en silencio porque GitHub Actions no permite usar `secrets.*` dentro de un `if:`, la suite de Playwright demoraba más de 14 minutos en Actions porque ejecutaba 5 navegadores contra pruebas que esperaban una API local, y durante la primera corrida de k6 el limitador global de peticiones bloqueó también a Prometheus al consultar `/api/v1/metrics`.

Con todo eso corregido en `develop`, hoy ambos repositorios compilan limpio, pasan ESLint sin errores, tienen 0 vulnerabilidades en `pnpm audit` y Snyk, las 91 pruebas unitarias de `api` pasan completas, Playwright corre su suite smoke en menos de medio minuto, k6 completó 4.724 peticiones con p95 de 11,63 ms y 0 errores `5xx`, y Grafana graficó en tiempo real tanto el tráfico normal como los 2.392 rechazos de seguridad (`401`/`429`). Solo queda pendiente hacer el merge de `develop` a `main` y decidir si se agrega el reporte `lcov` de cobertura a SonarCloud.

### 4.1 Consolidado de hallazgos por nivel de severidad

| Severidad | Criterio de clasificación y bloqueo | Detectados | Resueltos | Mitigados | Diferidos (Fase-F) | Abiertos |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Crítica | Compromete seguridad, integridad de datos o disponibilidad total. Bloquea despliegue. | 2 | 2 | 0 | 0 | 0 |
| Alta | Fallo funcional relevante, vulnerabilidad explotable o degradación severa. Bloquea despliegue. | 5 | 5 | 0 | 0 | 0 |
| Media | Error parcial con alternativa, advertencia de seguridad moderada o deuda controlada. | 3 | 3 | 0 | 0 | 0 |
| Baja | Mejora menor, advertencia estética o dependencia sin exposición directa en runtime. | 1 | 1 | 0 | 0 | 0 |
| Informativa | Observación preventiva, cobertura de tests u observabilidad en curso. | 1 | 0 | 1 | 0 | 0 |
| **TOTAL** | **Consolidado al cierre de remediaciones en `develop` (v1.1)** | **12** | **11** | **1** | **0** | **0** |

*Nota sobre AUD-12 (Mitigado): k6, Prometheus, Grafana y Sentry quedaron implementados y probados en vivo; únicamente el envío del archivo `lcov` de cobertura a SonarCloud quedó como mejora menor opcional.*

### 4.2 Distribución de hallazgos por atributo de calidad (ISO/IEC 25010)

| Atributo ISO/IEC 25010 | Enfoque evaluado en LUM Natural Care | Hallazgos | Cerrados / Mitigados | Cumplimiento actual (`develop`) |
| --- | --- | ---: | ---: | --- |
| Seguridad | Dependencias (Snyk/`pnpm audit`/Sonar SCA), SAST SonarCloud, GitHub Actions, OWASP y Hotspots (100%). | 9 | 9 | Cumplido (0 CVEs, Quality Gate Passed) |
| Eficiencia de Desempeño | Pruebas de carga/estrés k6 y telemetría de latencia/CPU/memoria con Prometheus + Grafana. | 0 | 0 | Validado en vivo (p95 11,63 ms, 0 errores 5xx) |
| Adecuación Funcional | Reglas de negocio, pruebas unitarias Jest (91/91) y pruebas E2E Playwright. | 0 | 0 | Validado (91/91 Jest, 4/4 Playwright smoke) |
| Fiabilidad | Bugs de análisis estático en SonarCloud (31 `api` / 180 `web`) y monitoreo de errores en Sentry. | 2 | 2 | Cumplido (todos corregidos en `develop`, Sentry 0 issues) |
| Mantenibilidad | Rating A en SonarCloud, duplicación controlada y reporte de cobertura pendiente. | 1 | 1 (mitigado) | Rating A (falta solo subir `lcov` a SonarCloud) |
| Usabilidad / Interfaz | Accesibilidad de formularios, controles nativos de botón, `tabIndex` y vista móvil sin desbordamiento. | 0 | 0 | Mejorado durante cierre de AUD-09 |

---

## 5. Matriz Maestra de Hallazgos, Correcciones y Re-verificación (ISO/IEC/IEEE 29119-3)

### 5.1 Registro consolidado de defectos y trazabilidad de correcciones

| ID | Categoría / Estándar | Severidad | Componente afectado | Descripción del hallazgo (corte 01/12/2026) | Causa raíz técnica | Acción correctiva y commits en `develop` | Estado y re-verificación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AUD-01 | Seguridad - OWASP A06 / A01 | Crítica | `api` / `@fastify/middie` (`pnpm-lock.yaml`) | Dependabot alerta Crítica #44 (bypass de autenticación en middlewares dentro de scopes hijos) y 3 Altas (#33, #38, #43). Snyk reportaba 9 Críticas y 17 Altas en `api`. | Versión transitiva vieja de `@fastify/middie` amarrada a Fastify 4 y NestJS 10. | Actualización a NestJS 11 + Fastify 5 y `@fastify/middie >=9.3.10` (`api` commit `e1de2d2`). Se subió Node a v22 (`a1b4060`) y `pnpm` a v12 (`a52d6e8`) para compilar `argon2` y `file-type`. | Resuelto — `pnpm audit` y Snyk en 0; 91/91 tests Jest OK |
| AUD-02 | Seguridad - OWASP A06 / A03 | Crítica | `api` y `web` / `cross-spawn` (`pnpm-lock.yaml`) | Dependabot alertas Críticas #58 (`api`) y #13 (`web`): inyección de comandos en Windows al invocar archivos `.bat`/`.cmd`. | Dependencia transitiva `cross-spawn` en versión vulnerable en ambos lockfiles. | Override `cross-spawn: '>=7.1.2'` en `pnpm-workspace.yaml` y regeneración de lockfiles (`api` `e1de2d2`; `web` `b5a6544`). | Resuelto — 0 vulnerabilidades en `pnpm audit` y Snyk |
| AUD-03 | Seguridad - OWASP A06 / A01 / A05 | Alta | `api` / `fastify`, `@nestjs/platform-fastify`, `@fastify/static`, `find-my-way` | Dependabot: 22 alertas Altas, 10 Medias y 2 Bajas por bypass de middleware/validación, path traversal en `@fastify/static` y DoS HTTP/2 en `find-my-way`. | Stack HTTP base desactualizado (Fastify 4 y adaptadores NestJS 10). | Migración completa a `fastify@5.12.8`, `@nestjs/platform-fastify@11`, `@fastify/static` actualizado y limpieza del árbol en `pnpm-lock.yaml` (`api` `e1de2d2`). | Resuelto — `nest build` y 14/14 suites Jest en verde; 0 alertas |
| AUD-04 | Seguridad - OWASP A08 / CI-CD | Alta | `api` y `web` / `.github/workflows/*.yml` | Dependabot alerta Alta #12 en ambos repos por inyección de argumentos en `SonarSource/sonarqube-scan-action`; además tags mutables en Actions, warnings de Node 20 y error silencioso al usar `secrets.*` en `if:`. | Workflows con referencias por tag, descargas al vuelo con `npx --yes` y sintaxis inválida de secretos en expresiones `if:`. | Fijado de todas las GitHub Actions por SHA completo compatibles con Node 24 (`checkout@v6`, `setup-node@v6`, `upload/download-artifact@v6`, `pnpm/action-setup@v5`), secretos pasados por `env:`, descarga segura del binario Snyk con `curl --proto '=https' --tlsv1.2` y permisos acotados por job (`api` `8e8a3e7`, `d3f7999`, `df5bcdf`, `efaab39`; `web` `2e557dc`, `b8a4b2c`, `3753e5c`, `ff39b86`). Se retiró `dependabot.yml` y ramas obsoletas. | Resuelto — Workflows ejecutados sin warnings ni alertas SAST |
| AUD-05 | Seguridad - OWASP A06 / A03 | Alta | `api` y `web` / `glob`, `unzipper`, `inflight` | Dependabot alerta Alta #31 y 2 Medias (#56, #57) en `glob` (`api`). En `web`, Snyk reportó `unzipper` y `SNYK-JS-INFLIGHT-6095116` (`inflight@1.0.6` vía `exceljs@4.4.0 → archiver@5.3.2 → glob@7.2.3`). | Paquetes transitivos antiguos en dependencias de herramientas y en la rama Node de `exceljs` (no usada en el navegador). | Overrides en `pnpm-workspace.yaml`: `glob >=14.0.6` y `minimatch` acotado por rango en `api` (`6b25fb9`, cuidando no romper ESLint 8); `unzipper >=0.12.5` (`ff39b86`) y `archiver >=7.0.1` (`2c020c3`) en `web`. | Resuelto — `pnpm why inflight` vacío; `pnpm audit` y Snyk en 0; `vite build` OK |
| AUD-06 | Seguridad - SAST / SCA (SonarCloud) | Alta | `api` / Código fuente TypeScript y workflows (41k LOC) | Quality Gate Failed: 14 issues de Seguridad (Rating C) y 12 Dependency Risks (C). Hotspots en 100% (A). | Patrones inseguros en workflows CI, `Math.random()` en `test/e2e/shopify-bidirectional.e2e-spec.ts` (L40) y dependencias vulnerables. | Endurecimiento de workflows (`d3f7999`), actualización de dependencias (`e1de2d2`, `6b25fb9`), reemplazo de `Math.random()` por `crypto.randomUUID()` y configuración de `.sonarcloud.properties` (`efaab39`). | Resuelto en `develop` — Quality Gate Passed y Security Rating A |
| AUD-07 | Seguridad - SAST / SCA (SonarCloud y Snyk) | Alta | `web` / Código fuente TypeScript/CSS y workflows (67k LOC) | Quality Gate Failed: 18 issues de Seguridad (Rating C), 6 Dependency Risks (B) y 2 issues Medios en Snyk. | Patrones de workflows, duplicación inflada por `tests/**` y dependencias `cross-spawn`, `unzipper`, `inflight`. | Endurecimiento de workflows (`b8a4b2c`), overrides de dependencias (`b5a6544`, `ff39b86`, `2c020c3`) y exclusión de `tests/**` en duplicación mediante `.sonarcloud.properties` (`d8d9c84`). | Resuelto en `develop` — Quality Gate Passed, Snyk 0 issues |
| AUD-08 | Fiabilidad - ISO 25010 (SonarCloud) | Media | `api` / Código fuente TypeScript (16 archivos) | 31 issues de Fiabilidad (Rating C): 10 usos de `parseInt` global, 1 promesa sin manejar en `src/main.ts` y 20 expresiones regulares con backtracking superlineal. | Uso de regex con cuantificadores solapados (RUT, correos, HTML de Shopify/Resend, cabeceras Link, slashes finales) y llamada directa `bootstrap()`. | Corrección de los 31 puntos en 16 archivos: `void bootstrap()`, cambio a `Number.parseInt` y reescritura de los 20 regex a helpers lineales con `indexOf`/bucles (`api` `31afcc7`). | Resuelto — Lint 0 errores, `nest build` OK, 14/14 suites Jest (91/91 tests) |
| AUD-09 | Fiabilidad - ISO 25010 (SonarCloud) | Media | `web` / Código fuente React/TypeScript (39+ archivos) | 180 issues de Fiabilidad (Rating C): `isNaN`/`parseInt`/`parseFloat` globales, accesibilidad en formularios/botones/ARIA, `Date.now()` impuro en render y ~31 regex con backtracking en parsers de cotizaciones, PDF, Excel y moneda. | Mezcla de funciones globales heredadas, `div` clickeables sin semántica de botón, `<label>` sin `htmlFor` y regex complejos en `quote-pdf-import-parser.ts` y utilitarios. | Limpieza progresiva en `web`: 30 fixes iniciales (`d8d9c84`), 2 `Date.now()` con `useState` perezoso (`9aaa58c`), 4 fixes de modales/tablas (`9a3e2d0`) y barrido final en 39 archivos (`e83dd25`): 70 reemplazos `Number.*`, 15 archivos de accesibilidad y tokenizador lineal O(n) para PDF/Excel/correos/moneda. | Resuelto — `pnpm run lint` 0 errores y `tsc -b && vite build` OK |
| AUD-10 | Seguridad - OWASP A06 | Media | `api` / `@nestjs/core`, `terser`, `esbuild` | 4 alertas Moderadas en Dependabot (#19, #42 en `@nestjs/core`; #59 en `terser`; #30 en `esbuild`). | Versiones anteriores de `@nestjs/core` y herramientas de compilación. | Actualización a NestJS 11 (`e1de2d2`) y override `esbuild: '>=0.25.0'` (`6b25fb9`). | Resuelto — `pnpm audit` 0 vulnerabilidades |
| AUD-11 | Seguridad - OWASP A06 / A10 | Baja | `api` / `webpack` (`pnpm-lock.yaml`) | 2 alertas Bajas (#36, #37) por bypass de `allowedUris` en `webpack` `buildHttp` (solo tiempo de compilación). | Dependencia transitiva `webpack` desactualizada en el árbol de `@nestjs/cli`. | Actualización de toolchain de NestJS 11 y saneamiento del lockfile (`e1de2d2`, `6b25fb9`). Sin alertas abiertas. | Resuelto — 0 alertas en `pnpm audit` y Snyk |
| AUD-12 | Mantenibilidad / Observabilidad - ISO 25010 | Informativa | `api` y `web` / k6, Prometheus, Grafana, Playwright y SonarCloud | Sin pruebas de carga k6, sin Prometheus/Grafana conectados, Playwright lento (14+ min en CI) y cobertura no reportada en SonarCloud. | Faltaba instrumentar `/api/v1/metrics`, armar el stack Docker de monitoreo, escribir scripts k6 y aislar una suite smoke rápida para CI. | Implementación de `MetricsModule` (`prom-client`), `docker-compose.monitoring.yml` con Prometheus + Grafana + dashboard pre-cargado, suite `test/k6/load-test.js` (`api` `efaab39`, `4bd903c`, `4367d01`) y suite Playwright `tests/smoke/ci-smoke.spec.ts` + workflow optimizado (`web` `9a3e2d0`, `8b1ce60`). | Mitigado — Sentry, Prometheus, Grafana, k6 y Playwright verificados en vivo; falta solo publicar `lcov` en SonarCloud |

### 5.2 Fichas detalladas de defectos críticos/altos resueltos

#### Ficha 1 — AUD-01 / AUD-03: Stack HTTP Fastify y middlewares en `api`

| Campo de incidencia (ISO/IEC/IEEE 29119-3) | Registro técnico |
| --- | --- |
| ID / Título | AUD-01 / AUD-03 — Bypass de autenticación en `@fastify/middie` y bloque de vulnerabilidades en Fastify 4 (`api`) |
| Severidad / Categoría | Crítica y Alta \| Seguridad — OWASP A06 / A01 \| Módulo: `api` |
| Evidencia inicial (01/12/2026) | Dependabot reportó 48 alertas en `api` (incluyendo #44 crítica en `@fastify/middie`, #58 crítica en `cross-spawn` y 26 altas); Snyk marcó 42 issues (9 Críticos, 17 Altos, 14 Medios, 2 Bajos). |
| Problemas encontrados al remediar | 1) Subir a NestJS 11 y Fastify 5 trajo `argon2@0.45.1` y `file-type@22.3.0`, que fallaron en Node 20 en CI (corregido subiendo CI a Node 22). 2) Un override global de `minimatch >=11.0.1` rompió ESLint 8 (`No files matching pattern`), por lo que se acotó en `pnpm-workspace.yaml` para dejar a ESLint en `minimatch@3.1.5` sin vulnerabilidades. 3) `@nestjs/swagger@12` pasó a ESM puro, por lo que los tests unitarios de controladores que importan decoradores Swagger se adaptaron con mock de `@nestjs/swagger`. |
| Corrección aplicada y verificación | Commits `e1de2d2`, `a1b4060`, `a52d6e8` y `6b25fb9` en `api/develop`. Re-verificación: `pnpm audit` arrojó `No known vulnerabilities found`, `pnpm run lint` 0 errores, `nest build` OK y `jest` 14/14 suites (91/91 tests). |

#### Ficha 2 — AUD-06 / AUD-07 / AUD-08 / AUD-09: Quality Gate y Fiabilidad en SonarCloud (`api` y `web`)

| Campo de incidencia (ISO/IEC/IEEE 29119-3) | Registro técnico |
| --- | --- |
| ID / Título | AUD-06 a AUD-09 — Quality Gate fallido y 211 issues de Fiabilidad acumulados entre `api` y `web` |
| Severidad / Categoría | Alta (Seguridad) y Media (Fiabilidad) \| SAST / ISO 25010 \| Módulos: `api` (41k LOC) y `web` (67k LOC) |
| Evidencia inicial (01/12/2026) | Ambos proyectos en estado `Failed` en SonarCloud: `api` con Security C (14), Reliability C (31), Dependency Risks C (12); `web` con Security C (18), Reliability C (180), Dependency Risks B (6). |
| Corrección aplicada | Se corrigieron las reglas de workflows CI (SHA pinning, HTTPS, permisos), `Math.random()` → `crypto.randomUUID()`, `.sonarcloud.properties`, 100% de las 31 issues de Fiabilidad en `api` (`31afcc7`) y las 180 de `web` (`d8d9c84`, `9a3e2d0`, `e83dd25`) sin alterar el comportamiento de parsers de cotizaciones, formularios ni vista visual. |
| Verificación de cierre | `api`: lint 0 errores, build OK, 91/91 tests OK. `web`: lint 0 errores, `tsc -b && vite build` OK (5,1 s). Quality Gate en estado `Passed` en `develop` (los datos de `main` en SonarCloud se actualizarán al hacer el merge final). |

#### Ficha 3 — Incidente operativo en CI y observabilidad: Playwright (14+ min) y Rate Limit sobre `/api/v1/metrics`

| Campo de incidencia (ISO/IEC/IEEE 29119-3) | Registro técnico |
| --- | --- |
| ID / Título | AUD-12 — Ejecución excesiva de Playwright en Actions y bloqueo HTTP `429` a Prometheus bajo estrés |
| Severidad / Categoría | Informativa / Operativa \| Eficiencia y Observabilidad (ISO 25010) |
| Qué se observó en vivo | 1) En `web`, 3 archivos de `tests/responsive/sales/*` tenían rutas rotas a `e2e-helpers` y el workflow `playwright.yml` llevaba más de 14 minutos porque bajaba y corría los 5 navegadores contra pruebas que esperan una API local en `:3000`. 2) Al correr la primera prueba de carga k6 contra `api`, al superar el tope de 3.000 req/min el plugin `@fastify/rate-limit` empezó a devolver `429` incluso a los scrapes de Prometheus en `GET /api/v1/metrics`. |
| Corrección aplicada y verificación | 1) En `web` (`9a3e2d0`, `8b1ce60`) se arreglaron los imports, se creó la suite independiente `tests/smoke/ci-smoke.spec.ts` (4/4 OK en 27,2 s en Chromium) y se ajustó `playwright.yml` para correr solo Chromium y `smoke` por defecto, dejando selectores en `workflow_dispatch` para otras suites/navegadores. 2) En `api` (`4367d01`) se agregó `allowList` para `/api/v1/metrics` en `src/main.ts` y se ajustó `test/k6/load-test.js` para validar tanto `200 ALIVE` como `429` por protección DDoS. |

---

## 6. Resultados de Pruebas de Rendimiento, Carga y Estrés (ISO/IEC 25010)

Las pruebas se ejecutaron el 02/12/2026 con **k6 (`grafana/k6:0.57.0`)** sobre la API compilada (`node dist/main.js`, NestJS 11 + Fastify 5) conectada a Supabase local, mientras **Prometheus (`localhost:9090`)** recolectaba `/api/v1/metrics` cada 5 segundos y **Grafana (`localhost:3001`)** graficaba el tráfico en el dashboard `LUM Natural Care — API Observability (Prometheus)`.

### 6.1 Resultados reales obtenidos en la corrida de estrés (k6 + Prometheus/Grafana)

| Escenario / Endpoint evaluado | Tipo de prueba | Usuarios virtuales (VUs) | Duración | Requests ejecutadas | Latencia p95 global | Throughput promedio | Errores `5xx` / inesperados | Comportamiento observado | Veredicto |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| `GET /api/v1/health/live` (`health_stress`) | Carga y estrés (rampa 5 → 25 → 50 → 0) | Hasta 50 VUs | 30 s | 4.056 | 11,63 ms | ~135 req/s | 0 (0,00%) | 2.332 respuestas `200 ALIVE` y 1.724 bloqueos `429` al superar el tope de 3.000 req/min (`@fastify/rate-limit`). | Aprobado |
| `GET /api/v1/products` sin JWT (`auth_guard_concurrency`) | Concurrencia sobre control de acceso | 10 VUs constantes | 20 s | 660 | 11,63 ms | ~33 req/s | 0 (0,00%) | 660/660 bloqueados con HTTP `401` por `SupabaseAuthGuard`. | Aprobado |
| `POST /api/v1/auth/login` con clave mala (`login_bruteforce_check`) | Simulación de fuerza bruta | 1 VU (8 iteraciones) | 1,5 s | 8 | 11,63 ms | — | 0 (0,00%) | 4 respuestas `401` y 4 respuestas `429` (bloqueo automático desde el 5.º intento fallido). | Aprobado |
| **Total consolidado k6** | **3 escenarios en paralelo** | **Pico de 61 VUs** | **30,1 s** | **4.724** | **11,63 ms** | **~157 req/s** | **0 (0,00%)** | **2.392 rechazos de seguridad/rate-limit (`401`/`429`) confirmados en Grafana; `/api/v1/metrics` respondió `200` sin cortes.** | **Aprobado (`exit 0`)** |

### 6.2 Escenarios de carga de negocio pendientes para entorno staging/producción (Fase-F)

Los escenarios que escriben datos reales en PostgreSQL o simulan tráfico con sesión autenticada (`POST /sales/quotes` con 50 VUs y `POST /webhooks/shopify` con 100 VUs) quedan definidos en el plan de capacidad para ejecutarse sobre un entorno de staging con base de datos aislada, de modo de no ensuciar datos operativos ni generar pedidos ficticios en Supabase productivo.

### 6.3 Observaciones técnicas de desempeño y observabilidad

- **Velocidad del backend:** con 61 usuarios virtuales simultáneos la API mantuvo una latencia p95 de **11,63 ms** (muy por debajo del umbral de 500 ms) sin caídas ni respuestas `5xx`.
- **Validación cruzada en Grafana:** el panel *Rechazos de Seguridad / Rate Limit (401, 403, 429)* mostró exactamente **2.392** eventos, que cuadran uno a uno con las series de Prometheus: 660 (`401` en `/products`) + 4 (`401` en `/auth/login`) + 4 (`429` en `/auth/login`) + 1.724 (`429` por límite DDoS en `/health/live`).
- **Corrección clave detectada gracias a la prueba en vivo:** sin la excepción en `allowList` para `/api/v1/metrics`, un ataque DDoS también dejaba ciego a Prometheus. Tras el ajuste en `src/main.ts` (`4367d01`), Prometheus siguió leyendo métricas cada 5 segundos en ~2,5 ms durante todo el pico de carga.
- **Sentry:** sigue operando en `production` para `lum-api` y `lum-web` con releases automáticos desde GitHub Actions y **0 issues nuevos**.

---

## 7. Auditoría de Seguridad (OWASP Top 10) y Dependencias

### 7.1 Checklist de verificación OWASP Top 10 (2021)

| Código | Categoría OWASP Top 10 | Control verificado en LUM Natural Care | Resultado (v1.1) | Evidencia / Notas |
| --- | --- | --- | --- | --- |
| A01 | Broken Access Control | `SupabaseAuthGuard` (JWT + MFA AAL2), CORS con lista blanca, RLS en PostgreSQL/Storage y actualización de `@fastify/middie` y `@fastify/static`. | Cumple | AUD-01 y AUD-03 cerrados; 660/660 intentos sin JWT rechazados con `401` en k6 |
| A02 | Cryptographic Failures | HTTPS/TLS, hashing con `argon2`, Signed URLs, secretos fuera de Git y reemplazo de `Math.random()` por `crypto.randomUUID()`. | Cumple | AUD-06 y AUD-07 cerrados; Gitleaks limpio |
| A03 | Injection | Drizzle ORM parametrizado, DTO/Zod, saneamiento HTML sin regex vulnerable y parches en `cross-spawn`, `glob` y `@nestjs/core`. | Cumple | AUD-02, AUD-05 y AUD-10 cerrados |
| A04 | Insecure Design | Cálculo de precios y validación de stock en backend; 16 pruebas automáticas de límites N-Capas y SOLID (énfasis en S y D en MVP, `architecture-solid.spec.ts`). | Cumple | 16/16 pruebas de arquitectura/SOLID y 91/91 Jest en verde |
| A05 | Security Misconfiguration | Helmet, protección CSRF, rate-limit global con excepción controlada solo para `/api/v1/metrics` y actualización de Fastify 5. | Cumple | AUD-03 y AUD-10 cerrados; rate-limit probado en vivo |
| A06 | Vulnerable & Outdated Components | Escaneo continuo con Snyk, `pnpm audit` y SonarCloud SCA en `api` y `web`. | Cumple | `0` vulnerabilidades en `pnpm audit` y Snyk en ambos repositorios |
| A07 | Identification & Auth Failures | Supabase Auth JWT, MFA TOTP AAL2, bloqueo por fuerza bruta al 5.º intento fallido y protección de rutas frontend. | Cumple | Verificado en Jest (`auth.service.spec.ts`), k6 (bloqueo `429`) y Playwright (`ci-smoke.spec.ts`) |
| A08 | Software & Data Integrity Failures | Validación HMAC-SHA256 en webhooks Shopify y GitHub Actions fijadas por commit SHA con permisos mínimos. | Cumple | AUD-04 cerrado (`d3f7999`, `b8a4b2c`, `efaab39`, `ff39b86`) |
| A09 | Security Logging & Monitoring | Logs estructurados Pino, `activity_log`, Sentry en producción y stack Prometheus + Grafana operativo. | Cumple | Sentry (0 issues) + Prometheus (`UP`) + Grafana con datos reales |
| A10 | Server-Side Request Forgery (SSRF) | Consumo acotado a orígenes configurados (Supabase, Shopify, Resend) y limpieza de alertas transitivas de `webpack`. | Cumple | AUD-11 cerrado |

### 7.2 Revisión de vulnerabilidades en dependencias de terceros (antes vs. después)

| Repositorio | Paquete afectado | Hallazgo inicial (01/12/2026) | Acción aplicada | Estado final (02/12/2026) |
| --- | --- | --- | --- | --- |
| `api` | `@fastify/middie` | 1 Crítica (#44) y 3 Altas (#33, #38, #43) | Actualizado a `>=9.3.10` junto con NestJS 11 + Fastify 5 (`e1de2d2`) | Cerrado |
| `api` | `cross-spawn` | 1 Crítica (#58) | Override `>=7.1.2` en `pnpm-workspace.yaml` (`e1de2d2`) | Cerrado |
| `api` | `@nestjs/platform-fastify`, `fastify`, `@fastify/static`, `find-my-way` | 21 Altas, 10 Medias y 2 Bajas | Migración a NestJS 11 + Fastify 5.12.8 y plugins compatibles (`e1de2d2`) | Cerrado |
| `api` | `glob`, `esbuild`, `minimatch` | 1 Alta y 3 Medias | Overrides `glob >=14.0.6`, `esbuild >=0.25.0` y rangos acotados de `minimatch` (`6b25fb9`) | Cerrado |
| `api` | `@nestjs/core`, `terser`, `webpack` | 3 Medias y 2 Bajas | Actualización a NestJS 11 y regeneración de lockfile (`e1de2d2`, `6b25fb9`) | Cerrado |
| `api` y `web` | `SonarSource/sonarqube-scan-action` y Actions CI | 2 Altas (#12) y warnings Node 20 | Actualización y fijado por SHA completo con Actions Node 24 (`d3f7999`, `b8a4b2c`, `efaab39`, `ff39b86`) | Cerrado |
| `web` | `cross-spawn` | 1 Crítica (#13) | Override `>=7.1.2` en `pnpm-workspace.yaml` (`b5a6544`) | Cerrado |
| `web` | `unzipper` | 1 Media (Snyk) | Override `>=0.12.5` en `pnpm-workspace.yaml` (`ff39b86`) | Cerrado |
| `web` | `inflight` (vía `exceljs@4.4.0 → archiver@5.3.2 → glob@7.2.3`) | 1 Media (`SNYK-JS-INFLIGHT-6095116`, sin fix oficial en `inflight`) | Override `archiver >=7.0.1` en `pnpm-workspace.yaml` (`2c020c3`), manteniendo intacto el bundle `exceljs.min.js` en navegador | Cerrado (`pnpm why inflight` sin resultados) |
| `api` y `web` | **Total consolidado (`pnpm audit` y Snyk)** | **48 Dependabot / 42 Snyk (`api`); 2 Dependabot / 2 Snyk (`web`)** | **Lockfiles actualizados y verificados en CI** | **0 Críticas, 0 Altas, 0 Medias, 0 Bajas** |

---

## 8. Riesgos Residuales, Compuerta de Calidad y Dictamen de Cierre

### 8.1 Riesgos residuales e ítems diferidos al Backlog Futuro (Fase-F)

| ID | Riesgo residual o mejora pendiente | Severidad | Justificación técnica y mitigación actual | Seguimiento |
| --- | --- | --- | --- | --- |
| AUD-12a | Reporte de cobertura (`lcov`) no publicado en SonarCloud | Informativa | Las 91 pruebas unitarias y de arquitectura corren en cada push en GitHub Actions; subir el `lcov` solo mejora la visibilidad del porcentaje en el panel de SonarCloud. | Backlog técnico / Fase-F |
| AUD-12b | Pruebas de carga k6 sobre rutas autenticadas de escritura (`POST /sales/quotes`, `POST /webhooks/shopify`) | Informativa | Se probaron en vivo salud, guard JWT, fuerza bruta y rate-limit (4.724 reqs, p95 11,63 ms). Las pruebas de escritura masiva se reservan para una BD de staging aislada. | Staging / Fase-F |
| REL-01 | Sincronización final de `develop` hacia `main` y re-validación en Render | Operativa | Todas las correcciones están verificadas en `develop` (`4367d01` en `api` y `8b1ce60` en `web`); falta el merge controlado a `main` para disparar el despliegue definitivo y actualizar la vista por defecto de SonarCloud. | Paso a producción |

### 8.2 Checklist de compuerta de calidad previa al despliegue (Definition of Done)

| Estado | Criterio de verificación obligatoria | Evidencia / Respaldo |
| --- | --- | --- |
| [x] | Cero (0) hallazgos de severidad Crítica o Alta en estado Abierto. | Secciones 4.1, 5.1 y 7.2 — 0 vulnerabilidades en `pnpm audit` y Snyk en `api` y `web`. |
| [x] | Compilación limpia (`pnpm run build`) sin errores en `api` y `web`. | `nest build` OK en `api`; `tsc -b && vite build` OK (5,1 s) en `web`. |
| [x] | Análisis estático (ESLint), pruebas unitarias Jest y arquitectura SOLID en verde. | ESLint 0 errores en ambos repos; Jest 14/14 suites (91/91 tests) OK; SonarCloud Quality Gate Passed en `develop`. |
| [x] | Suite de pruebas funcionales extremo a extremo (Playwright E2E) en verde. | `tests/smoke/ci-smoke.spec.ts`: 4/4 passed en 27,2 s en Chromium; `playwright.yml` optimizado. |
| [x] | Auditoría OWASP, escaneo de dependencias y pruebas de carga/estrés ejecutados y documentados. | Snyk, `pnpm audit`, SonarCloud, k6 (4.724 reqs, p95 11,63 ms), Prometheus y Grafana probados en vivo. |
| [~] | Validación de despliegue final en Render tras merge `develop` → `main`. | Sentry operativo en producción (0 issues); pendiente únicamente ejecutar el merge `develop` → `main` y confirmar el deploy en Render. |
| [x] | Interfaz revisada con mejoras de accesibilidad y sin errores JS en consola. | Verificado en `web` (`e83dd25`) y pruebas smoke Playwright (`pageErrors = []`). |

### 8.3 Dictamen técnico final y aprobación de cierre

**VEREDICTO (VERSIÓN 1.1): APROBADO EN `develop` PARA PASO A `main` Y DESPLIEGUE PRODUCTIVO.**

Al 02/12/2026 se resolvieron todos los bloqueantes del corte inicial: 0 hallazgos Críticos y 0 Altos abiertos, 0 vulnerabilidades en `pnpm audit` y Snyk tanto en `api` como en `web`, corrección completa de las incidencias de Seguridad y Fiabilidad reportadas por SonarCloud (31 en `api` y 180 en `web`), 91/91 pruebas unitarias y de arquitectura en verde, suite smoke de Playwright ejecutando en menos de 30 segundos, y observabilidad comprobada en vivo con Sentry, Prometheus, Grafana y k6 (4.724 solicitudes, p95 de 11,63 ms, 0 errores `5xx` y 2.392 bloqueos de seguridad verificados). El paso siguiente es realizar el merge de `develop` hacia `main` en ambos repositorios y verificar el despliegue en Render.

| Rol en el proyecto | Integrante responsable | Veredicto | Fecha | Conformidad |
| --- | --- | --- | --- | --- |
| Auditor Técnico / Seguridad y DevOps | Benjamín Emiliano González Araya | Aprobado en `develop` (v1.1) | 02/12/2026 | Conforme |
| Desarrollo Full-Stack / QA y Documentación | Alexis Margas | Pendiente firma | 02/12/2026 | Pendiente |
| Desarrollo Backend / Integraciones | Nicolás Díaz | Pendiente firma | 02/12/2026 | Pendiente |

---

## 9. Referencias Normativas y Fuentes Oficiales

| Referencia normativa | Descripción y fuente oficial de consulta |
| --- | --- |
| ISO/IEC/IEEE 29119-3:2021 | International Organization for Standardization (2021). *Software and systems engineering - Software testing - Part 3: Test documentation*. Sustituye a IEEE 829 y define las plantillas de Test Summary Report y Test Incident/Defect Report. [softwaretestingstandard.org](https://softwaretestingstandard.org/) \| [iso.org](https://www.iso.org/) |
| ISO/IEC 25010:2023 | International Organization for Standardization (2023). *Systems and software engineering - Systems and software Quality Requirements and Evaluation (SQuaRE) - Product quality model*. [iso25000.com](https://iso25000.com/) |
| OWASP Top 10:2021 | Open Worldwide Application Security Project (2021). *OWASP Top 10 Web Application Security Risks*. [owasp.org/Top10](https://owasp.org/Top10/) |
| OWASP ASVS | Open Worldwide Application Security Project. *Application Security Verification Standard (ASVS)*. [owasp.org/ASVS](https://owasp.org/www-project-application-security-verification-standard/) |
| The Scrum Guide (2020) | Schwaber, K., & Sutherland, J. (2020). *La Guía de Scrum*. [scrumguides.org](https://scrumguides.org/scrum-guide.html) |

---

## Anexo A. Evidencias Visuales del Corte Inicial (01/12/2026)

Nota: Conservar las 3 capturas originales de la Versión 1.0 como línea base del antes:

- **Figura 1.** Sentry — Releases activos en ambiente `production` para `lum-api` y `lum-web` (0 nuevos issues).
- **Figura 2.** Snyk — Estado inicial de vulnerabilidades en `package.json` (`api`: 9 C, 17 H, 14 M, 2 L; `web`: 2 M).
- **Figura 3.** SonarCloud — Estado inicial de Quality Gate en `Failed` (`api` y `web`, 01/12/2026 21:47).

## Anexo B. Evidencias Visuales de Cierre y Re-verificación (02/12/2026)

Nota: Insertar las capturas faltantes del después (Figuras 4, 5 y 7) al revisar en Word o Google Docs (la Figura 6 ya está incrustada en el `.docx`):

- **Figura 4.** Snyk (`api` y `web` en `develop`) — `0` vulnerabilidades críticas, altas, medias y bajas tras la actualización a NestJS 11 + Fastify 5 y los overrides de `cross-spawn`, `glob`, `esbuild`, `unzipper` y `archiver`.
- **Figura 5.** SonarCloud (`api` y `web` en rama `develop`) — Quality Gate en `Passed` y calificaciones en verde (`A`).
- **Figura 6.** Grafana (`http://localhost:3001/d/lum-api-overview/10609a7`) y Prometheus (`http://localhost:9090`) — Dashboard en vivo tras la corrida de **k6** (4.724 solicitudes, latencia p95 de 11,63 ms, 0 errores `5xx` y 2.392 rechazos `401`/`429`).
- **Figura 7.** GitHub Actions — Workflows en verde en `develop` (CI Lint/Tests/Build, Evidencias de Seguridad, Sentry Release y Playwright Smoke).
