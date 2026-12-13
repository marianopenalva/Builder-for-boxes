# Builder for Boxes

🇪🇸 [Leer en español](README.es.md)

![Version](https://img.shields.io/badge/version-1.0.0-c0262d)
![WooCommerce](https://img.shields.io/badge/WooCommerce-HPOS%20compatible-96588a)
![License](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)

A WooCommerce plugin for selling **customizable product boxes and bundles**. Customers choose which products go in their box, adjust quantities, swap products for recommended alternatives, add extras through a search box, and see the total update in real time, all from a single interface.

Author: **Mariano Penalva Vázquez**

> **Note:** the plugin's user-facing interface (storefront and admin panel) is currently in Spanish. The code, documentation and repository are in English. Translations are planned.

---

## Features

- **New product type**, "BoxBuilder Bundle", integrated into the WooCommerce product editor.
- **Two box modes**
  - *Prebuilt, editable*: the box starts with default quantities and the customer can adjust them.
  - *Build from scratch*: the box starts empty (or with the required minimums).
- **Two pricing systems**
  - *Fixed price*: the customer pays the box price plus any extra products they add.
  - *Sum of products*: the customer pays the sum of the chosen products and quantities.
- **Per-product settings**: minimum, maximum and default quantity, with drag-and-drop ordering.
- **Global limits**: minimum and maximum total units per box, validated both in the admin panel and on the server.
- **Extra products**: live AJAX search so shoppers can add other simple products or variations.
- **Product swapping**: each product can be replaced by recommended alternatives, based on shared product tags (`product_tag`).
- **Variation support**: works with simple products and specific variations of variable products.
- **Component stock control**: validated when adding to cart and at checkout, reserved and reduced for every product in the box, and restored on cancellation or refund.
- **Contents saved in the order**: the exact composition of each box is kept in the cart, checkout, emails and order as a historical snapshot.
- **Invoice compatibility**: the box line shows the price actually charged (built to work with *PDF Invoices & Packing Slips*; hooks are available for other plugins).
- **Visual customization**: a settings page with 8 colors, applied through CSS variables.
- **Shortcode** and block theme support.
- **HPOS compatible** (WooCommerce custom order tables).
- **Automatic migration** of boxes created with other bundle plugins (`bundle`, `woosb`, `yith_bundle`, `mix-and-match`) when the plugin is activated.

---

## Requirements

- WordPress 6.5 or later (because of the `Requires Plugins` header).
- WooCommerce installed and active.

---

## Installation

1. Download or clone this repository:
   ```bash
   git clone https://github.com/marianopenalva/builder-for-boxes.git
   ```
2. Copy the `builder-for-boxes` folder into `wp-content/plugins/` (or zip it and upload it from *Plugins → Add New → Upload Plugin*).
3. Activate the plugin from the plugins screen. It currently appears there as *BoxBuilder for WooCommerce*.

---

## Usage

### Creating a box

1. Go to *Products → Add New*.
2. Under *Product data*, select the **BoxBuilder Bundle** type.
3. If you use fixed pricing, set the price in the *General* tab.
4. Open the **BoxBuilder** tab and configure:
   - **Box name and image** shown on the builder's fixed card.
   - **Box mode** (prebuilt or build from scratch).
   - **Pricing system** (fixed or sum of products).
   - **Extra products**: enable or disable the extras search box.
   - **Minimum and maximum quantity** of total units.
   - **Box products**: search for products or variations and set the minimum, maximum and default quantity of each. Drag rows to change the order.
5. Publish the product.

The builder appears automatically below the short description on the product page.

### Showing a box on any page

```
[boxbuilder id="123"]
```

Replace `123` with the ID of the BoxBuilder product.

### Changing the colors

Go to *WooCommerce → Estilos BoxBuilder*. You can change the main color (and its dark and light variants), borders, text, cards and background, and restore the original palette with a button.

---

## How it works

1. **Configuration (admin)**: each box's settings are stored as product metadata (`_boxbuilder_*`). On save, the server normalizes the limits and rejects impossible combinations (for example, when the sum of the minimums exceeds the box maximum) without losing the previous configuration.
2. **Builder (frontend)**: the `templates/frontend/builder.php` template renders the product cards and the summary. `frontend-builder.js` handles quantities, swaps, extras and the total.
3. **Server-side quote**: the displayed price is requested from the server, which uses the same calculation as the cart. The browser never decides the price.
4. **Add-to-cart validation**: the server checks quantities, limits, replacements, extras and stock again. Anything coming from the browser is never trusted.
5. **Cart and order**: the selection is stored in the cart line, the price is recalculated every time the cart loads, and when the order is created the contents, the stock to deduct and a snapshot of the products are saved.
6. **Protected public requests**: AJAX calls use a nonce and a per-IP rate limit.

---

## Project structure

```
builder-for-boxes/
├── boxbuilder-woocommerce.php          # Main file, product type registration and activation
├── includes/
│   ├── class-wc-product-boxbuilder.php # Product class: limits, validation, pricing, extras
│   ├── class-admin.php                 # Product tab, saving and styles page
│   ├── admin/
│   │   └── class-product-selector.php  # Product selector and settings table
│   └── frontend/
│       ├── class-frontend.php          # Builder rendering, shortcode and assets
│       └── class-cart.php              # Cart, pricing, orders, stock, invoices and AJAX
├── templates/
│   └── frontend/
│       └── builder.php                 # Builder template
└── assets/
    ├── css/
    │   ├── frontend-builder.css        # Builder styles
    │   └── frontend-builder-extras.css # Extras search styles
    └── js/
        ├── frontend-builder.js         # Builder logic
        └── admin-product-selector.js   # Admin panel logic
```

---

## For developers

### Hooks

| Hook | Type | Description |
| --- | --- | --- |
| `boxbuilder_legacy_product_types` | filter | Product types from other plugins that get converted to BoxBuilder. |
| `boxbuilder_invoice_context_start` | action | Receives the order. Call it before generating an invoice with a plugin that is not supported out of the box. |
| `boxbuilder_invoice_context_end` | action | Closes the invoice context opened by the previous action. |

Example for a custom invoicing plugin:

```php
do_action( 'boxbuilder_invoice_context_start', $order );
// ... generate the invoice ...
do_action( 'boxbuilder_invoice_context_end' );
```

### Conventions

The project is called **Builder for Boxes**, but its internal identifiers keep the original `boxbuilder` prefix.

- Metadata prefix: `_boxbuilder_`.
- Text domain: `boxbuilder-woocommerce`.
- Constants: `BOXBUILDER_VERSION`, `BOXBUILDER_PATH`, `BOXBUILDER_URL`.

---

## Version

**1.0.0**: first stable release.

---

## Author

**Mariano Penalva Vázquez**

## License

Released under the **GPL-2.0-or-later** license, the same one used by WordPress and WooCommerce. See the `LICENSE` file for details.
