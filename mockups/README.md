# Wireframes RBE

Entregable base de mockups/wireframes generado a partir de `pantallas.md`.

## Archivos

- `mockups/index.html`: indice raiz para elegir entre wireframe y mockup.
- `mockups/wireframe/index.html`: indice del wireframe.
- `mockups/wireframe/desktop/`: wireframes desktop, una pantalla por archivo a ancho completo.
- `mockups/wireframe/mobile/`: wireframes mobile, una pantalla por archivo en frame smartphone.
- `mockups/styles/wireframe-screen.css`: base visual compartida de wireframes.
- `mockups/mockup/index.html`: indice del mockup visual.
- `mockups/mockup/desktop/`: mockups desktop, una pantalla por archivo a ancho completo.
- `mockups/mockup/mobile/`: mockups mobile, una pantalla por archivo en formato smartphone.
- `mockups/mockup/styles/mockup-screen.css`: base visual compartida del mockup.
- `mockups/mockup/assets/`: biblioteca visual del mockup.
- `design-system/escaparate-digital-rbe/MASTER.md`: sistema de diseno base persistido desde `ui-ux-pro-max`.

## Cobertura

- Escaparate publico: home, busqueda, catalogo, ficha de producto, directorios y detalle de reserva.
- Tienda online: portada, catalogo, carrito, checkout y confirmacion.
- Backoffice productor: login, dashboard, productos, editor, pedidos, detalle y configuracion.
- Administracion OAPN: panel global multi-tenant.

## Separacion de entregables

- `mockups/wireframe/` contiene todo el sistema de wireframes.
- `mockups/mockup/` contiene todo el sistema de mockups visuales.
- Cada pieza del mockup y del wireframe tiene dos archivos: `desktop` y `mobile`.
- Las versiones desktop ocupan ancho completo y ya no comparten lienzo con otras pantallas.
- Las versiones mobile se presentan como pantallas claramente contenidas en un smartphone.

## Uso

Abre `mockups/index.html` para elegir entre wireframe y mockup.
Abre `mockups/wireframe/index.html` para navegar el wireframe.
Abre `mockups/mockup/index.html` para navegar el mockup visual.

## Criterios aplicados

- Visual editorial y territorial, evitando look de marketplace generico.
- Jerarquia mobile-first para modulos operativos.
- Componentes simplificados para productores con baja madurez digital.
- Trazabilidad y sostenibilidad visibles en puntos de decision.
- Tipografia `Playfair Display + Inter` para balance entre institucional, editorial y legibilidad operativa.
- Una sola pantalla por documento para evitar composiciones crowded.
- Wireframes en baja fidelidad real: menos bloques simultaneos, mas aire y etiquetas funcionales mas claras.
- Mockups con fotos de archivo y wireframes con placeholders `[X]` en zonas de imagen.
