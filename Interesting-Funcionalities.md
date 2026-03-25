A continuación se describen las 4 funcionalidades extra implementadas en el proyecto, junto con los archivos y líneas exactas donde comienza cada implementación.

---

### 1. Filtrado de productos con diferentes filtros

Permite buscar productos por nombre, rango de precios y valoración mínima.

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `app/Http/Controllers/ProductController.php` | 16 | Método `index()` con toda la lógica de filtrado |
| `app/Http/Requests/SearchProductsRequest.php` | 25 | Reglas de validación de los filtros |
| `resources/views/product/index.blade.php` | 93 | Formulario de filtros en la vista |
| `routes/web.php` | 14 | Ruta GET `/products` |

**Filtros disponibles:**
- Búsqueda por nombre y descripción del producto
- Precio mínimo y máximo
- Valoración mínima (1-5 estrellas)

---

### 2. Productos favoritos

Permite añadir productos como favoritos (almacenados en sesión) y mostrarlos al inicio del listado de productos.

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `app/Http/Controllers/FavoriteController.php` | 15 | Método `add()` para añadir a favoritos |
| `app/Http/Controllers/FavoriteController.php` | 27 | Método `remove()` para eliminar de favoritos |
| `app/Http/Controllers/ProductController.php` | 59 | Ordenamiento que coloca favoritos al inicio |
| `resources/views/product/index.blade.php` | 179 | Botón toggle de favoritos en las tarjetas de producto |
| `routes/web.php` | 38 | Rutas POST para añadir/eliminar favoritos |

---

### 3. Top 3 de productos más comprados

Muestra los 3 productos más vendidos basándose en la cantidad de items en órdenes no canceladas.

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `app/Models/Product.php` | 99 | Método estático `getMostPurchased()` con la consulta |
| `app/Http/Controllers/HomeController.php` | 20 | Llamada al método para la página de inicio |
| `app/Http/Controllers/ProductController.php` | 77 | Llamada al método para la página de productos |
| `resources/views/home/index.blade.php` | 84 | Sección "Top Sellers" en la vista de inicio |
| `resources/views/product/index.blade.php` | 16 | Carrusel de productos más comprados |

---

### 4. Códigos de descuento en la compra

Permite aplicar un código de descuento al momento de comprar. Los códigos se validan de forma case-insensitive.

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `app/Http/Controllers/CartController.php` | 22 | Constante `DISCOUNT_CODES` con los códigos válidos |
| `app/Http/Controllers/CartController.php` | 88 | Método `applyDiscount()` para aplicar el código |
| `app/Http/Controllers/CartController.php` | 112 | Método `removeDiscount()` para eliminar el descuento |
| `app/Http/Requests/ApplyDiscountRequest.php` | 27 | Validación del código de descuento |
| `resources/views/cart/index.blade.php` | 74 | Formulario y badge de descuento en la vista del carrito |
| `routes/web.php` | 21 | Rutas POST para aplicar/eliminar descuento |

**Códigos disponibles:**

| Código | Descuento |
|--------|-----------|
| `DanielCOrrea` | 20% |
| `SoftwareArchitecture` | 10% |
| `SecretCode` | 30% |
| `QueCochinadaDeCodigo` | 100% (gratis) |
