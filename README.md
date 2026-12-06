# Martplace — Marketplace Catalog Platform

A web-based marketplace catalog where sellers register, get verified, and publish products, while visitors browse, search, and leave ratings and reviews. It is a browse-and-review platform with no checkout or payment flow.

> Team project at Universitas Diponegoro. This repository is a fork of [akmalscript/martplace](https://github.com/akmalscript/martplace).

## Features
- **Seller onboarding and verification** by admins, with credentials sent to approved sellers by email
- **Product management**: categories, variants, and multiple images per product
- **Public catalog**: search, product detail pages, ratings and reviews
- **Indonesian regional data** for seller addresses
- **Admin and seller dashboards** with analytics and visitor logs
- **PDF reports** for admins and sellers (DomPDF)

## Tech stack
PHP 8.2 · Laravel 12 · Laravel Breeze · Blade · Tailwind CSS · MySQL · DomPDF

Database schema: see [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md).

## Running locally
```bash
composer install
npm install && npm run build
# create .env (no .env.example is included) and set the DB_* values
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

## Team
Bagus Athallah, Akmal (akmalscript), Alannuril, Alif Wibowo, and Agathan ([@khairys](https://github.com/khairys)).
