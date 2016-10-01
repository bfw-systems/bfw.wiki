(The v2 is commented in french only. So the upgrade doc is in french too).

La version 3.0.0 du framework sortira bientôt; et dans le but de simplifier la migration des applications souhaitant passer sous la dernière monture du système, voici un petit guide.

La v3.0.0 étant une mise à jour majeure, de nombreux bc-break sont présent.<br>
À cause du nombre d'utilisateur assez limité en v2, j'ai pris le partie de ne pas faire de rétrocompatibilité avec la v2 pour les bc-break.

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
Dans le but d'une meilleurs organisation des dossiers, l'architecture des dossiers à changer.<br>
Un script pour le déplacement automatiquement les dossiers et fichiers vers la nouvelle architecture sera mit en place.

v2.2 | v3.0
---- | ----
![v2.2 tree](http://img.bulton.fr/github/bfw-tree-v2.2.png) | ![v3.0 tree](http://img.bulton.fr/github/bfw-tree-v3.0.png) 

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
@TODO

...