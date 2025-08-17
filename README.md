# Docker Setup for Laravel App with Octane

This guide provides step-by-step instructions for dockerizing your Laravel application with Laravel Octane for production deployment.

## Prerequisites

- Docker and Docker Compose installed
- Laravel application ready for production

## Step 1: Install Laravel Octane

```bash
composer require laravel/octane
```

Publish the Octane configuration:
```bash
php artisan octane:install
```

## Step 2: Copy Docker Configuration

Copy the entire `docker/` folder to your current project root:

```bash
cp -r /path/to/dockerize-laravel-app/docker/ ./
```

## Step 3: Copy Configuration Files

Copy the following files to your project root:

```bash
cp /path/to/dockerize-laravel-app/.dockerignore ./
cp /path/to/dockerize-laravel-app/.gitignore ./
cp /path/to/dockerize-laravel-app/docker-compose.yml ./
```

## Step 4: Setup Production Environment

Create a production environment file:

```bash
cp .env .env.production
```

Edit `.env.production` with production-specific values:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_HOST=mysql
DB_DATABASE=your_production_db
DB_USERNAME=your_production_user
DB_PASSWORD=your_production_password

CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

REDIS_HOST=redis
REDIS_PASSWORD=null
REDIS_PORT=6379

OCTANE_SERVER=swoole
OCTANE_MAX_REQUESTS=1000
```

## Step 5: Configure Docker Compose

Ensure your `docker-compose.yml` includes:

- PHP 8.2+ with Swoole extension
- MySQL/MariaDB
- Redis
- Nginx (optional, for reverse proxy)
- Proper volume mounts for Laravel storage and logs

## Step 6: Build and Run

```bash
docker-compose build
docker-compose up -d
```

## Step 7: Install Dependencies and Setup

```bash
docker-compose exec app composer install --no-dev --optimize-autoloader
docker-compose exec app php artisan key:generate
docker-compose exec app php artisan config:cache
docker-compose exec app php artisan route:cache
docker-compose exec app php artisan view:cache
docker-compose exec app php artisan migrate --force
```

## Step 8: Start Octane Server

```bash
docker-compose exec app php artisan octane:start --server=swoole --host=0.0.0.0 --port=8000
```

## Step 9: Setup Supervisor (Optional)

For production, configure supervisor to keep Octane running:

Note: When deploying on Render, supervisor configuration is handled through the platform's process management.

## Step 10: Verify Deployment

Check if your application is running:
```bash
curl http://localhost:8000
```

## Production Considerations

- Set up SSL/TLS certificates
- Configure proper firewall rules
- Set up monitoring and logging
- Configure backup strategies
- Use environment-specific configurations

## Troubleshooting

- Check Docker logs: `docker-compose logs app`
- Verify Octane status: `docker-compose exec app php artisan octane:status`
- Check Swoole extension: `docker-compose exec app php -m | grep swoole`

## Performance Optimization

- Enable OPcache in PHP
- Use Redis for caching and sessions
- Configure proper worker processes
- Monitor memory usage and adjust accordingly
