# AGENTS.md — Laravel RealWorld Example App

## Stack
- **Laravel 5.5**, PHP >=7.0, MySQL, JWT auth (tymon/jwt-auth 1.0.0-rc.4.1), laravel-cors

## Setup
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret        # uses `jwt:secret`, NOT `jwt:generate`
# configure DB in .env first
php artisan migrate
php artisan db:seed
php artisan serve
```

## Commands
| Action | Command |
|--------|---------|
| Tests | `vendor/bin/phpunit` or simply `phpunit` |
| Single test | `phpunit --filter testMethodName tests/Feature/Api/SomeTest.php` |
| Migrate + seed fresh | `php artisan migrate:refresh --seed` |
| Dev server | `php artisan serve` (API at `http://localhost:8000/api`) |

## API Key details
- Auth header: `Authorization: Token {JWT}` (scheme is "Token", not "Bearer")
- Request headers: `Content-Type: application/json`, `X-Requested-With: XMLHttpRequest`
- CORS allows origins from `CORS_ALLOWED_ORIGINS` env var (default: `http://localhost:3000,http://localhost:4200`)

## Architecture
- **API routes** in `routes/api.php` (namespaced under `Api`)
- **Controllers** in `app/Http/Controllers/Api/`
- **Models** in `app/` (Article, Comment, Tag, User)
- **Domain logic** in `app/RealWorld/` (Favorite, Filters, Follow, Paginate, Slug, Transformers)
- **Tests** in `tests/Feature/Api/` (14 test files, one per feature)
- **DB** requires MySQL; test DB name is `realworld_test` (set in `phpunit.xml`)
- **Auth** uses `tymon/jwt-auth`; middleware in `app/Http/Middleware/`

## Tests
- Feature tests need a running MySQL database; test env uses `DB_DATABASE=realworld_test` with `array` cache/session drivers
- No test seeding is automatic — tests create their own data via factories
- CI (`.travis.yml`) creates the database before running tests

## Style / conventions
- PSR-4: `App\` → `app/`, `Tests\` → `tests/`
- `app/Helpers/Helper.php` is auto-loaded via `composer.json` files autoload
- No frontend build step needed for API work (frontend is Vue via laravel-mix, irrelevant for API-only changes)