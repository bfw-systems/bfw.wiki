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
@TODO

# Modification sur le fonctionnement interne d'un module
@TODO

...