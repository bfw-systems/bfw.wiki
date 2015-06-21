Voici une liste des différentes fonctions présentes dans le framework.

# get et post
Il s'agit de deux fonctions permettant de récupérer les paramètres get et post envoyé à la page.<br/>
Il est toujours possible d'utiliser `$_GET` et `$_POST`, cependant les fonction `get` et `post` intègre la sécurisation des données.

## get()
```php
/**
 * Sécurise la valeur du get demandé et la renvoie
 * 
 * @param string $key     : La clé get demandée
 * @param mixed  $default : (default: null) La valeur par défault qui sera retourné si le get existe pas.
 *                          Null si pas indiqué
 * 
 * @return string : La valeur demandé sécurisé
 */
function get($key, $default=null)
```
Ainsi, le premier paramètre de la fonction get est la clé demandé. Par exemple, get('key'); revient à $_GET['key'];<br/>
Le second paramètre est la valeur renvoyé par la fonction si la clé n'existe pas. Par défaut dans ce genre de cas, ça renvoi null.

## post()
```php
/**
 * Sécurise la valeur du post demandé et la renvoie
 * 
 * @param string $key      : La clé post demandée
 * @param mixed  $default  : (default: null) La valeur par défault qui sera retourné si le get existe pas.
 *                           Null si pas indiqué
 * @param bool   $html     : (default: false) Savoir si on applique l'htmlentities (false pour oui, true pour non)
 * 
 * @return string : La valeur demandé sécurisé
 */
function post($key, $default=null, $html=false)
```
Idem que pour get, les deux premiers paramètres de post réagisse exactement pareil.<br/>
Le troisième paramètre permet de savoir si on applique la fonction htmlentities sur les données ou pas.

# Sécurisation
## Traitement d'une donnée
Grâce à la fonction `secure` il est possible de sécuriser une donnée pour éviter les failles de sécurité de base.
```php
/**
 * Permet de sécuriser une variable
 * 
 * @param mixed $string       : la variable à sécuriser (les types string, nombre et array sont géré)
 * @param bool  $html         : (default: false) mettre à true pour que la variable ne subisse pas un htmlentities()
 * @param bool  $null_cslashe : (default: false) mettre à true si on agit sur le nom d'une variable
 *                              Si à false, alors "cou_cou" devient "cou\_cou"
 * 
 * @return mixed
 */
function secure($string, $html=false, $null_cslashe=false)
```
Le premier paramètre est la donnée à sécuriser. Les données de type tableau (array) sont géré.<br/>
Le second paramètre permet d'activer ou non l'appel à htmlentities sur la donnée.<br/>
Le troisième paramètre permet d'activer ou non l'appel à addcslashes sur la données. Afin de sécuriser correctement, addcslashes est configuré pour ajouter un slashes devant les underscore.

La fonction vous retourne votre donnée sécurisé.

## Vérification du type d'une donnée
Il est possible de vérifier le type d'une ou plusieurs données.
```php
/**
 * Vérifie le type d'un ensemble de variable
 * 
 * @param array $vars : Les variables à vérifier array(array('type' => 'integer', 'data' => 9), array(...)...)
 * 
 * @return bool
 */
function verifTypeData($vars)
```
Cette fonction prend en paramètre un tableau (array) qui contient le type de la donnée que l'on souhaite avoir, et la donnée en question.
Si le type ne correspond pas, la fonction renvoi `false` immédiatement. Ainsi dans le cas où l'on vérifie plusieurs donnée, la fonction s'arrêtera dès qu'elle trouvera une donnée qui ne correspond pas.

Cette fonction est pratique si vous souhaitez tester dynamiquement plusieurs données dont les types peuvent changer. Si vous êtes sûr que le type de votre variable ne changera pas avec le temps, je recommande d'utiliser directement [les fonctions de vérification de type de variables](http://php.net/manual/fr/ref.var.php) (celles qui commence par `is_`) qui s'avéreront plus rapide à s'exécuter.

## Les mots de passes
Depuis PHP 5.5, il est possible d'utiliser la fonction `password_hash` et ses [consœurs](http://php.net/manual/fr/ref.password.php) pour la gestion des mots de passe.<br/>
Malgré tout, le framework possède une fonction de hashage de mot de passe.
```php
/**
 * Permet d'hasher un mot de passe
 * 
 * @param string $val : le mot de passe en clair
 * 
 * @return string le mot de passe hashé
 */
function hashage($val)
```
L'algorithme utilisé est à base de md5 et de sha256 combiné ensemble.


# Cookie
Pour créer un cookie : 
```php
/**
 * Fonction de création de cookie
 * 
 * @param string $name : le nom du cookie
 * @param string $val  : la valeur du cookie
 */
function create_cookie($name, $val)
```
On indique le nom du cookie et sa valeur en paramètre. Le cookie sera créer pour deux semaines.<br/>
Une [issue est en cours](https://github.com/bulton-fr/bfw/issues/55) pour ajouter le temps de vie du cookie

# Session
Pour vérifier si la session php est lancé :
```php
/**
 * Détermine si la session est démarré
 * 
 * @link http://fr2.php.net/manual/fr/function.session-status.php#113468
 * 
 * @return bool
 */
function is_session_started()
```

# Log
```php
/**
 * Permet de logger une information. En temps normal il s'agit d'écrire ligne par ligne.
 * Si le fichier indiqué n'existe pas, il est créé, sinon c'est ajouté à la fin du fichier.
 * 
 * @param string  $file : Le chemin vers le fichier
 * @param string  $txt  : La ligne de texte à écrire
 * @param boolean $date : (default: true) Si à true, la date est ajouté au début de la ligne. Si false elle n'est pas mise.
 */
function logfile($file, $txt, $date=true)
```

# Gestion HTTP
```php
/**
 * Permet de rediriger vers une page
 * 
 * @param string $page : la page vers laquelle rediriger
 */
function redirection($page)
```

```php
/**
 * Affiche une page d'erreur
 * 
 * @param mixed $num        : Le n° d'erreur à afficher ou l'erreur au format texte
 * @param bool  $cleanCache : (default: true) Indique si le cache du tampon de sortie doit être vidé ou pas
 */
function ErrorView($num, $cleanCache=true)
```
Par défaut, le code va rechercher si le fichier php `/controllers/erreurs/$num.php` existe, si c'est le cas elle est appelé, sinon on renvoi simplement le code http voulu au navigateur et le script s'arrête.<br/>
[Une issue existe](https://github.com/bulton-fr/bfw/issues/56) pour tenir compte du module de contrôleur choisi.

