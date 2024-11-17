# How to Add New PHP Versions to Docker Setup

This guide explains how to add additional PHP versions to the existing Docker setup.

## Step 1: Create New Dockerfile

Create a new Dockerfile in the `docker` directory. Replace `XX` with your desired PHP version (e.g., 81 for PHP 8.1):

```dockerfile
# docker/phpXX.Dockerfile
FROM php:X.X-fpm

# Install dependencies
RUN apt-get update && apt-get install -y \
    libzip-dev \
    zip \
    unzip \
    git \
    curl

# Install PHP extensions
RUN docker-php-ext-install pdo pdo_mysql zip mysqli

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Set working directory
WORKDIR /var/www/html

# Add user for application
RUN groupadd -g 1000 www
RUN useradd -u 1000 -ms /bin/bash -g www www

# Change current user to www
USER www
```

## Step 2: Update docker-compose.yml

Add the new PHP service to `docker-compose.yml`:

```yaml
# PHP X.X Service
phpXX:
  build:
    context: .
    dockerfile: docker/phpXX.Dockerfile
  volumes:
    - ./www:/var/www/html
    - ./config/phpXX/php.ini:/usr/local/etc/php/php.ini
  networks:
    - app-network
```

Don't forget to add the new service to Apache's dependencies:
```yaml
apache:
  depends_on:
    - php74
    - php82
    - phpXX  # Add your new PHP version here
```

## Step 3: Create Configuration Directory

Create a new directory for PHP configuration:
```bash
mkdir -p config/phpXX
```

## Step 4: Update Apache Virtual Host Configuration

Add the new PHP version to `config/apache/vhost.conf`:

```apache
# PHP version based on URL
ProxyPassMatch ^/phpXX/(.*\.php(/.*)?)$ fcgi://phpXX:9000/var/www/html/$1
```

Add this line in both the HTTP (80) and HTTPS (443) VirtualHost sections.

## Step 5: Create Test File

Create a test file to verify the new PHP version:
```bash
mkdir -p www/phpXX
echo "<?php phpinfo(); ?>" > www/phpXX/info.php
```

## Step 6: Rebuild and Test

```bash
# Rebuild containers
docker-compose down
docker-compose build --no-cache
docker-compose up -d

# Test new PHP version
curl http://localhost/phpXX/info.php
```

## Accessing Different PHP Versions

After setup, you can access different PHP versions using URL paths:
- Default (PHP 7.4): `https://localhost/file.php`
- New version: `https://localhost/phpXX/file.php`

## Changing Default PHP Version

To change the default PHP version, modify the main ProxyPassMatch directive in `config/apache/vhost.conf`:

```apache
# Change this line in both VirtualHost blocks
ProxyPassMatch ^/(.*\.php(/.*)?)$ fcgi://phpXX:9000/var/www/html/$1
```

## Common Issues and Solutions

### 1. Container Won't Start
Check logs for specific errors:
```bash
docker-compose logs phpXX
```

### 2. PHP Extensions Missing
Add required extensions to the Dockerfile:
```dockerfile
RUN docker-php-ext-install extension_name
```

### 3. Permission Issues
Ensure the www-data user has correct permissions:
```bash
chown -R www-data:www-data www/
```

## Adding Custom PHP Extensions

To add custom PHP extensions, modify the Dockerfile:

```dockerfile
# Example: Adding GD extension
RUN apt-get install -y \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd
```

## PHP Version Support

Make sure to check the official PHP Docker images for supported versions:
https://hub.docker.com/_/php

## Need More Help?

If you encounter any issues:
1. Check container logs: `docker-compose logs`
2. Verify PHP version availability in Docker Hub
3. Open a new issue with specific error messages

---
📝 Note: Replace `XX` and `X.X` with your desired PHP version numbers throughout this guide.