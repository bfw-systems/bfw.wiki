(The v2 is commented in french only. So the upgrade doc is in french too).

La version 3.0.0 du framework sortira bientôt; et dans le but de simplifier la migration des applications souhaitant passer sous la dernière monture du système, voici un petit guide.

La v3.0.0 étant une mise à jour majeure, de nombreux bc-break sont présent.<br>
À cause du nombre d'utilisateur assez limité en v2, j'ai pris le partie de ne pas faire de rétrocompatibilité avec la v2 pour les bc-break.

# Sommaire
* [Version de PHP](#version-de-php)
* [Initialisation du framework](#initialisation-du-framework)
* [Architecture des dossiers](#architecture-des-dossiers)
* [Constantes](#constantes)
* [Fonctions](#fonctions)
    * [getCliParams](#getcliparams)
    * [displayMsg](#displaymsg)
    * [colorForShell](#colorforshell)
    * [styleForShell](#styleforshell)
    * [hashage](#hashage)
    * [secure](#secure)
    * [create_cookie](#create_cookie)
    * [nl2br_replace](#nl2br_replace)
    * [redirection](#redirection)
    * [post](#post)
    * [get](#get)
    * [valid_mail](#valid_mail)
    * [ErrorView](#errorview)
    * [logfile](#logfile)
    * [verifTypeData](#veriftypedata)
    * [getKernel](#getkernel)
    * [is_session_started](#is_session_started)
* [Class](#class)
    * [CreateClasse](#createclasse)
    * [Date](#date)
    * [Form](#form)
    * [Kernel](#kernel)
    * [Modules](#modules)
    * [Observer](#observer)
    * [Ram](#ram)
    * [Visiteur](#visiteur)
    * [XmlWriterCustom](#xmlwritercustom)
* [Utilisation de la classe Application](#utilisation-de-la-classe-application)
    * [Fonctionnement](#fonctionnement)
    * [Getters disponibles](#getters-disponibles)
* [Modification sur le fonctionnement interne d'un module](#modification-sur-le-fonctionnement-interne-dun-module)
    * [Fonctionnement en v2.2](#fonctionnement-en-v22)
    * [Fonction en v3.0](#fonction-en-v30)

# Version de PHP
v2 : PHP >= 5.3<br>
v3 : PHP >= 5.6

Ceci s'explique simplement. J'ai commencé la v3 début juillet 2016. La version 5.5 de php finissait son cycle de maintenance le 21 juillet 2016. Je n'avais donc aucun intérêt à avoir dans mes versions compatibles une version non maintenue de php.<br>
Pour rappel, une version non maintenue de php expose les utilisateurs à des failles de sécurité non corrigées. Il n'y a donc strictement aucun intérêt à rester dessus. Il est préférable de passer sur les versions qui sont toujours maintenues. C'est à dire, à date du 29 Sept. 2016, PHP 5.6 et PHP 7.0.

Plus d'informations : 
http://php.net/supported-versions.php et http://php.net/eol.php

# Initialisation du framework
Tout le cœur du framework a été revu.
La classe `Kernel` et les fichiers d'initialisations n'existent plus et ont laissé leurs places à la classe `Application`.<br>
Pour donner un exemple, voici les fichiers index.php d'exemple :<br>
v2.2 : https://github.com/bulton-fr/bfw/blob/2.2/install/skeleton/index.php<br>
v3.0 : https://github.com/bulton-fr/bfw/blob/3.0/install/skeleton/index.php

Tout le système passe donc via la classe `Application` dont il est possible de récupérer l'instance à n'importe quel moment (nous verrons plus tard dans le guide).

Pour initialiser le framework il faut donc instancier la classe `Application` via la méthode static `init()` ou `getInstance()`. Il n'y a aucune différence entre les deux, l'une est un alias de l'autre.<br>
Il est possible de passer un tableau de paramètre à ces fonctions. En voici la liste :<br>
* (string) `rootDir` : Le chemin vers la racine de l'application (là où sont les dossiers app, src et web).<br>Sa valeur par défaut est l'équivalent de `/vendor/bulton-fr/bfw/src/class/core/../../../../../../`
* (string) `vendorDir` : Le chemin vers le dossier vendor.<br>Sa valeur par défaut est l'équivalent de `/vendor/bulton-fr/bfw/src/class/core/../../../../../`
* (boolean) `runSession` : S'il faut initialiser les sessions php ou non. Par défaut à `true`

# Architecture des dossiers
Dans le but d'une meilleurs organisation des dossiers, l'architecture des dossiers à changer.

v2.2 | v3.0
---- | ----
![v2.2 tree](http://img.bulton.fr/github/bfw-tree-v2.2.png) | ![v3.0 tree](http://img.bulton.fr/github/bfw-tree-v3.0.png) 

Il existe un script pour mettre à jour automatiquement toute l'architecture d'une application v2.2 en v3.0.
```
wget https://gist.github.com/bulton-fr/4b1930569aeb6d59dfbdf49366d1c5af/raw/bfw-migrate-2.2-to-3.0
chmod +x bfw-migrate-2.2-to-3.0
./bfw-migrate-2.2-to-3.0
```
Deux paramètres sont disponibles. Utilisez le paramètre `-h` ou `--help` pour plus d'informations.

Ce script ne met à jour que la structure des dossiers. Il faudra ensuite mettre à jour le fichier `composer.json` pour récupérer la v3.0 puis mettre à jour le fichier de configuration (`/app/config/bfw/config.php`).

# Constantes
Du fait que l'architecture est changée, les constantes ont elle aussi changée. De plus, afin de respecter la norme PSR-2, les constantes sont toutes passées exclusivement en majuscule.

Voici la liste des constantes :
* `ROOT_DIR` => Valeur de l'option `rootDir` (anciennement `path`)
* `APP_DIR` => `ROOT_DIR.'app/'`
* `CONFIG_DIR` => `APP_DIR.'config/'`
* `MODULES_DIR` => `APP_DIR.'modules/'` (anciennement `path_modules`)
* `SRC_DIR` => `ROOT_DIR.'src/'`
* `CLI_DIR` => `SRC_DIR.'cli/'`
* `CTRL_DIR` => `SRC_DIR.'controllers/'` (anciennement `path_controllers`)
* `MODELES_DIR` => `SRC_DIR.'modeles/'` (anciennement `path_modeles`)
* `VIEW_DIR` => `SRC_DIR.'view/'` (anciennement `path_view`)
* `WEB_DIR` => `ROOT_DIR.'web/'` (anciennement `path_web`)

Les constantes commençant par `modulesLoadTime_` et par `kernelModuleLoad_` ont été supprimé.

# Fonctions
Toutes les fonctions ont été supprimé au profit d'helpers qui sont ici des classes.<br>
Ce choix s'explique par la possibilité de faire des tests unitaires sur ses helpers afin d'être assuré de leurs bon fonctionnement. Cela permet aussi de plus facilement surcharger les méthodes (ce qui n'était pas possible avec les fonctions).

A quelques exceptions, toutes les fonctions ont leurs équivalents en helpers.<br>
Voici la liste des correspondances (dans l'ordre définie en v2)<br>
* [`getCliParams`](#getcliparams)  => Utilisation directe de la function [`getopt`](http://php.net/manual/fr/function.getopt.php) de php
* [`displayMsg`](#displaymsg) => `\BFW\Helpers\Cli::displayMsg` et `\BFW\Helpers\Cli::displayMsgNL`
* [`colorForShell`](#colorforshell) => `\BFW\Helpers\Cli::colorForShell` _(protected method)_
* [`styleForShell`](#styleforshell) => `\BFW\Helpers\Cli::styleForShell` _(protected method)_
* [`hashage`](#hashage) => `\BFW\Helpers\Secure::hash`
* [`secure`](#secure) => `\BFW\Helpers\Secure::securise`
* [`create_cookie`](#create_cookie) => `\BFW\Helpers\Cookies::create`
* [`nl2br_replace`](#nl2br_replace) => `\BFW\Helpers\Text::nl2br`
* [`redirection`](#redirection) => `\BFW\Helpers\Http::redirect`
* [`post`](#post) => `\BFW\Helpers\Secure::getSecurisedPostKey` _(Changement dans les paramètres et les retours)_
* [`get`](#get) => `\BFW\Helpers\Secure::getSecurisedGetKey` _(Changement dans les paramètres et les retours)_
* [`valid_mail`](#valid_mail) => `\BFW\Helpers\Datas::checkMail`
* [`ErrorView`](#errorview) => **Supprimé** : Cette genre de fonction doit être définie par le module de vue uniquement.
* [`logfile`](#logfile) => **Supprimé** : Cette genre de fonction doit être définie par un module de log uniquement.
* [`verifTypeData`](#veriftypedata) => `\BFW\Helpers\Datas::checkType`
* [`getKernel`](#getkernel) => `\BFW\Application::getInstance`
* [`is_session_started`](#is_session_started) => `\BFW\Helpers\Sessions::isStarted`

## getCliParams
v2.2 `function getCliParams($options, $longopts = array())`

Cette fonction a été supprimé au profit de l'utilisation direct de la fonction php [`getopt`](http://php.net/manual/fr/function.getopt.php).<br>
Les paramètres et le retour sont identique puisque la fonction `getCliParams` exploitait la fonction `getopt`. Les actions qui était faites en plus n'était finalement pas nécessaire. D'où le choix de la supprimer.

## displayMsg
v2.2 `function displayMsg($msg, $colorTxt = null, $colorBg = null, $style = 'normal')`<br>
v3.0 `public static function displayMsg($msg, $colorTxt = 'white', $colorBg = 'black', $style = 'normal') {`<br>
v3.0 `public static function displayMsgNL($msg, $colorTxt = 'white', $colorBg = 'black', $style = 'normal') {`

Aucun changement dans le nombre de paramètres.<br>
Les valeurs par défaut ont cependant changé. Il n'est plus possible de passer une valeur à `null`.<br>
Aucun changement sur la valeur de retour.

La fonction `displayMsg` ne sautera plus automatiquement de ligne. Pour cela il faudra utiliser `displayMsgNL`.

## colorForShell
v2.2 `function colorForShell($color, $type)`<br>
v3.0 `protected static function colorForShell($color, $type)`

Aucun changement sur les paramètres ou le retour.<br>
Cette fonction est devenue protected, il n'est donc plus possible de l'appeler en dehors du helpers.

## styleForShell
v2.2 `function styleForShell($style)`<br>
v3.0 `protected static function styleForShell($style)`

Aucun changement sur les paramètres ou le retour.<br>
Cette fonction est devenue protected, il n'est donc plus possible de l'appeler en dehors du helpers.

## hashage
v2.2 `function hashage($val)`<br>
v3.0 `public static function hash($val)`

Aucun changement sur le paramètre ou le retour.<br>
Les fonctions utilisées pour générer la chaîne hashé sont identiques.

## secure
v2.2 `function secure($string, $html = false, $null_cslashe = false)`<br>
v3.0 `public static function securise($data, $type, $htmlentities)`

Le paramètre `$null_cslashe` n'existe plus du fait d'utiliser la fonction `addslashes` au lieu de `addcslashes`.<br>
Le paramètre `$html` devenu `$htmlentities` à perdu sa valeur par défaut à false.<br>

Un nouveau paramètre a été ajouté afin d'indiquer quel type de donnée on souhaite avoir.<br>
Il est ainsi plus aisé de vérifier qu'un paramètre est bien un integer si l'on souhaite un integer.<br>
Si on ne connait pas le type, il faut indiquer `text` comme valeur.<br>
Auparavant la vérification de si la donnée est bien un integer n'aura pas été effectué et une string sécurisé aurait été renvoyé.

## create_cookie
v2.2 `function create_cookie($name, $val)`<br>
v3.0 `public static function create($name, $value, $expire = 1209600)`

Aucun changement sur le retour<br>
Le paramètre `$expire` a été ajouté. Sa valeur par défaut est l'ancienne valeur qui était forcée (2 semaines).

## nl2br_replace
v2.2 `function nl2br_replace($str)`<br>
v3.0 `public static function nl2br($str)`

Auparavant seul `\n` était géré. Maintenant sont géré `\r\n`, `\n\r`, `\n` et `\r` comme pour la fonction de php.

## redirection
v2.2 `function redirection($page)`<br>
v3.0 `public static function redirect($page, $permanent = false)`

Ajout du statut http lors de la redirection. D'où l'ajout du paramètre `$permanent` qui permet d'avoir soit un statut http 302 ou 301.

## post
v2.2 `function post($key, $default = null, $html = false)`<br>
v3.0 `public static function getSecurisedPostKey($key, $type, $htmlentities = false)`

Idem que la fonction `securise`.<br>
Le paramètre `$default` a été retiré. A la place, si la clé n'existe pas, une `Exception` sera levée.

## get
v2.2 `function get($key, $default = null)`<br>
v3.0 `public static function getSecurisedGetKey($key, $type, $htmlentities = false)`

Idem que la fonction `securise`.<br>
Le paramètre `$default` a été retiré. A la place, si la clé n'existe pas, une `Exception` sera levée.

## valid_mail
v2.2 `function valid_mail($mail)`<br>
v3.3 `public static function checkMail($mail)`

Le retour indiqué en v2.2 (`integer`) était faux. La fonction renvoyait `false`, ou l'adresse entrée si elle est valide.<br>
En v3.0, le retour est un `boolean`.

## ErrorView
v2.2 `function ErrorView($num, $cleanCache = true)`

Cette fonction n'existe plus en v3.0. Ce genre de fonction doit être définie par le module gérant la vue.

## logfile
v2.2 `function logfile($file, $txt, $date = true)`

Cette fonction n'existe plus en v3.0. Ce genre de fonction doit être définie par un module gérant des logs.

## verifTypeData
v2.2 `function verifTypeData($vars)`<br>
v3.0 `public static function checkType($vars)`

Aucun changement.

## getKernel
v2.2 `function getKernel()`<br>
v3.0 `public static function getInstance($options = [])`

La classe `Kernel` n'existe plus et a été remplacé par la class `Application` utilisant le pattern singleton. Ainsi un simple appel à `\BFW\Application::getInstance()` permettra d'avoir l'instance de la class `Application`.

## is_session_started
v2.2 `function is_session_started()`<br>
v3.0 `public static function isStarted()`

Aucun changement.

# Class
En plus des changements sur les fonctions, les classes aussi on été refaites.

* [`CreateClasse`](#createclasse) : **Supprimée** Elle aurait ça place dans un module.
* [`Date`](#date) : Elle devient la classe `Dates`
* [`Form`](#form) : Renommage des méthodes et ajout de nouvelle méthodes à propos du stockage des tokens
* [`Kernel`](#kernel) : Devient la classe `Application`
* [`Modules`](#modules) : Devient les classe `Modules` et `Module`
* [`Observer`](#observer) : **Supprimée** Étendre de la classe PHP [SplObserver](http://php.net/manual/fr/class.splobserver.php) suffit dorénavant.
* [`Ram`](#ram) : Devient les classes `Memcache` et `Memcached`
* [`Visiteur`](#visiteur) : Devient la class `Request`
* [`XmlWriterCustom`](#xmlwritercustom) : **Supprimée** Elle aurait ça place dans un module.

## CreateClasse
Cette classe permettait de générer dynamiquement le code php pour définir une nouvelle classe.
J'ai pris le partie de dire que c'est une fonctionnalité qui n'est pas essentiel à la majorité des applications et, par conséquence, que cette classe aurait plutôt sa place dans un module. Elle a donc été **supprimée**.

## Date
Renommé `Dates`, son rôle est toujours le même. Une surcouche à la classe `DateTime` de php.<br>
Auparavant cette classe était exclusivement française. Une notion d'intertionalisation (i18n) y a été ajouté. L'intégration d'i18n était perfectible, elle sera amenée à être revu dans les futurs versions via l'utilisation d'une futur classe `I18n`.

### Liste des différences sur les attributs présents en v2.2
Ils ont tous été supprimé afin d'exploiter directement les informations présent dans la class `DateTime`.

### Liste des différences sur les méthodes présentes en v2.2
#### getDate
v2.2 `public function getDate()`<br>
v3.0 `public function getDate()`

Aucun changement.

#### getAnnee
v2.2 `public function getAnnee()`<br>
v3.0 `public function getYear()`

Le retour est forcé sur du int. Ce n'est donc plus une string.

#### getMois
v2.2 `public function getMois()`<br>
v3.0 `public function getMonth()`

Le retour est forcé sur du int. Ce n'est donc plus une string.

#### getJour
v2.2 `public function getJour()`<br>
v3.0 `public function getDay()`

Le retour est forcé sur du int. Ce n'est donc plus une string.

#### getHeure
v2.2 `public function getHeure()`<br>
v3.0 `public function getHour()`

Le retour est forcé sur du int. Ce n'est donc plus une string.

#### getMinute
v2.2 `public function getMinute()`<br>
v3.0 `public function getMinute()`

Le retour est forcé sur du int. Ce n'est donc plus une string.

#### getSeconde
v2.2 `public function getSeconde()`<br>
v3.0 `public function getSecond()`

Le retour est forcé sur du int. Ce n'est donc plus une string.

#### getZone
v2.2 `public function getZone()`<br>
v3.0 `public function getZone()`

Aucun changement

#### MAJ_Attributes
v2.2 `final private function MAJ_Attributes()`<br>
v3.0 **Supprimée**

Du fait d'utiliser directement les attributs DateTime plutôt que de les stocker dans la classe, il n'y a plus besoin de mettre à jour les attributs. Donc cette fonction n'était plus nécessaire.

#### modify
v2.2 `public function modify($cond)`<br>
v3.0 `public function modify($modify)`

Aucun changement

#### getSql
v2.2 `public function getSql($decoupe=false)`<br>
v3.0 `public function getSqlFormat($returnArray = false)`

Aucun changement

#### setZone
v2.2 `public function setZone($NewZone)`<br>
v3.0 **Supprimée**

Du fait d'utiliser directement les attributs de DateTime en v3.0, il est maintenant préférable d'exploiter directement la méthode php [DateTime::setTimezone](http://php.net/manual/fr/datetime.settimezone.php).

#### lst_TimeZone
v2.2 `public function lst_TimeZone()`<br>
v3.0 `public function lstTimeZone()`

Aucun changement

#### lst_TimeZoneContinent
v2.2 `public function lst_TimeZoneContinent()`<br>
v3.0 `public function lstTimeZoneContinent()`

Aucun changement

#### lst_TimeZonePays
v2.2 `public function lst_TimeZonePays($continent)`<br>
v3.0 `public function lstTimeZonePays($continent)`

Aucun changement

#### aff_simple
v2.2 `public function aff_simple($tout=true, $minus=false)`<br>
v3.0 `public function humainReadable($returnDateAndTime = true)`

Le premier paramètre permettant de choisir de n'avoir que la date ou la date et le temps a été renommé.<br>
Le second paramètre afin de forcer le texte en minuscule à lui été supprimé. Cette fonction est uniquement là pour rendre la différence de date facilement compréhensible.

## Form
Cette classe permet toujours uniquement de créer et vérifier un token dans le but de se sécurisé contre [les failles CSRF](https://fr.wikipedia.org/wiki/Cross-Site_Request_Forgery).

Les méthodes on été renommé et de nouvelle méthode (accessibilité `protected`) permettent une meilleurs surcharge sur la manière de stocker les tokens.

### Liste des différences sur les attributs présents en v2.2
#### $_kernel
v2.2 `protected $_kernel;`
v3.0 **Supprimée**

Puisque la classe `Kernel` a été supprimé au bénéfice de la classe `Application` qui exploite le design pattern singleton. Plus d'intérêt à avoir cet attribut.

#### $idForm
v2.2 `protected $idForm;`
v3.0 `protected $formId = '';`

### Liste des différences sur les méthodes présentes en v2.2
#### __construct
v2.2 `public function __construct($idForm=null)`<br>
v3.0 `public function __construct($formId)`

Le paramètre indiquant l'id du formulaire est maintenant obligatoire.

#### setIdForm
v2.2 `public function setIdForm($idForm)`<br>
v3.0 **Supprimée**

Puisque le paramètre sur le constructeur est devenu obligatoire. Plus d'intérêt à garder cet accesseur.

#### tokenCreate
v2.2 `public function tokenCreate()`<br>
v3.0 `public function createToken()`

Simplement du renommage.

#### tokenVerif
v2.2 `public function tokenVerif()`<br>
v3.0 `public function checkToken($tokenToCheck, $timeExp = 15)`

La méthode ne vas plus directement chercher le token dans la variable `$_POST`. Il faut lui indiquer via le premier paramètre le token reçu de l'utilisateur.
Ajout du temps d'expiration en minute du token via le second paramètre. La valeur par défaut est la durée qui était définie en v2.2.

## Kernel
A été complètement supprimée. Pour plus d'informations à propos du fonctionnement de la classe `Application`, merci de se référer au chapitre [Utilisation de la classe Application](#utilisation-de-la-classe-application).

## Modules
Anciennement, cette classe gérait la liste des modules à charger, chargeait les modules ainsi que leurs informations et était détentrice de leurs statut.
En v3.0, cette classe à été séparé en deux classes. Les classes `Modules` et `Module`.<br>
`Modules` est chargé de définir la liste des modules.<br>
Tant dis que `Module` est un classe dont le but est charger un module ainsi que ses informations. Ainsi il y aura autant d'instance de `Module` qu'il y a de module dans l'application.<br>
Il ne faut pas pour autant avoir peur d'avoir beaucoup de module. En PHP c'est la définition d'une classe qui est lourde et non les instances (cf [Zoom sur les objets PHP - Julien Pauli - Forum PHP 2015](https://youtu.be/_84eIkA3j54?t=23m57s)).

Pour plus d'informations à propos du fonctionnement des classes `Modules` et `Module`, merci de se référer au chapitre [Modification sur le fonctionnement interne d'un module](#modification-sur-le-fonctionnement-interne-dun-module).

## Observer
Cette classe avait pour but de simplifier l'usage du `SplOberser` dans le cadre du design pattern [Observateur](https://fr.wikipedia.org/wiki/Observateur_(patron_de_conception)).<br>
Elle a été supprimée en v3.0 puisque suite à la création de la classe `Subject`, celle-ci n'est plus nécessaire pour utiliser le système d'observateur. Étendre de la classe PHP [`SplObserver`](http://php.net/manual/fr/class.splobserver.php) est suffisant.

Voici un exemple d'utilisation copié depuis la classe Observer utilisé dans les test unitaires.
```php
class MyObserver implements \SplObserver
{
    public function update(\BFW\Subjects $subject)
    {
        echo 'Action: '.$subject->getAction()."\n";
        echo 'Contexte: '.print_r($subject->getContext(), true)."\n";
    }
}
```

## Ram
En v2.2, le but de cette classe était de se connecter à un serveur memcache(d) via la classe PHP `Memcache`. Cela a cependant posé quelques problème puisque certains n'avait que la classe PHP `Memcached` de disponible (par choix ou non).<br>
Ainsi, dans le but de permettre d'utiliser la classe PHP souhaitée, les deux classes ont été créé. De plus, le système interne permet de choisir une autre classe qui serait, par exemple, dans un module.

Le fait qu'il y est deux classes s'explique par le fait que `\BFW\Memcache` hérite de `\Memcache` et que `\BFW\Memcached` hérite de `\Memcached`. Il est ainsi possible d'exploiter directement les attributs et méthodes des classes native de PHP.<br>
Les deux classes ont bien sûr des méthodes communes. Pour éviter une duplication du code, un [trait](http://php.net/manual/fr/language.oop5.traits.php) est présent et inclus par les deux classes.

### Liste des différences sur les attributs présents en v2.2
#### $_kernel
v2.2 `protected $_kernel;`
v3.0 `protected $app`

Puisque la classe `Kernel` a été supprimé au bénéfice de la classe `Application` qui exploite le design pattern singleton, il n'y aurait logiquement plus d'intérêt à avoir cet attribut.<br>
Cependant, à la différences de d'autres classes, il existe ici un attribut pour stocker l'instance de la classe Application. Cela à pour but de simplifier l'héritage de la classe Application par une classe personnelle sans devoir surchargé aussi les classes Memcache(d).<br>
La majorité des autres classes n'ont pas cet attribut car ils sont indépendant de la classe `Application`.

#### $server_connect
v2.2 `protected $server_connect = false;`<br>
v3.0 **Supprimée**

Du fait d'étendre directement des classes native PHP `Memcache` et `Memcached`, il ne m'a pas semblé utile de garder cette information obtenable directement et facilement via les classes native.

#### $Server
v2.2 `protected $Server;`<br>
v3.0 **Supprimée**

Cet attribut contenait l'instance vers la class PHP `Memcache`. Du fait de l'héritage sous la v3.0, cet attribut n'avait plus aucun sens.

#### $debug
v2.2 `public $debug = false;`
v3.0 **Supprimée**

Cet attribut n'était en réalité pas utilisé en v2.2.

### Liste des différences sur les méthodes présentes en v2.2
#### __construct
v2.2 `public function __construct($host, $port)`<br>
v3.0 `public function __construct(\BFW\Application $app)`

Permettait en v2.2 de ce connecter à un seul serveur. En v3.0, l'instance d'`Application` est récupéré. A partir de là le fichier de config du framework est lu sur la déclaration des serveurs memcache(d) auxquels se connecter et s'y connecte.

#### setVal
v2.2 `public function setVal($key, $data, $expire=0)`<br>
v3.0 **Supprimée**

Du fait de l'héritage des classes native de PHP, les méthodes [`Memcache::set`](http://php.net/manual/fr/memcache.set.php) et [`Memcached::set`](http://php.net/manual/fr/memcached.set.php) sont directement utilisable.

#### majExpire
v2.2 `public function majExpire($key, $exp)`<br>
v3.0 `public function majExpire($key, $expire)` _(présent dans le trait)_

Aucun changement sur les paramètres.<br>
Une nouvelle exception sera levé si la clé n'a pas été trouvé.

#### ifExists
v2.2 `public function ifExists($key)`<br>
v3.0 `public function ifExists($key)` _(présent dans le trait)_

Aucun changement.

#### delete
v2.2 `public function delete($key)`<br>
v3.0 **Supprimée**

Du fait de l'héritage des classes native de PHP, les méthodes [`Memcache::delete`](http://php.net/manual/fr/memcache.delete.php) et [`Memcached::delete`](http://php.net/manual/fr/memcached.delete.php) sont directement utilisable.

#### getVal
v2.2 `public function getVal($key)`<br>
v3.0 **Supprimée**

Du fait de l'héritage des classes native de PHP, les méthodes [`Memcache::get`](http://php.net/manual/fr/memcache.get.php) et [`Memcached::get`](http://php.net/manual/fr/memcached.get.php) sont directement utilisable.

## Visiteur
Cette classe a, depuis le début, pour but de représenter la requête http et donc les infos provenant du visiteur de l'application. Cependant, avec le temps, je trouvais le nom de moins en moins parlant. D'où le renommage.<br>
Son but reste le même, récupérer les informations à propos de la requête http courante.

Du fait qu'importe où l'on se trouve dans l'application, il n'y aura toujours qu'une seul requête http ayant mené au lancement de l'application; cette classe est maintenant sous le [design pattern Singleton](https://fr.wikipedia.org/wiki/Singleton_(patron_de_conception)).

### Liste des différences sur les attributs présents en v2.2
#### $_kernel
v2.2 `protected $_kernel;`
v3.0 **Supprimée**

Puisque la classe `Kernel` a été supprimé au bénéfice de la classe `Application` qui exploite le design pattern singleton. Plus d'intérêt à avoir cet attribut.

#### $idSession
v2.2 `protected $idSession = null;`<br>
v3.0 **Supprimée**

Cette attribut contenait la valeur de `$_SESSION['idSess']` plutôt que l'id de session php. Il n'y avait aucun intérêt à garder ceci. Si une id personnel est attribué à la session par l'application, c'est pour de la logique métier; ça n'a donc pas sa place dans le framework. 

#### $ip
v2.2 `protected $ip = '';`<br>
v3.0 `protected $ip;`

Aucun changement.

#### $host
v2.2 `protected $host = '';`<br>
v3.0 `protected $request;`

L'attribut `$request` est un objet contenant plusieurs informations sur la requête (voir la function php [parse_url](http://php.net/manual/fr/function.parse-url.php)). L'host courant de la requête est sur l'attribut `host` de `$request`.

#### $proxy
v2.2 `protected $proxy = '';`<br>
v3.0 **Supprimée**

Le système de détection de proxy était efficace au moment de sa création. Aujourd'hui il ne l'est plus. J'ai donc fait le choix de retirée tout ce qui avait un rapport avec les proxys.

#### $proxyIp
v2.2 `protected $proxyIp = '';`<br>
v3.0 **Supprimée**

Le système de détection de proxy était efficace au moment de sa création. Aujourd'hui il ne l'est plus. J'ai donc fait le choix de retirée tout ce qui avait un rapport avec les proxys.

#### $proxyHost
v2.2 `protected $proxyHost = '';`<br>
v3.0 **Supprimée**

Le système de détection de proxy était efficace au moment de sa création. Aujourd'hui il ne l'est plus. J'ai donc fait le choix de retirée tout ce qui avait un rapport avec les proxys.

#### $os
v2.2 `protected $os = '';`<br>
v3.0 **Supprimée**

La détection du système d'exploitation ne fait pas partie du rôle d'une classe donnant les informations sur la requête http puisque ça fait partie des informations sur l'utilisateur ayant fait la requête.
De plus, la maintenabilité de la liste des différents systèmes d'exploitation est un travail beaucoup trop lourd. J'ai pris le partie de dire qu'il s'agit du travail d'un module.

#### $nav
v2.2 `protected $nav = '';`<br>
v3.0 **Supprimée**

La détection du navigateur ne fait pas partie du rôle d'une classe donnant les informations sur la requête http puisque ça fait partie des informations sur l'utilisateur ayant fait la requête.
De plus, la maintenabilité de la liste des différents navigateurs est un travail beaucoup trop lourd. J'ai pris le partie de dire qu'il s'agit du travail d'un module.

#### $langue
v2.2 `protected $langue = '';`<br>
v3.0 **Supprimée**

Cette attribut contenait la version humainement lisible des initiales d'une langue. Exemple "FR" => "Français".
La maintenabilité de la liste des différentes langues est un travail beaucoup trop lourd. J'ai pris le partie de dire qu'il s'agit du travail d'un module.<br>
De plus les initiales d'une langue est largement suffisent pour la majorité des cas.

#### $langueInitiale
v2.2 `protected $langueInitiale = '';`<br>
v3.0 `protected $lang;`

Aucun changement.

#### $proviens
v2.2 `protected $proviens = '';`<br>
v3.0 `protected $referer;`

Aucun changement.

#### $url
v2.2 `protected $url = '';`<br>
v3.0 `protected $request;`

L'attribut `$request` est un objet contenant plusieurs informations sur la requête (voir la function php [parse_url](http://php.net/manual/fr/function.parse-url.php)). L'url courante de la requête sans l'hôte est sur l'attribut `path` de `$request`.

#### $bot
v2.2 `protected $bot = '';`<br>
v3.0 **Supprimée**

Du fait d'avoir retiré l'attribut `$nav` la détection d'un bot a elle aussi été retirée.

### Liste des différences sur les méthodes présentes en v2.2
Beaucoup de choses ont changé sur le système de détection interne du fait de la suppression d'attributs. Je ne parlerais donc ici uniquement des méthodes publiques.

#### __construct
v2.2 `public function __construct()`<br>
v3.0 `public static function getInstance()`

Passage sous le design pattern Singleton. Aucun autre changement.

#### getIdSession
v2.2 `public function getIdSession()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

#### getIp
v2.2 `public function getIp()`<br>
v3.0 `public function getIp()`

Aucun changement.

#### getHost
v2.2 `public function getHost()`<br>
v3.0 `public function getRequest()`

Voir plus haut les informations sur l'ancien attribut `$host`.

#### getProxy
v2.2 `public function getProxy()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

#### getProxyIp
v2.2 `public function getProxyIp()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

#### getProxyHost
v2.2 `public function getProxyHost()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

#### getOs
v2.2 `public function getOs()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

#### getNav
v2.2 `public function getNav()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

#### getLangue
v2.2 `public function getLangue()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

#### getLangueInitiale
v2.2 `public function getLangueInitiale()`<br>
v3.0 `public function getLang()`

Aucun changement.

#### getProviens
v2.2 `public function getProviens()`<br>
v3.0 `public function getReferer()`

Aucun changement.

#### getUrl
v2.2 `public function getUrl()`<br>
v3.0 `public function getRequest()`

Voir plus haut les informations sur l'ancien attribut `$url`.

#### getBot
v2.2 `public function getBot()`<br>
v3.0 **Supprimée**

L'attribut a été supprimé.

## XmlWriterCustom
Ce n'est pas le but d'un framework d'avoir un système d'écriture d'xml intégré mais celui d'un module puisque ce n'est pas utilisé la majorité des applications.

# Utilisation de la classe Application
C'est dans le but de remplacer la class `Kernel` ainsi que les fichiers `bootstrap.php` et `BFW_init.php` que la class `Application` a été conçu.

Elle a pour but d'initialiser tout le framework.
Il s'agit d'une class utilisant le [design pattern Singleton](https://fr.wikipedia.org/wiki/Singleton_(patron_de_conception)). C'est à dire qu'il n'y a qu'une seule instance possible de la classe. Cela permet tout au long d'une page de toujours avoir la même instance et avoir facilement accès à son instance via la méthode `getInstance`.

## Fonctionnement
### Lors de l'instanciation
Voici la liste des actions effectuées durant la phase d'instanciation :
* Activation du [tampon de sortie](http://php.net/manual/fr/intro.outcontrol.php)
* Initialise les options en mergeant les options données en paramètre avec celles par défaut
* Initialise les constantes liées au framework
* Récupère l'instance de l'autoloader de Composer
* Ajoute les namespaces lié à l'application à l'autoloader de Composer
* Récupère les infos du fichiers de configuration du framework uniquement (ne lit pas ceux des modules)
* Initialise l'objet contenant toutes les informations sur la requête http en cours (informations à vide en mode cli)
* Initialise les sessions
* Initialise le système pour la personnalisation de levée d'erreurs ou d'exception
* Initialise le système de modules
* Définie le tableau listant les actions qui seront fait durant l'appel à la méthode run()
* Force l'envoi d'un header text/html au format UTF-8

### Lors de l'appel à la méthode run()
La liste des actions est surchargeable en modifiant la méthode `declareRunPhases()` via l'héritage.<br>
Voici la liste des actions par défaut effectuées durant l'exécution de la méthode `run` :
* Connexion aux serveurs memcache(d) s'il y en a de définie dans la config
* Lecture de tous les modules présents et génère l'arbre de dépendance utilisé pour chargé les modules dans le bon ordre
* Initialise les modules dit "core". C'est à dire les modules déclaré dans le fichier de configuration pour la clé `modules`.
* Initialise tous les autres modules (dit "app") dans l'ordre de chargement définie par l'arbre de dépendances.
* Si on est mode cli, lecture du paramètre `f` pour lancer le fichier demandé.

Pour chacune de ces actions, une notification est envoyé à tous les [observateurs](https://fr.wikipedia.org/wiki/Observateur_(patron_de_conception)) déclarés.

## Getters disponibles
### getInstance
`public static function getInstance($options = [])`

Permet d'obtenir l'instance courante de la classe.<br>
La paramètre `$options` est uniquement exploité lors de l'instanciation de la classe. Une fois l'instanciation effectué, il n'est plus nécessaire de passer un paramètre puisqu'il ne sera pas lu.

### getComposerLoader
`public function getComposerLoader()`

Permet d'obtenir l'instance du loader de Composer.

### getConfig
`public function getConfig($configKey)`

Permet de récupérer la valeur d'une clé de config présent dans le fichier de configuration du framework uniquement (ne lira pas les autres fichiers de config).

### getOption
`public function getOption($optionKey)`

Permet de récupérer la valeur d'une option utilisée par le framework.
Liste des options et leurs valeurs par défaut :
* `rootDir` : L'équivalent du chemin `/vendor/bulton-fr/bfw/src/class/core/../../../../../../`
* `vendorDir` : L'équivalent du chemin `/vendor/bulton-fr/bfw/src/class/core/../../../../../`
* `runSession` : `true`

### getRequest
`public function getRequest()`

Permet de récupérer l'instance de la classe `\BFW\Request` donnant les informations sur la requête HTTP effectuée.

# Modification sur le fonctionnement interne d'un module
## Fonctionnement en v2.2
En v2.2, le chargement des modules avait lieu dans le fichier `BFW_init.php`.
D'abord était chargé les modules dit "core" (database, template et contrôleur avec routing).
Puis, plus tard dans ce même fichier, était lu tous les modules disponibles et des "temps de chargements" était définies (`modulesLoadTime_Module`, `modulesLoadTime_Visiteur` et `modulesLoadTime_EndInit`). A chaque phases les modules était chargés.

Le chargement des modules consistait à l'inclusions via un `require_once` directement dans le fichier `BFW_init.php`. Ainsi les modules était chargé dans le scope global de l'application et avait accès à toutes les variables qui avait auparavant été définies. Et toutes les variables définies dans le module appartenaient au scope global elles aussi, et étaient donc accessibles de n'importe où.

Utilisé par le système de lecture du module, il existait en v2.2 deux moyens de définir les données d'un module. Soit avec un fichier php portant le même nom que le module; soit avec un fichier `module.json` définissant toutes les infos.
Dans le cas d'un fichier php, il fallait appeler `$Modules->newMod` puis définir le module et ses informations pour le chargement (nom, priorité, dépendances, etc).

## Fonction en v3.0
En v3.0, la notion de module "core" et "app" existe toujours afin d'être certain de charger les modules nécessaire au bon fonctionnement (par exemple la connexion sql) soit chargé avant les autres.<br>
Les modules core sont ceux définie dans le fichier de configuration du framework pour la clé "modules".<br>
Les modules "app" sont tous chargés au même moment. Il n'y a plus de notion de charger avant la définition d'une classe système ou non. L'ordre est définie via un [arbre de dépendances](https://github.com/bulton-fr/dependency-tree) qui se base sur les informations `priority` et `require` du fichier de définition du module.

A la différence de la v2.2, seul la définition via le fichier `module.json` est possible en v3.0. Son emplacement (dans le dossier déclaré comme "src" sur le fichier d'installation) et son format n'ont pas changés.<br>
Tout est maintenant géré par la classe `Module` dont il existe une instance par module présent dans le dossier des modules.<br>
Cette classe se charge de lire le ficher `module.json` afin d'obtenir les informations utiles à la génération de l'arbre de dépendances. Elle charge aussi le(s) fichier(s) de configuration du module via la classe `Config` dont il est possible de récupérer l'instance et d'avoir accès aux différentes configurations du module.

En revanche, la manière de charger le module à complètement changé.<br>
Le module est maintenant chargé dans une [closure](http://php.net/manual/fr/functions.anonymous.php). Ce qui veux dire que le fichier initialisant le module (déclaration "runner" dans le fichier `module.json`) n'est plus appelé dans le scope global. Il n'a donc plus accès à toutes les variables déclarées avant et ses variables ne seront pas disponibles depuis l'extérieur du module.<br>
Dans le cas où il y a absolument besoin de récupérer une variable depuis le scope global, il est possible d'exploiter la variable php [`$GLOBALS`](http://php.net/manual/fr/reserved.variables.globals.php).

Deux variables sont cependant accessible par le fichier initialisant le module. Il s'agit des variables
* `$runnerFile` : Il s'agit du chemin vers le fichier initialisant le module.<br>
Cette variable est présente afin de pouvoir inclure le fichier en question.
* `$module` : Instance de classe `Module` correspondant au module qui est chargé.

Du fait que la classe `Application` soit une classe sous le design pattern singleton; il est tout à fait possible de récupérer son instance via la méthode `getInstance` et de l'exploiter si besoin.

Pour un exemple d'utilisation, il y a le [fichier d'initialisation](https://github.com/bulton-fr/bfw-hello-world/blob/master/src/helloWorld.php) du module "bfw-hello-world" utilisé par les tests d'installation.
