# Nginx Setup for FileRise

This guide covers how to configure Nginx for running FileRise on your server. You can use Nginx either as a standalone web server with PHP-FPM or as a reverse proxy in front of Apache. The configuration examples below assume you are running PHP-FPM.

---

## Prerequisites

- **Nginx installed:** Make sure you have Nginx installed on your system.
- **PHP-FPM installed:** FileRise requires PHP 8.1+ and PHP-FPM to execute PHP files.
- **FileRise installed:** Ensure FileRise is deployed on your server (e.g., in `/var/www/FileRise`).

---

## Basic Nginx Configuration

Below is a sample Nginx server block configuration for serving FileRise. Adjust paths and settings as needed:

```nginx
server {
    listen 80;
    server_name yourdomain.com;  # Replace with your domain or IP

    root /var/www/FileRise;      # Path to your FileRise installation
    index index.html;

    # Main location block to handle routing
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP-FPM configuration: process .php files
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;  # Adjust if needed
        fastcgi_index index.php;
    }

    # Deny access to sensitive files and directories
    location ~* /(users\.txt|\.htaccess|\.git|metadata) {
        deny all;
    }

    # Disable directory listings for the uploads folder
    location /uploads/ {
        autoindex off;
        # Optionally, deny direct access if desired:
        # deny all;
    }

    location ~ ^/(api\.html|openapi\.json)$ {
        auth_request /api/auth/auth.php;   # or session-check endpoint
        try_files $uri =404;
    }

    # block dot-files (including .htaccess) from being served
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    # Optional: Cache static files for performance
    location ~* \.(jpg|jpeg|png|gif|css|js|ico)$ {
        expires 30d;
        access_log off;
    }
}