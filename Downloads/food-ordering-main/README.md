# Food Express — PHP/MySQL Food Ordering Website

Short PHP/MySQL food ordering demo application.

## Overview

This repository contains a simple food ordering website built with plain PHP and MySQL. It includes customer-facing pages (menu, cart, checkout), user auth, and an admin dashboard to manage food items, restaurants and orders.

## Features

- Browse restaurants and menu items
- Add items to cart and checkout
- Simple login/register and profile pages
- Admin dashboard for managing foods, restaurants, and orders

## Requirements

- PHP 7.4+ with mysqli support
- MySQL / MariaDB
- A web server (Apache/IIS) or PHP built-in server

## Quick Setup

1. Copy the project to your web server document root or open a terminal in the project folder.
2. Create the database and import the schema:

   - Import `database/food_express_database.sql` into MySQL (e.g., using phpMyAdmin or the mysql CLI).

3. Configure database connection:

   - Edit `db.php` and set your database host, username, password and database name.

4. Ensure the `images/restaurants/` folder exists and is writable if you upload images.

5. Run locally with PHP built-in server (for quick testing):

   ```powershell
   php -S localhost:8000
   ```

   Then open http://localhost:8000 in your browser.

## Admin

Admin pages are available under:

- `admin_login.php` — admin login
- `admin.php` — admin dashboard
- `admin_manage_food.php`, `admin-add-restaurant.php`, `admin_orders.php` — admin management pages

There is no guaranteed default admin account in the repository; create one by inserting a record into the admin/user table in the database, or implement an admin registration flow.

## Important Files

- `index.php` — main landing/menu page
- `cart.php` — shopping cart
- `checkout.php` — checkout flow
- `db.php` — database connection settings (update with your credentials)
- `register.php`, `login.php`, `logout.php`, `profile.php` — auth and user pages
- `admin_*.php` — admin pages
- `database/food_express_database.sql` — DB schema and initial data
- `images/restaurants/` — restaurant images

## Troubleshooting

- If you see DB connection errors, verify credentials in `db.php` and ensure MySQL is running.
- Check file permissions for the `images/` folder when uploading images.

## Next steps / Improvements

- Add input validation and prepared statements to harden against SQL injection.
- Add CSRF protection on forms.
- Improve file upload handling and image validation.

---

If you want, I can: import the SQL automatically, set up a sample admin user, or run a quick local server test. Which would you like next?
