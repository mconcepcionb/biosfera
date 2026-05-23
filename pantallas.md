# Arquitectura de Pantallas — Escaparate Digital RBE

La plataforma debe comportarse como un híbrido entre:

* Un **marketplace institucional curado** (similar a un directorio editorial).
* Una **red distribuida de tiendas de productor**.
* Un **backoffice SaaS multi-tenant** para productores y gestores OAPN.

Las referencias funcionales y de UX más cercanas serían:

* [WooCommerce](https://woocommerce.com?utm_source=chatgpt.com) → simplicidad operativa para pequeños productores.
* [PrestaShop](https://prestashop.com?utm_source=chatgpt.com) → estructura de catálogo, pedidos y configuración comercial.
* [Shopify](https://www.shopify.com?utm_source=chatgpt.com) → claridad de onboarding y gestión simplificada.
* [Airbnb](https://www.airbnb.com?utm_source=chatgpt.com) y [Etsy](https://www.etsy.com?utm_source=chatgpt.com) → inspiración para descubrimiento y narrativa de productor.

No obstante, la solución debe mantener una identidad propia centrada en:

* sostenibilidad,
* territorialidad,
* trazabilidad,
* narrativa de origen,
* y baja fricción tecnológica para productores pequeños.

---

# 1. Escaparate Público (Frontend Consumidor)

Este módulo es principalmente editorial, exploratorio y de descubrimiento.

## 1.1 Home / Landing Page

### Objetivo

Introducir el ecosistema RBE y dirigir rápidamente al usuario hacia productos, productores o reservas.

### Secciones principales

* Hero principal con:

  * buscador global,
  * claim institucional,
  * CTA “Explorar productos”.
* Bloque “Productos destacados”.
* Bloque “Productores destacados”.
* Mapa resumido de Reservas.
* Categorías rápidas:

  * Alimentación,
  * Artesanía,
  * Cosmética,
  * Textil,
  * Gourmet,
  * Frescos.
* Carrusel de:

  * productos de temporada,
  * campañas,
  * lotes especiales.
* Bloque editorial:

  * sostenibilidad,
  * impacto local,
  * consumo responsable.
* Footer institucional:

  * legal,
  * accesibilidad,
  * idiomas,
  * contacto.

### Inspiraciones UX

* Home de Etsy.
* Home de Shopify Markets.
* Landing de marketplaces agroalimentarios.

---

## 1.2 Resultados de Búsqueda Global

### Objetivo

Permitir búsqueda unificada sobre:

* productos,
* productores,
* reservas,
* categorías.

### Componentes

#### Barra superior persistente

* búsqueda predictiva,
* autocompletado,
* sugerencias.

#### Panel lateral de filtros

### Productos

* categoría,
* tipo de producto,
* reserva,
* certificaciones,
* ecológico,
* km0,
* disponibilidad,
* rango de precio.

### Productores

* ubicación,
* tamaño,
* tipo de actividad.

### Reservas

* comunidad autónoma,
* ecosistema.

#### Área principal

Resultados agrupados por tabs:

* Productos,
* Productores,
* Reservas.

### Cards de producto

* fotografía,
* nombre,
* productor,
* reserva,
* etiquetas,
* CTA.

### Estados UX

* vacío,
* sin resultados,
* loading,
* error.

---

## 1.3 Catálogo de Productos

Inspirado parcialmente en categorías de WooCommerce y PrestaShop.

### Componentes

#### Header contextual

* categoría actual,
* breadcrumbs,
* descripción editorial.

#### Grid adaptable

Desktop:

* 4 columnas.

Tablet:

* 2-3 columnas.

Mobile:

* 1-2 columnas.

#### Card de producto

* imagen principal,
* badges:

  * ecológico,
  * artesanal,
  * temporada,
  * denominación,
* precio orientativo,
* productor,
* reserva,
* CTA:

  * “Ver producto”.

#### Ordenación

* relevancia,
* novedades,
* precio,
* popularidad,
* sostenibilidad destacada.

---

## 1.4 Ficha de Producto

Pantalla crítica del sistema.

Debe combinar:

* eCommerce,
* storytelling,
* trazabilidad.

## Estructura

### Cabecera

* galería multimedia,
* zoom,
* vídeo opcional.

### Información principal

* nombre,
* productor,
* reserva asociada,
* precio o rango,
* disponibilidad,
* formatos:

  * kg,
  * unidades,
  * lotes.

### CTA principal

* “Comprar en tienda del productor”.

### Bloque descriptivo

* descripción larga,
* proceso artesanal,
* ingredientes,
* origen,
* impacto ecológico.

### Trazabilidad

* lote,
* procedencia,
* certificaciones,
* sellos.

### Bloque “Conoce al productor”

Mini perfil enlazado.

### Productos relacionados

* misma reserva,
* mismo productor,
* categoría similar.

### Componentes avanzados

* compartir,
* favoritos,
* recomendaciones,
* productos de temporada.

---

## 1.5 Directorio de Productores

### Modos de visualización

* mapa,
* lista,
* grid.

### Card de productor

* logo,
* nombre,
* reserva,
* categorías,
* mini descripción,
* productos destacados.

### Filtros

* región,
* tipo de producto,
* certificaciones,
* venta online activa.

---

## 1.6 Perfil Público del Productor

Inspirado en tiendas Etsy + perfiles Shopify.

## Secciones

### Hero

* logo,
* banner,
* historia,
* ubicación.

### Información

* misión,
* sostenibilidad,
* certificaciones,
* métodos de producción.

### Catálogo integrado

Productos filtrados de ese productor.

### Información comercial

* tiempos de envío,
* zonas de entrega,
* idiomas,
* contacto.

### Multimedia

* galería,
* vídeos,
* finca/taller.

---

## 1.7 Directorio de Reservas

### Componentes

* mapa interactivo,
* clustering,
* filtros geográficos,
* vista lista.

### Card de reserva

* fotografía,
* nombre,
* comunidad autónoma,
* número de productores.

---

## 1.8 Detalle de Reserva

Pantalla semieditorial.

## Secciones

* hero visual,
* descripción ambiental,
* biodiversidad,
* mapa,
* productores asociados,
* productos destacados,
* contenidos culturales,
* turismo relacionado.

---

# 2. Entorno de Tienda Online

Este módulo funciona como tienda simplificada multi-tenant.

Cada productor dispone de:

* branding básico,
* catálogo propio,
* checkout configurable.

---

## 2.1 Portada de Tienda

### Componentes

* logo,
* banner,
* descripción,
* categorías,
* destacados,
* políticas de envío.

### Navegación

* inicio,
* catálogo,
* contacto,
* carrito.

### Elementos opcionales

* promociones,
* packs,
* productos de temporada.

---

## 2.2 Catálogo de Tienda

Similar a WooCommerce simplificado.

### Funcionalidades

* filtros rápidos,
* búsqueda interna,
* variantes,
* disponibilidad.

### Producto rápido

* añadir al carrito,
* selector de formato,
* selector de cantidad.

---

## 2.3 Carrito

## Componentes

### Tabla de líneas

* producto,
* formato,
* cantidad,
* subtotal.

### Gestión avanzada

* edición inline,
* validación de stock,
* productos pesables.

### Costes

* envío dinámico,
* impuestos,
* descuentos.

### Resumen

* subtotal,
* envío,
* impuestos,
* total.

---

## 2.4 Checkout

Debe minimizar fricción.

Inspiración:

* Shopify Checkout,
* Stripe Checkout.

## Pasos

### 1. Datos personales

* nombre,
* email,
* teléfono.

### 2. Dirección

* autocompletado,
* validación.

### 3. Envío

* estándar,
* recogida,
* zonas especiales.

### 4. Pago

* tarjeta,
* Bizum,
* transferencia.

### 5. Confirmación final

* resumen completo,
* aceptación legal.

---

## 2.5 Confirmación de Pedido

### Información

* número pedido,
* resumen,
* email enviado,
* estado inicial.

### CTA secundarios

* seguir comprando,
* descargar factura,
* contactar productor.

---

# 3. Backoffice Productor

Debe priorizar simplicidad operativa.

Muchos productores tendrán:

* baja madurez digital,
* uso principalmente móvil/tablet,
* conexión irregular.

---

# 3.1 Login y Acceso

## Características

* OIDC,
* MFA opcional,
* recuperación contraseña,
* multirol.

### Roles

* productor,
* operador,
* administrador OAPN.

---

# 3.2 Dashboard

Inspiración:

* WooCommerce Analytics,
* Shopify Admin.

## Widgets

* ventas,
* pedidos pendientes,
* stock bajo,
* productos más vendidos,
* incidencias.

### Feed rápido

* últimos pedidos,
* mensajes,
* alertas.

---

# 3.3 Gestión de Productos

Pantalla central operativa.

## Tabla principal

* imagen,
* SKU,
* stock,
* estado,
* precio,
* visibilidad.

## Acciones

* crear,
* duplicar,
* archivar,
* desactivar.

---

# 3.4 Editor de Producto

Inspirado en PrestaShop moderno.

## Tabs

### General

* nombre,
* descripción,
* categorías.

### Multimedia

* imágenes,
* vídeo.

### Inventario

* stock,
* lotes,
* SKU.

### Comercial

* precio,
* impuestos,
* descuentos.

### Logística

* peso,
* dimensiones,
* zonas envío.

### SEO

* slug,
* meta,
* OpenGraph.

---

# 3.5 Gestión de Pedidos

## Tabla

* pedido,
* cliente,
* estado,
* importe,
* fecha.

## Estados

* pendiente,
* confirmado,
* preparado,
* enviado,
* entregado,
* cancelado.

---

# 3.6 Detalle de Pedido

## Componentes

### Cabecera

* datos cliente,
* dirección,
* método pago.

### Líneas

* productos,
* cantidades,
* lotes.

### Ajustes especiales

Muy importante para:

* productos frescos,
* peso variable.

### Acciones

* modificar peso final,
* generar factura,
* generar albarán,
* marcar enviado.

---

# 3.7 Configuración Comercial

## Áreas

### Pagos

* Bizum,
* TPV,
* transferencia.

### Envíos

* zonas,
* tarifas,
* reglas.

### Branding

* logo,
* colores,
* banner.

### Legal

* políticas,
* RGPD,
* devoluciones.

---

# 3.8 CMS / Administración Global OAPN

Multi-tenant institucional.

## Funciones

### Gestión de productores

* alta,
* validación,
* suspensión.

### Gestión editorial

* reservas,
* campañas,
* contenidos destacados.

### Moderación

* productos,
* imágenes,
* cumplimiento normativo.

### Reporting

* métricas globales,
* impacto territorial,
* actividad comercial.

---

# 4. Componentes Transversales

---

## Responsive

Prioridad:

1. móvil,
2. tablet,
3. desktop.

Especialmente crítico en:

* backoffice productor,
* gestión pedidos.

---

## Accesibilidad

Objetivo:

* WCAG 2.1 AA.

### Requisitos

* contraste,
* navegación teclado,
* lectores pantalla,
* foco visible,
* formularios accesibles.

---

## Multilingüismo

Idiomas mínimos:

* castellano,
* gallego,
* catalán,
* euskera.

Arquitectura preparada para:

* inglés,
* francés.

---

## Diseño Visual

La estética debería evitar parecer:

* “marketplace genérico”,
* “ERP clásico”.

Dirección visual recomendada:

* fotografía grande,
* materiales naturales,
* tipografía limpia,
* UI minimalista,
* tonos tierra/neutros,
* énfasis editorial y territorial.

---

# 5. Pantallas Adicionales Recomendadas

## Consumidor

* favoritos,
* histórico navegación,
* contacto productor,
* FAQ,
* política envíos,
* incidencias.

## Productor

* exportación CSV,
* importación catálogo,
* gestión promociones,
* cupones,
* analytics avanzados.

## Administrador

* auditoría,
* trazabilidad acciones,
* gestión incidencias,
* monitorización integraciones.

