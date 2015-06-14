Présent le fichier `/configs/bfw_config.php`, il s'agit de la configuration du framework.

### Généralité
Il s'agit du mode debug, et du nom (emplacement si pas à la racine) du dossier vendor de composer.
```php
//*** Config BFW ***
$DebugMode    = true;     //True pour du dev (affiche toutes les erreurs), false pour de la prod (n'affiche rien)
$myVendorName = 'vendor'; //Le nom du dossier où sont les libs de composer (default: "vendor")
//*** Config BFW ***
```

### Memcache
S'il y a besoin de passer par l'extension memcache intégré au framework.
Si vous souhaitez l'activer, vous devez avoir l'extension `php5-memcache` d'installer. Si vous disposez uniquement de l'extension `php5-memcached` ça ne fonctionera pas.
Il est prévu de corrigé ça.
```php
//*** Memcache ***
$memcache_enabled = false;       //Permet d'activer ou non memcached
$memcache_host    = 'localhost'; //L'hote de connexion à memcached
$memcache_port    = 11211;       //Le port de connexion à memcached
//*** Memcache ***
```

### Module SGBD
Permet d'activer ou non le chargement du module SGBD choisi, et d'indiquer son nom.
La valeur de `$bd_module` doit être le nom du dossier présent dans le dossier `modules`.
```php
//*** Base De Données ***
$bd_enabled = false; //Permet d'activer ou non la partie SQL
$bd_module  = '';
//*** Base De Données ***
```

### Module de vue
Permet d'indiquer le nom du module servant pour la vue qui a été choisi.
La valeur de `$tpl_module` doit être le nom du dossier présent dans le dossier `modules`.
```php
//*** Template ***
$tpl_module = '';
//*** Template ***
```

### Module contrôleur
Permet d'indiquer le nom du module servant pour le lien entre le routage et les contrôleurs qui a été choisi.
La valeur de `$bd_module` doit être le nom du dossier présent dans le dossier `modules`.
```php
//*** Controler ***
$ctr_module = '';
//*** Controler ***
```

### Adresse du site
Il s'agit de l'adresse du site web utilisant le framework.
Dans le cas d'une configuration multi-site (à partir de la 2.1.2 (ou 2.1-dev)) il s'agit d'un array contenant la liste des adresses.
```php
//*** Adresse ***
$base_url = 'http://localhost';
//*** Adresse ***
```

### Contrôleur par défaut
```php
//*** Controler par défaut ***
$DefaultController = 'index'; //Il s'agit du modele de page qui sera utilisé comme page index du site
//*** Controler par défaut ***
```