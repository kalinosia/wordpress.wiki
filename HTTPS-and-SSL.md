[Guide page](https://www.wpbeginner.com/wp-tutorials/how-to-add-ssl-and-https-in-wordpress/)


1. General Settings in WordPress 
* WordPress Address (URL) `https://www.sitename.com`
* Site Address (URL) `https://www.sitename.com`


2. Files on server 


*   In `.htaccess` file:


```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</IfModule>
```

* In your `wp-config.php` file: 

```
define('FORCE_SSL_ADMIN', true);
```

3. Replace URL in wordpress 
Example in Elementory replace 


# On server

https://seohost.pl/pomoc/jak-zainstalowac-certyfikat-ssl-w-directadmin