# Casa Andina (Hogar)

Tienda estática de demostración para el proyecto [E-Commerce Aggregator](https://github.com/NiltonGarnica/ecommerce-aggregator). Se publica con GitHub Pages y el ETL en Go la lee con Lightpanda.

## Catálogo en el DOM

Cada producto es un `<article class="product">` con:

| Dato | Dónde está |
| --- | --- |
| SKU | atributo `data-sku` |
| Referencia común entre tiendas | atributo `data-ref` |
| Nombre | `.product-name` |
| Categoría | `.product-category` |
| Precio | `.product-price` (formato de esta tienda: `1250.50 BOB`) |
| Stock | `.product-stock` (formato de esta tienda: `5 unidades disponibles` / `Sin stock`) |
| Descripción | `.product-description` |

Productos: 8.
