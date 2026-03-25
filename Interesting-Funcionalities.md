Below are the 4 extra features implemented in the project, along with the exact files and line numbers where each implementation begins.

---

### 1. Product Filtering with Multiple Filters

Allows searching products by name, price range, and minimum rating.

| File | Line | Description |
|------|------|-------------|
| `app/Http/Controllers/ProductController.php` | 16 | `index()` method with all filtering logic |
| `app/Http/Requests/SearchProductsRequest.php` | 25 | Validation rules for the filters |
| `resources/views/product/index.blade.php` | 93 | Filter form in the view |
| `routes/web.php` | 14 | GET `/products` route |

**Available filters:**
- Search by product name and description
- Minimum and maximum price
- Minimum rating (1-5 stars)

**Evidence:**

<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/ab0d4efd-fd55-46d2-b17d-b6d2ad8584fa" />


---

### 2. Favorite Products

Allows adding products as favorites (stored in session) and displaying them at the top of the product listing.

| File | Line | Description |
|------|------|-------------|
| `app/Http/Controllers/FavoriteController.php` | 15 | `add()` method to add to favorites |
| `app/Http/Controllers/FavoriteController.php` | 27 | `remove()` method to remove from favorites |
| `app/Http/Controllers/ProductController.php` | 59 | Sorting logic that places favorites first |
| `resources/views/product/index.blade.php` | 179 | Favorite toggle button on product cards |
| `routes/web.php` | 38 | POST routes for adding/removing favorites |

**Evidence:**

<img width="1919" height="1029" alt="image" src="https://github.com/user-attachments/assets/c46c2d5e-9f1d-4f5b-801c-d626a8dab4ce" />

---

### 3. Top 3 Most Purchased Products

Displays the 3 best-selling products based on item quantities from non-cancelled orders.

| File | Line | Description |
|------|------|-------------|
| `app/Models/Product.php` | 99 | `getMostPurchased()` static method with the query |
| `app/Http/Controllers/HomeController.php` | 20 | Method call for the home page |
| `app/Http/Controllers/ProductController.php` | 77 | Method call for the products page |
| `resources/views/home/index.blade.php` | 84 | "Top Sellers" section in the home view |
| `resources/views/product/index.blade.php` | 16 | Most purchased products at the top of the view |

**Evidence:**

<img width="1919" height="1026" alt="image" src="https://github.com/user-attachments/assets/7d606b96-f896-4caa-9abf-1044f3666b3f" />


---

### 4. Discount Codes at Checkout

Allows applying a discount code when purchasing. Codes are validated in a case-insensitive manner.

| File | Line | Description |
|------|------|-------------|
| `app/Http/Controllers/CartController.php` | 22 | `DISCOUNT_CODES` constant with valid codes |
| `app/Http/Controllers/CartController.php` | 88 | `applyDiscount()` method to apply the code |
| `app/Http/Controllers/CartController.php` | 112 | `removeDiscount()` method to remove the discount |
| `app/Http/Requests/ApplyDiscountRequest.php` | 27 | Discount code validation |
| `resources/views/cart/index.blade.php` | 74 | Discount form and badge in the cart view |
| `routes/web.php` | 21 | POST routes for applying/removing discount |

**Available codes:**

| Code | Discount |
|------|----------|
| `DanielCOrrea` | 20% |
| `SoftwareArchitecture` | 10% |
| `SecretCode` | 30% |
| `QueCochinadaDeCodigo` | 100% (free) |

**Evidence:**

<img width="1919" height="1027" alt="image" src="https://github.com/user-attachments/assets/b3f7ef97-1e1e-4c97-8f22-e00c2b98ee14" />
