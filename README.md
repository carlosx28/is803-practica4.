# IS-803 · Práctica 4: integración continua con GitHub Actions

API Laravel con `GET /api/health`. El flujo `.github/workflows/ci.yml` se ejecuta en cada `push` y `pull_request`.

    composer install
    cp .env.example .env
    php artisan key:generate
    php artisan test
