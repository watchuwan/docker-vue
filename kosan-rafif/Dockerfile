# Menggunakan image dasar PHP dengan PHP-FPM
FROM php:8.3-fpm-alpine

# Menginstal ekstensi PHP yang dibutuhkan Laravel dan utilitas sistem
RUN apk add --no-cache \
    git \
    curl \
    libzip-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    freetype-dev \
    icu-dev \
    postgresql-dev \
    unzip \
    nodejs \
    npm

# Menginstal ekstensi PHP
RUN docker-php-ext-install pdo pdo_pgsql zip exif pcntl

# Menginstal ekstensi GD
RUN docker-php-ext-configure gd --with-jpeg --with-freetype && docker-php-ext-install -j$(nproc) gd

# Menginstal Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Menambahkan direktori vendor global ke PATH
ENV PATH="/root/.composer/vendor/bin:${PATH}"

# Mengatur working directory
WORKDIR /var/www/html

# Perintah default saat kontainer berjalan
CMD ["php-fpm"]