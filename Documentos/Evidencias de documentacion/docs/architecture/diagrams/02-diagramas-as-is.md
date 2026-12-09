# Diagramas de Procesos Actuales (As-Is) - LUM Natural Care

| Atributo | Detalle |
| :--- | :--- |
| **Enfoque del documento** | Modelado del estado operativo actual (As-Is) previo a la implementación de la plataforma LUM Management System. |
| **Notación utilizada** | Diagramas de flujo de trabajo con carriles de responsabilidad (*swimlanes*) e identificación secuencial de actividades (`LNC-001` a `LNC-024`). |
| **Alcance del modelado** | Ciclo comercial completo del negocio: gestión de catálogo, proceso de compra/despacho y seguimiento post-venta. |

## 1. Propósito y enfoque

Los diagramas As-Is documentan cómo operaba LUM Natural Care antes de incorporar una plataforma centralizada de gestión. Su objetivo es transparentar los actores involucrados, las dependencias manuales entre canales de venta y los puntos exactos donde se producían pérdidas de información, duplicación de trabajo y falta de trazabilidad, sirviendo como línea base para justificar los requerimientos funcionales del sistema desarrollado.

---

## 2. Flujo 1 - Gestión y publicación de productos (`LNC-001` a `LNC-004`)

Este flujo describe el procedimiento que sigue el dueño del negocio cada vez que incorpora un producto nuevo al catálogo o modifica precios, descripciones o disponibilidad de un ítem existente en sus cuatro canales comerciales.

![Flujo 1 - Gestión y publicación de productos](./images/Flujo%20de%20trabajo%20-%20LUM-Gestión%20y%20Publicación%20de%20Productos%20.drawio.png)

### Descomposición paso a paso

| Código | Actor / Carril | Actividad o decisión | Descripción operativa |
| :--- | :--- | :--- | :--- |
| **Inicio** | Dueño de LUM | Inicio del proceso | Surge la necesidad de incorporar un producto nuevo o actualizar información del catálogo vigente. |
| **LNC-001** | Dueño de LUM | Decisión: ¿Nuevo o actualización? | Determina si la operación corresponde a la creación de un producto inédito o a la edición de uno ya existente. |
| **LNC-002** | Dueño de LUM | Crea el producto | Registra los datos base del producto nuevo (nombre, precio, descripción e imágenes). |
| **LNC-003** | Dueño de LUM | Edita el producto | Modifica los atributos del producto existente (precio, stock o ficha descriptiva). |
| **LNC-004** | Dueño de LUM | Publica cambios | Aplica los cambios y gatilla la actualización replicada en cada canal de venta. |
| **Canales** | Plataforma | Actualización por vitrina | Shopify y Mercado Libre reflejan el catálogo actualizado en sus plataformas, mientras que **WhatsApp** e **Instagram** requieren actualización completamente manual. |
| **Fin** | Plataforma | Producto disponible para la venta | El producto queda visible en los canales comerciales tras completar las actualizaciones dispersas. |

### Brechas operativas identificadas

La ausencia de un catálogo maestro único obliga a replicar manualmente los cambios en redes sociales (WhatsApp e Instagram) en paralelo a los canales e-commerce, aumentando el tiempo operativo y el riesgo de publicar precios o existencias inconsistentes entre plataformas.

---

## 3. Flujo 2 - Proceso de compra y despacho (`LNC-005` a `LNC-015`)

Este flujo representa la atención de pedidos desde que el cliente decide adquirir un producto hasta la confirmación del pago y el despacho físico, diferenciando los dos caminos paralelos según el canal de origen.

![Flujo 2 - Proceso de compra y despacho](./images/Flujo%20de%20trabajo%20-%20LUM-Proceso%20de%20compra%20y%20despacho.drawio.png)

### Descomposición paso a paso

