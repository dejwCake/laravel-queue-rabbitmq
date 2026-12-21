# The PHP version is a build arg so CI can run the suite across the versions the
# package supports. Keep the default in sync with docker-compose.yml.
ARG PHP_VERSION=8.6

FROM php:${PHP_VERSION}-cli

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    zip \
    unzip \
    && rm -rf /var/lib/apt/lists/*

# Install PHP extensions
RUN docker-php-ext-install sockets pcntl

# The PHP 8.6+ images no longer bundle mbstring, which PHPUnit requires
RUN if ! php -m | grep -qix mbstring; then \
        apt-get update && apt-get install -y libonig-dev \
        && docker-php-ext-install mbstring \
        && rm -rf /var/lib/apt/lists/*; \
    fi

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /app
