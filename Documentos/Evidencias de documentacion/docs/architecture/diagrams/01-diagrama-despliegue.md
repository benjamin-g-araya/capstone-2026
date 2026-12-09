# Diagrama de Despliegue (UML) - LUM Natural Care

| Atributo | Detalle |
| :--- | :--- |
| **Enfoque del diagrama** | Vista física y de infraestructura en la nube (comunicación cliente-servidor, persistencia, integraciones externas y validación CI/CD). |
| **Notación utilizada** | UML - Diagrama de Despliegue (nodos, entornos de ejecución, artefactos y protocolos de comunicación). |
| **Alcance técnico** | Infraestructura activa en la rama `develop` para el despliegue productivo de LUM Natural Care (excluye integraciones diferidas a Fase-F). |

## 1. Propósito y enfoque

Este diagrama complementa las vistas estáticas de arquitectura lógica y modelo de datos, documentando en qué plataformas y entornos de ejecución reside cada componente del sistema y a través de qué protocolos se comunican entre sí. Su propósito es entregar una visión general y única de la comunicación cliente-servidor, los mecanismos de seguridad perimetral y las dependencias externas necesarias para operar la plataforma en producción.

## 2. Vista general de la infraestructura

![Diagrama de Despliegue UML - LUM Natural Care](./images/diagrama_despliegue_lum_lucidchart.png)

## 3. Descomposición por nodos y entornos de ejecución

La infraestructura se organiza en cinco zonas funcionales diferenciadas por responsabilidad:

| Zona / Nodo de despliegue | Estereotipo UML | Artefactos desplegados | Responsabilidad principal |
| :--- | :--- | :--- | :--- |
| **Navegador Web del Cliente** | `«dispositivo»` | SPA LUM Web (`React 19`, `Vite`, `React Query`, interceptor HTTP de autenticación). | Ejecutar la interfaz de usuario, gestionar el estado asíncrono y caché en cliente, administrar la sesión `Bearer JWT AAL2` con renovación automática ante respuestas `401`, procesar archivos Excel/PDF en el navegador y cargar archivos hacia Storage. |
| **Render - Servicio Web Estático #1 (Frontend)** | `«entorno de ejecución»` | Paquete estático compilado `dist` (`HTML`, `CSS`, `JS`, `ExcelJS` y `PDF.js`). | Distribuir los activos estáticos optimizados de la aplicación cliente mediante CDN con baja latencia y desacoplados del ciclo de ejecución del servidor backend. |
| **Render - Servicio Web #2 (Backend Node.js 20)** | `«entorno de ejecución»` | Puerta de Enlace API LUM (`NestJS 10` + `Fastify 4`) y Monolito Modular (`Auth`, `Clientes/CRM`, `Inventario`, `Ventas`, `Post-Venta` + `Drizzle ORM`). | Aplicar controles de seguridad perimetral (`Helmet`, `CORS`, `Rate Limit`, protección `CSRF`, `Guard AAL2` y verificación de webhooks), despachar internamente los casos de uso de negocio, operar la persistencia relacional y consumir las APIs externas. |
| **Supabase - Plataforma de Datos** | `«servicio cloud»` | PostgreSQL Administrado (pool de conexiones y RLS), Supabase Auth (`GoTrue JWT` y `MFA TOTP AAL2`) y Supabase Storage (`productos`, `supplies` y `private-pdfs`). | Centralizar la persistencia transaccional con seguridad a nivel de fila (RLS), la gestión de identidad y doble factor, y el almacenamiento de imágenes públicas y documentos PDF privados mediante URLs firmadas. |
| **Integraciones de Terceros** | `«servicios externos»` | Shopify (`Admin REST API` y Webhooks), Resend (`Email API` y Webhooks) y Sentry (telemetría opcional). | Sincronizar catálogo, stock y pedidos de la tienda e-commerce, gestionar el envío y trazabilidad de correos post-venta y capturar errores o trazas del backend cuando `SENTRY_DSN` está activo. |
| **GitHub Actions (`ubuntu-latest`)** | `«entorno CI/CD»` | Flujos `Web - playwright.yml` y `API - ci.yml`. | Ejecutar controles automatizados de calidad en cada `push` y `pull request` (ESLint, `nest build`, pruebas unitarias Jest con auditoría SOLID y pruebas E2E Playwright) generando reportes como artefactos sin ejecutar despliegue directo. |

