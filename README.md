# HappyMaikDeco — Plataforma Integral de E-Commerce, Inventario y Atención Omnicanal

> Plataforma web todo-en-uno (tienda pública + panel administrativo + bot oficial de WhatsApp) que digitaliza de principio a fin la operación de un negocio de decoración de fiestas y globos en Bogotá: ventas, bodega, domicilios y finanzas en un solo sistema, sin planillas manuales.

**Autor:** Christian Leonardo Alvarez Bermudez — Ingeniero de Sistemas · Maestría en Inteligencia Artificial
**Estado:** En producción, en uso diario · Código fuente privado (disponible para revisión en procesos de selección)

---

## Módulos principales

### Tienda pública y cotizador a la medida
- Catálogo conectado al **stock real** (nunca muestra productos agotados), barra dinámica de envío gratis y descuento por monto, cupones.
- Asistente web de selección rápida y formulario de solicitudes personalizadas con **Radar de Demanda**, que detecta patrones de clientes para sugerir la creación de nuevos combos.

### Bot oficial de WhatsApp (Meta Cloud API) + bandeja humana
- Atención automatizada consultiva conectada al inventario real, con menús en lista desplegable y **estacionalidad automática** (Halloween / Navidad).
- Verificación **HMAC**, idempotencia, envío de fotos oficiales y generación de pedidos en 1 clic hacia despacho.
- Bandeja compartida tipo CRM con etiquetas y notas privadas, **pausa humana configurable**, traspaso natural entre asesoras sin exponer la automatización y detector de chats fríos (ventana de 24 h).

### Inventario por recetas y bodega con escáner
- Cada combo **descuenta automáticamente sus insumos individuales** (motor de recetas) con control de bodega dual.
- Checklist interactivo de empaque con lectura **QR/SKU**, impresión de etiquetas 2×2" y cálculo automático de márgenes reales.
- Permisos estrictos por rol: el rol `bodega` no ve costos, márgenes ni finanzas. Alertas de reposición por **Telegram**.

### Despacho, domicilios y cruce de caja
- **5 modalidades de entrega**: domiciliario propio, apps prepagadas con candado de pago previo, recogida en local y transportadora.
- Liquidación quincenal/mensual de fletes y devoluciones sin duplicados, con cruce de caja automatizado.

### Finanzas, recompra y pauta
- Cuadre integral del mes y **exportación contable a Excel (.xlsx)** de 3 hojas.
- Seguimiento de clientes para recompra con scheduler semanal automático.
- Control de ROI y freno de presupuesto en campañas de pauta.

### Seguridad y adopción
- Panel administrativo aislado por **subdominio privado**, geobloqueo, protección CSRF y **RBAC** por roles (`admin` / `bodega`).
- Cumplimiento de **Ley 1581 (Habeas Data)** de Colombia.
- **Manual operativo interactivo** integrado, con checklist de primer día y rutina diaria para el equipo.

## Stack tecnológico

- **Backend:** Python 3.12 · Flask · Gunicorn (gthread) · SQLite (modo WAL)
- **Frontend:** HTML5 · CSS3 · Vanilla JS (**PWA** instalable en móvil y escritorio)
- **Integraciones:** Meta WhatsApp Business Cloud API (v21.0) · Mercado Pago API · Telegram Bot API · generación de Excel (.xlsx)
- **Infraestructura y seguridad:** Docker / Docker Compose · Traefik · HMAC-SHA256 · RBAC · CSRF · aislamiento por subdominio

## Nota sobre el código

El repositorio de código es privado por seguridad (datos de clientes y operación comercial activa). Esta página es la vitrina pública del proyecto; el código puede revisarse bajo solicitud en el marco de un proceso de selección.
