# GrocerEase v1 (legacy, 2023 team project)

> **⚠️ Legacy code with known security flaws. Do not deploy.**
> This is the original GrocerEase website, built in 2023 as a student team project while we were learning web development. It contains vulnerabilities that were later audited and fixed in a full rewrite:
> **➡️ GrocerEase v2 (Laravel 13, security-hardened): https://github.com/Rabin-Mishra/grocerease-v2**

## What this is

A grocery e-commerce website written in procedural PHP with a MySQL database. Users can browse products by category and brand, search, add items to a cart and register or log in. Admins can add, edit and delete products from an admin area.

- **Front end:** HTML, CSS, JavaScript, Bootstrap
- **Back end:** PHP (procedural, `mysqli`)
- **Database:** MySQL (schema and sample data in `grocerease (2).sql`)
- **Period:** May 2023 – January 2025

## Known security issues (fixed in v2)

This code is kept for reference and to show where the v2 security work started. It is **not** safe to run on the internet.

| Issue | Where | Fixed in v2 by |
|---|---|---|
| **SQL injection**: user input placed directly into SQL strings | product, search, cart and admin pages | Eloquent ORM and parameterised queries |
| **Broken access control**: admin pages reachable without an authorisation check | `admin_area/` | Authentication + role middleware; credentials never exposed |
| **IP-based shopping cart**: carts tied to the client IP address, so users behind one router share a cart | `cart.php`, `functions/` | Session- and user-scoped carts |
| **Hard-coded database credentials** (`root`, empty password) | `includes/connect.php` | Configuration from environment variables |
| **No payment verification** | n/a | Fail-closed eSewa and Khalti verification: HMAC signature, gateway status lookup, amount and order-ownership checks |

v2 also adds row-locked checkout and an automated security test suite; see the v2 README.

## Repository structure

```
GrocerEase-Website/
├── index.php, display_all.php, product_details.php, search_product.php, cart.php
├── admin_area/      # admin login, registration and product management
├── users_area/      # user registration, login and profile pages
├── functions/       # shared PHP functions (products, cart)
├── includes/        # database connection (connect.php)
├── image/, Icons/   # images and icons
└── style.css
grocerease (2).sql   # MySQL schema and sample data
```

## Running it locally (for study only)

1. Install a local PHP + MySQL stack such as XAMPP.
2. Import `grocerease (2).sql` into MySQL (e.g. with phpMyAdmin) as a database named `grocerease`.
3. Copy `GrocerEase-Website/` into your web root and open `http://localhost/GrocerEase-Website/`.

Run it only on your own machine, never on a public server.

## Team

Built in 2023 by a student team at Cosmos College of Management and Technology (Pokhara University):
**Rabin Mishra** ([@Rabin-Mishra](https://github.com/Rabin-Mishra)), **Aayush Karki** ([@karkiayush](https://github.com/karkiayush)), [@nib792](https://github.com/nib792), [@paggu7](https://github.com/paggu7) and [@praagya](https://github.com/praagya).

The v2 rewrite and its security work were done independently by Rabin Mishra in 2026.

## Contact

Rabin Mishra · rabin@rabinmishra.com.np · [rabinmishra.com.np](https://rabinmishra.com.np)
