FROM php:8.2-apache

# Apache mod_rewrite enable karein (future routes/clean URLs ke liye useful)
RUN a2enmod rewrite

# Working directory set karein
WORKDIR /var/www/html

# App files copy karein
COPY index.php /var/www/html/index.php

# Agar students.json pehle se mojood hai to copy karein, warna empty file bana kar permissions dein
RUN touch /var/www/html/students.json \
    && chown -R www-data:www-data /var/www/html \
    && chmod 775 /var/www/html \
    && chmod 664 /var/www/html/students.json

EXPOSE 80
