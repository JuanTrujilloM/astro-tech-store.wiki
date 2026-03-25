Below are descriptions of the four additional features implemented in the project, along with the exact files and lines where each implementation begins.

---

### 1. Product Filtering with Different Filters

Allows you to search for products by name, price range, and minimum rating.

| File | Line | Description |

|---------|-------|-------------|

`application/Http/Controllers/ProductController.php` | 16 | `index()` method with all the filtering logic |

`app/Http/Requests/SearchProductsRequest.php` | 25 | Filter validation rules |

`resources/views/product/index.blade.php` | 93 | Filter form in the view |

`routes/web.php` | 14 | GET route `/products` |

**Available Filters:**
- Search by product name and description
- Minimum and maximum price
- Minimum rating (1-5 stars)

---

### 2. Favorite Products

Allows you to add products as favorites (stored in session) and display them at the top of the product list.

| File | Line | Description |

|---------|-------|-------------|

`app/Http/Controllers/FavoriteController.php` | 15 | `add()` method to add to favorites |

`app/Http/Controllers/FavoriteController.php` | 27 | `remove()` method to remove favorites |

`application/Http/Controllers/ProductController.php` | 59 | Sort that places favorites at the top |

`resources/views/product/index.blade.php` | 179 | Toggle button for favorites on product cards |
| `routes/web.php` | 38 | POST routes to add/remove favorites |

---

### 3. Top 3 Most Purchased Products

Displays the 3 best-selling products based on the number of items in orders that were not canceled.

| File | Line | Description |

|---------|-------|-------------|

`application/Models/Product.php` | 99 | Static method `getMostPurchased()` with the query |

`app/Http/Controllers/HomeController.php` | 20 | Method call for the homepage |

`application/Http/Controllers/ProductController.php` | 77 | Method call for the product page |

`resources/views/home/index.blade.php` | 84 | "Top Sellers" section in the homeview |

`resources/views/product/index.blade.php` | 16 | Most Purchased Products Carousel |

---

### 4. Discount Codes at Checkout

Allows you to apply a discount code at checkout. Codes are case-insensitive.

| File | Line | Description |

|---------|-------|-------------|

`app/Http/Controllers/CartController.php` | 22 | Constant `DISCOUNT_CODES` with valid codes |

`app/Http/Controllers/CartController.php` | 88 | Method `applyDiscount()` to apply the code |

`app/Http/Controllers/CartController.php` | 112 | Method `removeDiscount()` to remove the discount |

`application/Http/Requests/ApplyDiscountRequest.php` | 27 | Discount code validation |

`resources/views/cart/index.blade.php` | 74 | Discount form and badge in the cart view |

`routes/web.php` | 21 | POST routes to apply/remove discount |

**Available codes:**

| Code | discount |

|--------|-----------|

`DanielCOrrea` | 20% |

`Software Architecture` | 10% |

`Secret Code` | 30% |

`WhatCossyCode` | 100% (free) |