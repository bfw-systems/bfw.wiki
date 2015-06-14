Note : Ceci à été testé uniquement sous Apache 2.2. Aucun test n'a été fait sous Apache 2.4

Le minimum à savoir est que toutes requêtes sera à rediriger vers le ficher `/web/index.php`.<br>
Par défaut, les réécriture passe par un fichier `.htaccess`.

## Vhost vers le dossier /web
Si vous souhaiter que votre vhost apache donne directement sur le dossier web pour des raisons de sécurité évidente, il vous suffira de déplacer le fichier `.htaccess` à l'intérieur du dossier web et de le modifier ainsi :<br>
La ligne suivante
```apache
RewriteRule ^.*$ web/index.php [NC,L]
```
devient
```apache
RewriteRule ^.*$ index.php [NC,L]
```

## Cas du fichier .htaccess désactivé
Si ce fichier est désactivé dans votre configuration, il vous faudra l'appeler depuis le vhost apache (il est alors possible de le renommer).

Voici la configuration du vhost<br>
(j'ai ici renommé le fichier `.htaccess` par `rewrites.conf`)
```apache
<VirtualHost *:80>
        ServerName monprojet.com

        DocumentRoot /home/projet/www
        <Directory /home/projet/www/web/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride None
                Order allow,deny
                Allow from all

                Include /home/projet/www/rewrites.conf
        </Directory>
<VirtualHost>
```
L'inclusion est dans la partie Directory. Si elle est fait en dehors, la ligne `RewriteBase` ne fonctionne plus et plante.