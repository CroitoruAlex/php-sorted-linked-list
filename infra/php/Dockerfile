FROM php:8.3-cli

RUN apt-get update && apt-get install -y \
    unzip git curl zip libzip-dev libpng-dev libonig-dev libxml2-dev \
    && docker-php-ext-install zip pdo_mysql mbstring bcmath gd

RUN pecl install xdebug \
    && docker-php-ext-enable xdebug

COPY --from=composer:2.7 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/laravel

RUN mkdir -p storage bootstrap/cache && chmod -R 777 storage bootstrap/cache

EXPOSE 8000

CMD sh -c "\
  if [ ! -f artisan ]; then \
    echo 'Creating Laravel project...'; \
    composer create-project laravel/laravel . '^12.0'; \
  fi && \
  composer install && \
  if ! composer show | grep phpstan/phpstan > /dev/null; then \
    echo 'Installing dev tools...'; \
    composer require --dev phpunit/phpunit phpstan/phpstan squizlabs/php_codesniffer; \
  fi && \
  php artisan serve --host=0.0.0.0 --port=8000"
