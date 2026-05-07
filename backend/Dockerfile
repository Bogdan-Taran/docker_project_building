FROM php:8.2-fpm-alpine AS base

RUN apk add --no-cache libpng-dev libpq-dev zip unzip git
RUN docker-php-ext-install pdo pdo_pgsql gd

WORKDIR /var/www

FROM base AS dev

COPY --from=composer:2.7 /usr/bin/composer /usr/bin/composer

FROM base AS prod
COPY --from=composer:2.7 /usr/bin/composer /usr/bin/composer
COPY . .
RUN composer install --no-dev --optimize-autoloader