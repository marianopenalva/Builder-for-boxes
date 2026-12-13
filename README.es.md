# Builder for Boxes

🇬🇧 [Read this in English](README.en.md)

![Versión](https://img.shields.io/badge/versi%C3%B3n-1.0.0-c0262d)
![WooCommerce](https://img.shields.io/badge/WooCommerce-HPOS%20compatible-96588a)
![Licencia](https://img.shields.io/badge/licencia-GPL--2.0--or--later-blue)

Plugin de WooCommerce para vender **cajas y packs de productos personalizables**. El cliente elige qué productos lleva su caja, ajusta las cantidades, sustituye productos por alternativas recomendadas, añade extras con un buscador y ve el total actualizado en tiempo real, todo desde una única interfaz.

Autor: **Mariano Penalva Vázquez**

---

## Características

- **Nuevo tipo de producto** «BoxBuilder Bundle» integrado en el editor de productos de WooCommerce.
- **Dos modalidades de caja**
  - *Prediseñada modificable*: la caja arranca con las cantidades predeterminadas y el cliente puede ajustarlas.
  - *Personalizada desde cero*: la caja arranca vacía (o con los mínimos obligatorios).
- **Dos sistemas de precio**
  - *Precio fijo*: el cliente paga el precio de la caja más los productos adicionales que añada.
  - *Suma de productos*: se cobra la suma de los productos y cantidades elegidos.
- **Configuración por producto**: cantidad mínima, máxima y predeterminada, con ordenación por arrastrar y soltar.
- **Límites globales**: mínimo y máximo de unidades totales de la caja, con validación en el panel y en el servidor.
- **Productos adicionales**: buscador en vivo (AJAX) para que el comprador añada otros productos simples o variaciones.
- **Intercambio de productos**: cada producto puede sustituirse por alternativas recomendadas, calculadas a partir de las etiquetas de producto (`product_tag`) compartidas.
- **Soporte de variaciones**: se pueden usar productos simples y variaciones concretas de productos variables.
- **Control de stock de los componentes**: se valida al añadir al carrito y al finalizar la compra, se reserva y se descuenta el stock de cada producto de la caja, y se restaura al cancelar o reembolsar.
- **Contenido guardado en el pedido**: la composición exacta de cada caja queda en el carrito, el checkout, los emails y el pedido como instantánea histórica.
- **Compatibilidad con facturas**: la línea de la caja muestra el precio realmente cobrado (pensada para funcionar con *PDF Invoices & Packing Slips*; hay ganchos para otros plugins).
- **Personalización visual**: página de ajustes con 8 colores que se aplican mediante variables CSS.
- **Shortcode** y soporte para temas de bloques.
- **Compatible con HPOS** (tablas de pedidos personalizadas de WooCommerce).
- **Migración automática** de cajas creadas con otros plugins de packs (`bundle`, `woosb`, `yith_bundle`, `mix-and-match`) al activar el plugin.

---

## Requisitos

- WordPress 6.5 o superior (por la cabecera `Requires Plugins`).
- WooCommerce instalado y activo.

---

## Instalación

1. Descarga o clona este repositorio:
   ```bash
   git clone https://github.com/marianopenalva/builder-for-boxes.git
   ```
2. Copia la carpeta `builder-for-boxes` en `wp-content/plugins/` (o comprímela en `.zip` y súbela desde *Plugins → Añadir nuevo → Subir plugin*).
3. Activa el plugin desde el panel de plugins. Por ahora aparece en la lista como *BoxBuilder for WooCommerce*.

---

## Uso

### Crear una caja

1. Ve a *Productos → Añadir nuevo*.
2. En *Datos del producto* selecciona el tipo **BoxBuilder Bundle**.
3. Si usas precio fijo, indica el precio en la pestaña *General*.
4. Abre la pestaña **BoxBuilder** y configura:
   - **Nombre e imagen de la caja** que se muestran en la tarjeta fija del constructor.
   - **Modalidad de caja** (prediseñada o personalizada).
   - **Sistema de precios** (fijo o suma de productos).
   - **Productos adicionales**: permite o no el buscador de extras.
   - **Cantidad mínima y máxima** de unidades totales.
   - **Productos de la caja**: busca productos o variaciones y define mínimo, máximo y cantidad predeterminada de cada uno. Arrastra las filas para cambiar el orden.
5. Publica el producto.

El constructor aparece automáticamente bajo la descripción corta en la página de producto.

### Mostrar una caja en cualquier página

```
[boxbuilder id="123"]
```

Sustituye `123` por el ID del producto BoxBuilder.

### Cambiar los colores

*WooCommerce → Estilos BoxBuilder*. Se pueden modificar el color principal (y sus variantes oscura y clara), bordes, textos, tarjetas y fondo, y restablecer la paleta original con un botón.

---

## Cómo funciona

1. **Configuración (admin)**: los ajustes de cada caja se guardan como metadatos del producto (`_boxbuilder_*`). Al guardar, el servidor normaliza los límites y rechaza combinaciones imposibles (por ejemplo, que la suma de los mínimos supere el máximo de la caja) sin perder la configuración anterior.
2. **Constructor (frontend)**: la plantilla `templates/frontend/builder.php` pinta las tarjetas de producto y el resumen. `frontend-builder.js` gestiona cantidades, intercambios, extras y el total.
3. **Presupuesto en el servidor**: el precio mostrado se pide al servidor, que usa el mismo cálculo que el carrito. El navegador nunca decide el precio.
4. **Validación al añadir al carrito**: el servidor vuelve a comprobar cantidades, límites, reemplazos, extras y stock. Lo que llega del navegador nunca se da por bueno.
5. **Carrito y pedido**: la selección se guarda en la línea del carrito, el precio se recalcula en cada carga del carrito y, al crear el pedido, se guarda el contenido, el stock a descontar y una instantánea de los productos.
6. **Peticiones públicas protegidas**: las llamadas AJAX usan *nonce* y un límite de peticiones por IP.

---

## Estructura del proyecto

```
builder-for-boxes/
├── boxbuilder-woocommerce.php          # Archivo principal, registro del tipo de producto y activación
├── includes/
│   ├── class-wc-product-boxbuilder.php # Clase del producto: límites, validación, precios, extras
│   ├── class-admin.php                 # Pestaña del producto, guardado y página de estilos
│   ├── admin/
│   │   └── class-product-selector.php  # Selector de productos y tabla de configuración
│   └── frontend/
│       ├── class-frontend.php          # Render del constructor, shortcode y assets
│       └── class-cart.php              # Carrito, precios, pedidos, stock, facturas y AJAX
├── templates/
│   └── frontend/
│       └── builder.php                 # Plantilla del constructor
└── assets/
    ├── css/
    │   ├── frontend-builder.css        # Estilos del constructor
    │   └── frontend-builder-extras.css # Estilos del buscador de extras
    └── js/
        ├── frontend-builder.js         # Lógica del constructor
        └── admin-product-selector.js   # Lógica del panel de administración
```

---

## Para desarrolladores

### Filtros y acciones

| Gancho | Tipo | Descripción |
| --- | --- | --- |
| `boxbuilder_legacy_product_types` | filtro | Tipos de producto de otros plugins que se convierten a BoxBuilder. |
| `boxbuilder_invoice_context_start` | acción | Recibe el pedido. Llámala antes de generar una factura con un plugin no soportado de serie. |
| `boxbuilder_invoice_context_end` | acción | Cierra el contexto de factura abierto con la acción anterior. |

Ejemplo para un plugin de facturas personalizado:

```php
do_action( 'boxbuilder_invoice_context_start', $order );
// ... generar la factura ...
do_action( 'boxbuilder_invoice_context_end' );
```

### Convenciones

El proyecto se llama **Builder for Boxes**, pero sus identificadores internos conservan el prefijo original `boxbuilder`.

- Prefijo de metadatos: `_boxbuilder_`.
- Text domain: `boxbuilder-woocommerce`.
- Constantes: `BOXBUILDER_VERSION`, `BOXBUILDER_PATH`, `BOXBUILDER_URL`.

---

## Versión

**1.0.0**: primera versión estable.

---

## Autor

**Mariano Penalva Vázquez**

## Licencia

Distribuido bajo la licencia **GPL-2.0-or-later**, la misma que usan WordPress y WooCommerce. Consulta el archivo `LICENSE` para más detalles.