| Código | Actor / Carril | Actividad o decisión | Descripción operativa |
| :--- | :--- | :--- | :--- |
| **LNC-005** | Cliente | Decide comprar un producto | El cliente manifiesta intención de compra sobre uno o más productos de LUM Natural Care. |
| **LNC-006** | Cliente | Decisión: ¿Por qué canal compra? | Bifurca el proceso entre venta automatizada de e-commerce (`Shopify o ML`) y venta conversacional asistida (`WhatsApp o Instagram`). |
| **LNC-007** | Cliente | Completa el pedido *(rama e-commerce)* | Selecciona productos e ingresa sus datos de compra y envío en la tienda en línea. |
| **LNC-008** | Plataforma | Procesa el pago *(rama e-commerce)* | La pasarela de la tienda valida y cobra el monto del pedido. |
| **LNC-009** | Dueño de LUM | Recibe notificación *(rama e-commerce)* | Recibe el aviso del pedido pagado para proceder directamente a la preparación del despacho. |
| **LNC-010** | Cliente | Consulta el producto *(rama manual)* | Solicita información de disponibilidad, precios o condiciones vía mensaje directo en WhatsApp o Instagram. |
| **LNC-011** | Dueño de LUM | Coordina la venta *(rama manual)* | Responde manualmente, verifica stock disponible y acuerda total a pagar y datos de entrega. |
| **LNC-012** | Cliente | Confirma y paga *(rama manual)* | Acepta el pedido y realiza el pago (habitualmente vía transferencia) enviando comprobante por chat. |
| **LNC-013** | Dueño de LUM | Confirma el pago *(rama manual)* | Verifica manualmente la recepción del pago antes de liberar el pedido. |
| **LNC-014** | Dueño de LUM | Despacha el pedido | Prepara y envía físicamente la compra para ambas ramas del flujo. |
| **LNC-015 (Fin)** | Cliente | Cierre del despacho | Finaliza el ciclo de compra con el pedido despachado al cliente. |

### Brechas operativas identificadas

Las ventas por canales conversacionales consumen un alto volumen de tiempo manual en verificación de stock y comprobantes, y operan desconectadas de los pedidos de Shopify. Como resultado, no existe un consolidado unificado de ventas, historial centralizado por clienta ni descuento automático y auditable del inventario al concretar cada venta.

---

## 4. Flujo 3 - Seguimiento post-venta (`LNC-018` a `LNC-024`)

Este flujo evidencia cómo se realizaba el acompañamiento posterior a la compra y la recolección de retroalimentación de experiencia de uso con los productos cosméticos naturales.

![Flujo 3 - Seguimiento post-venta](./images/Flujo%20de%20trabajo%20-%20LUM-Seguimiento%20post-venta.drawio.png)

### Descomposición paso a paso

| Código | Actor / Carril | Actividad o decisión | Descripción operativa |
| :--- | :--- | :--- | :--- |
| **LNC-018** | Dueño de LUM | Transcurre tiempo | Pasa un lapso irregular tras el despacho del pedido, **sin fecha ni plazo definido**. |
| **LNC-019** | Dueño de LUM | Decide contactar | El inicio del seguimiento depende exclusivamente de la **memoria del dueño**, sin recordatorios ni alertas. |
| **LNC-020** | Plataforma | Contacta al cliente | Envía un mensaje manual a través de WhatsApp, Instagram o correo electrónico según el canal disponible. |
| **LNC-021** | Cliente | Cliente responde | Entrega comentarios abiertos sobre su experiencia con el producto adquirido. |
| **LNC-022** | Cliente | Decisión: ¿Da un puntaje? | Evalúa si el cliente entrega o no una valoración numérica o calificación explícita. |
| **LNC-023** | Cliente | Puntaje informal *(rama Sí)* | Si existe calificación, esta **queda únicamente dentro de la conversación** del chat o correo. |
| **LNC-024 (Fin)** | Cliente | Fin sin registro estructurado | Tanto si hay puntaje como si no, **la respuesta no queda registrada** en ninguna base de datos ni historial comercial. |

### Brechas operativas identificadas

El seguimiento post-venta carecía de cadencia definida, automatización y registro histórico. Al quedar las respuestas dispersas en conversaciones privadas, el negocio perdía oportunidades de recompra, detección temprana de incidencias dermatológicas o logísticas y medición real de satisfacción.

---

## 5. Estrategia de transformación: del diagnóstico As-Is a la solución implementada

El levantamiento de estos tres flujos fundamentó directamente la arquitectura y los módulos construidos en LUM Management System:

| Proceso As-Is | Problema raíz detectado | Solución implementada en LUM Natural Care |
| :--- | :--- | :--- |
| **Flujo 1 - Gestión de productos** | Catálogo fragmentado y actualización manual repetitiva por canal. | Catálogo maestro centralizado de Productos e Insumos con control de lotes FEFO, kits/sets, alertas de stock crítico y sincronización saliente hacia Shopify. |
| **Flujo 2 - Compra y despacho** | Pedidos desconectados entre e-commerce y redes sociales, sin trazabilidad de inventario ni clientes. | Recepción automática de ventas Shopify vía Webhooks firmados (`HMAC-SHA256`), módulo de venta manual asistida (WhatsApp/Instagram), creador de cotizaciones PDF con validación estricta de stock y Kardex transaccional auditable. |
| **Flujo 3 - Seguimiento post-venta** | Seguimiento dependiente de la memoria, sin plazos ni registro de retroalimentación. | Generación automática de casos de seguimiento tras despacho con calendario de días hábiles, envíos programados por correo vía Resend, panel de priorización con SLAs y registro persistente en la ficha CRM de cada clienta. |
