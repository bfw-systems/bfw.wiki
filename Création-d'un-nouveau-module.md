Il n'est pas si complexe que l'on pourrait le croire de créer un nouveau module.

Il existe deux types de modules.
* Interne au framework : Contrôleur, SGBD, Vue
* Les autres

## Cas d'un module exportable
Dans le cas d'un module prévu pour être exporter et installé via composer, je recommande de mettre le coeur du framework dans un dossier à part, par exemple `src`.
Exemple: [bulton-fr/bfw-api](https://github.com/bulton-fr/bfw-api)

Toujours le cas d'un module à exporter, il faut créer un fichier `bfw_modules_info.php` à la racine de votre module qui contiendra les informations suivantes : 
```php
<?php
$modulePath = 'src';
$configFiles = array('config.php');
```

Il s'agit du chemin vers le coeur du module et la liste des fichiers de configurations.<br>
S'il n'y a pas besoin de fichier de configuration, vous pouvez laisser l'array vide, ou même ne pas mettre la variable.<br>
S'il y a un ou plusieurs fichier de configuration, l'installation par défaut créera dans le dossier `/configs` un dossier du nom du module et y copiera vos fichiers de configuration à l'intérieur.

Par exemple, avec le module bfw-api contenant un fichier de configuration comme ci-dessus, l'installation créera le dossier `/configs/bfw-api/` et copiera le fichier présent dans `/src/config.php` dedans.


## Cas d'un framework propre au projet
Dans le dossier `/modules`, vous créez un dossier du nom de votre module.

## Création du module
Prenons l'exemple d'un module appeler `login`.<br>
Que vous le rendiez exportable ou non, la suite est la même.

Dans le dossier de votre module, vous devez obligatoirement créer un fichier du nom `login.php` qui sera chargé automatiquement au chargement du framework. Ce fichier doit être à la racine du dossier.<br>
Ce fichier à pour objectif de déclarer le nouveau module et, si besoin, de lancer des actions.<br>
Il est possible de lancer des actions à effectué par le module plus tard.

Voici le minimum de code à mettre dans le fichier `login.php`
```php
$Modules->newMod('login');
```

Il est possible de donner un second paramètre à la méthode newMod permettant de donner quelques paramètres utile pour le chargement du module. Ce second paramètre est forcément un array.<br>
Voici la liste
* time : Permet d'indiquer à quel moment chargé le module.
* require : Permet d'indiquer que notre module dépend d'un autre qui doit être obligatoirement chargé avant.

Exemple avec les paramètres
```php
$Modules->newMod(
    'login',
    array(
        'time' => now,
        'require' => array(
            'oauth',
            'form'
        )
    )
);
```

### Chargement différé
De base, le fichier login.php sera toujours chargé au début du framework lors du chargement des modules.<br>
Afin d'attendre plus tard pour charger des éléments de votre module, il faut exploiter le paramètre `time`.

Voici la liste des valeurs possible :
* 'now' : Permet de charger le module directement.
* modulesLoadTime_Module : Idem que 'now'
* modulesLoadTime_Visiteur : Permet de charger le module après avoir détecté les informations sur le visiteur
* modulesLoadTime_EndInit : Permet de charger le module une fois l'initialisation du framework terminé mais avant l'appel au contrôleur appelé.

Dans le cas d'un chargement immédiat, les ressources disponibles sont : 
* les modules de contrôleur, sgbd et de vue
* memcache
* l'instance de la classe Kernel correspondant au coeur du framework


Dans le cas d'un chargement différé du module, un fichier `inclus.php` sera appelé au moment du chargement.<br>
Ainsi on se retrouve avec au minimum un fichier `login.php` et un fichier `inclus.php`.

Toutes les actions que vous vouliez différé sont à mettre dans le fichier `inclus.php`

### Dépendances
Si le chargement d'un module dépend d'un autre, il est possible de l'indiquer via le paramètre `require`.<br>
Il s'agit d'un array contenant le nom des modules à charger avant le votre.


### Exemple
Pour exemple concret, nous utiliseront le module [bulton-fr/bfw-api](https://github.com/bulton-fr/bfw-api)<br>
A la racine du dossier il dispose d'un fichier `bfw-api.php`.<br>
Le paramètre `time` indique "now", il n'y a donc pas besoin de fichier `inclus.php`.<br>
Le fichier `bfw_modules_info.php` indique le path vers le dossier `src`, et le nom du fichier de config (`config.php`) présent dans le dossier `src`.

Via le composer.json, les dossiers `class` et `interface` ont été ajouté à l'autoload des class.<br>
Toute l'action se passe donc dans le fichier `bfw-api.php` qui s'occupe de récupérer les requêtes entrante et de les redirigé vers le contrôleur.


## Cas d'un module interne (contrôleur, sgbd, vue)
A la différence des autres modules, ces types de module là n'ont pas besoin d'un fichiers portant le nom du module à la racine du module, ni d'un fichier `inclus.php`.<br>
Ces modules là sont en revanche directement chargé, il n'est pas possible de faire du différé.

Le fichier de chargement du module doit s'appeler `kernel_init.php` et doit se trouver dans le dossier déclaré sur le variable `$module_path`.

Exemple avec le module [bulton-fr/bfw-savant3](https://github.com/bulton-fr/bfw-savant3) : <br>
Nous avons à la racine le fichier `bfw_modules_info.php` qui déclare le path des fichiers comme étant le dossier `src` ainsi que le fichier de configuration présent dans `src`.

Dans le dossier `src` nous avons bien le fichier `config.php` et le fichier `kernel_init.php`.<br>
Le fichier `kernel_init.php` s'occupe de charger le module.

## Chargement des fichiers de configuration
Les fichiers de configuration d'un module ne sont pas automatiquement chargé. C'est au module de le faire lui-même.<br>
Pour accéder au dossier configs, deux moyens : 
* $rootPath.'/configs/mon-module/ma-config.php
* path.'/configs/mon-module/ma-config.php (possible si le module est chargé à la fin)