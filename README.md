# Laravel SEO Publishing Platform (`blog`)

Production-ready, SEO-oriented publishing platform and content CMS built with **PHP 8.2+**, **Laravel 12**, and **Filament 5**.

## Features

- **Content Management (`Posts`, `Categories`, `Tags`, `Authors`, `StatusHistory`):** Full editorial workflow in Filament 5 with custom widgets, publication status tracking, and runtime settings.
- **Technical SEO Out of the Box:**
  - Automated `sitemap.xml` generation (`php artisan sitemap:generate`).
  - Dynamic `robots.txt` and RSS feed (`/feed`).
  - Built-in **IndexNow** key verification endpoint for instant search engine indexing.
- **Web Push Notifications:** Firebase Cloud Messaging integration with frontend config endpoint (`/firebase-config`) and REST API (`/api/push-subscriptions`) for managing browser push subscriptions.
- **Analytics & AI Content Templates:** Built-in visit tracking (`Visit` model) and reusable prompt templates (`BasePrompt`) for editorial workflows.
- **Observability:** Integrated **Laravel Telescope** and **Opcodes Log Viewer** for debugging and production inspection.

## Tech Stack

- **Backend:** PHP 8.2+, Laravel 12, Filament 5
- **Observability:** Laravel Telescope, `opcodesio/log-viewer`
- **Tooling:** Laravel Pint, PHPUnit 11, Vite

## Quick Start

```bash
git clone https://github.com/alexlimon404/blog.git
cd blog
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan app:install
npm install && npm run build
php artisan serve
```

## Production Deployment

```bash
./deploy.sh
```

Runs `git pull`, `composer install --no-dev --optimize-autoloader`, migrations, `app:install`, config/event/route/filament cache warming, and `sitemap:generate`.

## License

MIT
