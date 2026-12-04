<div align="center">

# Sozvin — Women's Lingerie & Clothing Store

**A modern online storefront with collections, product galleries, video showcases, a shopping cart and an admin panel for the Sozvin fashion brand.**

![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/design-mobile--first-ff6b9d?style=flat-square)

</div>

---

## Overview

Sozvin's site presents the brand's collections with an elegant, mobile-first design. Customers browse collections, view products with multiple images, watch product videos and add items to their cart. The owner manages everything — collections, products, images and videos — from a private admin panel.

## Features

**Storefront**
- Hero section, collections and featured products
- Collection pages loaded dynamically (AJAX API)
- Product detail pages with multi-image galleries
- Shopping cart
- Product video page
- Elegant typography, smooth scroll animations and mobile menu

**Admin panel** (`/admin`)
- Secure login
- Create and edit collections
- Add and edit products with multiple images
- Upload and manage product videos
- Dashboard overview

## Tech stack

| Layer | Technology |
|-------|------------|
| Backend | PHP (PDO) |
| Database | MySQL / MariaDB |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Hosting | Apache shared hosting (Hostinger) |

## Getting started

```bash
git clone https://github.com/BreenAhmed/sozvin-women-clothing-store-website.git
cd sozvin-women-clothing-store-website
```

1. Create a database and import the structure:
   ```bash
   mysql -u USER -p DATABASE < database/schema.sql
   ```
2. Create your local credentials file (it is git-ignored):
   ```bash
   cp config/secrets.example.php config/secrets.php
   ```
3. Make `uploads/` writable and serve the folder with Apache + PHP.

Further guides are in [`docs/`](docs/) — admin setup, deployment, multiple images and video features.

## Project structure

```
├── admin/            Admin panel (collections, products, videos)
├── api/              AJAX endpoints
├── collections/      Collection display
├── config/           App + database configuration
├── database/         schema.sql
├── docs/             Setup and feature guides
├── uploads/          Product images and videos
├── index.php · product-detail.php · videos.php
├── styles.css · script.js
```

## Security

Credentials are never committed — they live in `config/secrets.php` (or environment variables).

---

<div align="center">
Built by <a href="https://github.com/BreenAhmed">Breen</a> · <a href="https://www.brezzo.co">Brezzo</a>
</div>
