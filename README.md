# Fashionista – Fashion E-commerce

A fashion store built with **Laravel 11** (June 2024). It has a storefront with brand and category filters, product pages, a session cart, user accounts and an admin area.

![Home page](docs/images/home.jpg)

<table>
  <tr>
    <td width="50%"><img src="docs/images/shop.jpg" alt="Shop with filters"></td>
    <td width="50%"><img src="docs/images/product.jpg" alt="Product detail"></td>
  </tr>
  <tr>
    <td><b>Shop</b>: filter by brand and category, sort by date or price, paginate.</td>
    <td><b>Product</b>: gallery, size and quantity, add to cart.</td>
  </tr>
</table>

Screenshots use the demo data from the database seeder (6 brands, 6 categories, 24 products).

## Features

- Home page: banner, new arrivals, categories, top deals
- Shop page with brand and category filters, sorting and pagination
- Product detail page by slug
- Cart (add, update quantity, remove, clear) using `hardevine/shoppingcart`
- Register and login (`laravel/ui`), "My account" page
- Admin dashboard protected by an `auth.admin` middleware

## Stack

Laravel 11 · PHP 8.2 · MySQL · Blade · Bootstrap

## Run locally

```bash
composer install
cp .env.example .env         # set DB_CONNECTION=mysql and DB_DATABASE, DB_USERNAME, DB_PASSWORD
php artisan key:generate
php artisan migrate --seed   # creates tables and demo brands, categories, products
php artisan serve            # http://localhost:8000
```

To open `/admin`, set `utype` to `ADM` for a registered user in the `users` table.

## Layout

```
app/Http/Controllers/   AppController (home), ShopController, CartController, UserController, AdminController
app/Models/             Brand, Category, Product, User
database/               migrations, factories, seeder
resources/views/        layouts, home, shop, details, cart, auth, admin, users
public/assets/          theme CSS, JS, fonts, product images
```