## 4. Matriz de comunicaciones, protocolos y seguridad

| Origen | Destino | Protocolo y mecanismo de seguridad | Propósito del intercambio |
| :--- | :--- | :--- | :--- |
| Navegador Web (SPA) | Render Frontend (`dist`) | `HTTPS / GET` | Descarga inicial de activos estáticos (HTML, CSS, JS). |
| Navegador Web (SPA) | Render Backend (API LUM) | `HTTPS / REST JSON` con `Bearer JWT AAL2` y renovación ante `401` | Consumo de endpoints de negocio protegidos por autenticación MFA. |
| Navegador Web (SPA) | Supabase Storage | `HTTPS` con `Anon Key` (imágenes) y `Signed URL` (`PUT`/`GET`) | Subida directa de fotografías de catálogo e insumos, y descarga/carga controlada de PDFs privados de cotizaciones. |
| Render Backend (Monolito) | Supabase PostgreSQL | `TCP / TLS` (protocolo PostgreSQL vía `postgres.js` y `Drizzle ORM`) | Lectura y escritura transaccional sobre el modelo relacional con consultas parametrizadas. |
| Render Backend (Monolito) | Supabase Auth | `HTTPS / REST` con `apikey` y `Bearer` | Gestión de inicio de sesión, renovación de tokens y verificación MFA TOTP. |
| Render Backend (Monolito) | Supabase Storage | `HTTPS / REST` con `Service Role Key` | Emisión de URLs firmadas temporales (`private-pdfs`) y limpieza segura de archivos huérfanos. |
| Render Backend (Monolito) | Shopify | `HTTPS Admin REST` con `X-Shopify-Access-Token` | Consulta y sincronización de catálogo, inventario y pedidos. |
| Shopify | Render Backend (API LUM) | Webhooks `HTTPS / JSON` firmados con `HMAC-SHA256` | Notificación en tiempo real de eventos de pedidos y actualizaciones de catálogo. |
| Render Backend (Monolito) | Resend | `HTTPS REST` vía SDK oficial con `API Key` | Despacho automatizado de correos transaccionales y campañas de seguimiento post-venta. |
| Resend | Render Backend (API LUM) | Webhooks `HTTPS / JSON` | Recepción de eventos de entregabilidad (`delivered`, `bounced`, `complained`). |
| Render Backend (Monolito) | Sentry (Opcional) | `HTTPS / JSON` vía `@sentry/nestjs` (`SENTRY_DSN`) | Registro de excepciones y telemetría de rendimiento en producción. |
| GitHub Actions | Render (Frontend y Backend) | Validación CI en `push` / `PR` (sin despliegue directo) | Verificación de compilación, arquitectura SOLID y pruebas E2E previo a la integración. |

## 5. Estrategia de despliegue y decisiones arquitectónicas

**Desacoplamiento entre Frontend y Backend en Render:** Separar la distribución de la SPA como servicio web estático respecto al contenedor Node.js 20 del backend permite escalar y versionar ambos repositorios (`Web` y `api`) de manera independiente, reduciendo carga innecesaria sobre el servidor de aplicación al delegar archivos estáticos a la capa CDN.

**Transferencia directa de archivos hacia Storage:** El navegador realiza la carga de imágenes y el intercambio de PDFs directamente contra Supabase Storage utilizando `Signed URLs` emitidas por el backend. Esta estrategia evita saturar el ancho de banda y la memoria del servidor Fastify con archivos binarios, manteniendo al mismo tiempo el control de acceso centralizado en la API.

**Defensa en profundidad y control de calidad continuo:** Todo el tráfico de negocio atraviesa la puerta de enlace del backend protegida con cabeceras `Helmet`, lista blanca `CORS`, limitación de tasa, protección `CSRF`, validación `Guard AAL2` y verificación criptográfica `HMAC-SHA256` en webhooks de Shopify. Adicionalmente, los flujos de GitHub Actions actúan como compuerta técnica obligatoria antes de consolidar cambios en las ramas principales.
