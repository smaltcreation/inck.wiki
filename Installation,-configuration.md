La configuration suivante vous permet d'acceder au projet via les adresse suivantes : **inck.dev** et **inck.prod**.

### Étape 1

Créez un fichier __/etc/apache2/sites-available/inck.conf__ :

    <VirtualHost *:80>
        ServerName inck.dev
        ServerAlias www.inck.dev

        ServerAdmin admin@localhost
        DocumentRoot /var/www/inck/web

        <Directory /var/www/inck/web>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride None
            Order allow,deny
            allow from all
            <IfModule mod_rewrite.c>
                RewriteEngine On
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteRule ^(.*)$ /app_dev.php [QSA,L]
            </IfModule>
        </Directory>

        LogLevel warn
        ErrorLog ${APACHE_LOG_DIR}/error-inck.dev.log
        CustomLog ${APACHE_LOG_DIR}/access-inck.dev.log combined
    </VirtualHost>

    <VirtualHost *:80>
        ServerName inck.prod
        ServerAlias www.inck.prod

        ServerAdmin admin@localhost
        DocumentRoot /var/www/inck/web

        <Directory /var/www/inck/web>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride None
            Order allow,deny
            allow from all
            <IfModule mod_rewrite.c>
                RewriteEngine On
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteRule ^(.*)$ /app.php [QSA,L]
            </IfModule>
        </Directory>

        LogLevel warn
        ErrorLog ${APACHE_LOG_DIR}/error-inck.prod.log
        CustomLog ${APACHE_LOG_DIR}/access-inck.prod.log combined
    </VirtualHost>

Adaptez le chemins vers Inck si vous avez placé le projet dans un autre dossier.

### Étape 2

Activez ce fichier de configuration :

    a2ensite inck
    service apache2 reload

### Étape 3

Redirigez les noms de domaine vers votre machine. Dans le fichier __/etc/hosts__, ajoutez ces lignes :

    127.0.0.1	inck.dev
    127.0.0.1	inck.prod

### En cas de problèmes

- Activer le mod_rewrite : `sudo a2enmod rewrite`
- Désactiver la conf par défaut d'apache : `sudo rm /etc/apache2/sites-enabled/000-default`
- Pensez à utiliser `sudo` et non `sudo su`
- Contactez [Wassim Dhif](wassimdhif@gmail.com)