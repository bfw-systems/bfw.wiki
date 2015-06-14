Il est recommandé d'utiliser composer pour installer le framework :

Pour récupérer composer:
```bash
curl -sS https://getcomposer.org/installer | php
```

Pour installer le framework, créez un fichier "composer.json" à la racine de votre projet, et ajoutez-y ceci:
```JSON
{
    "require": {
        "bulton-fr/bfw": "@stable"
    }
}
```

Enfin, pour lancer l'installation, 2 étapes sont nécessaires :

Récupérer le framework via composer :
```bash
php composer.phar install
```
Lancer l'installation afin de créer les répertoires et fichiers nécessaire :
```bash
sh vendor/bin/bfw_install
```