Voici une liste des différentes classes présentes dans le framework.

# Date
La classe Date hérite de la classe `DateTime`.<br>
Dans les exemples qui suivront, `$Date` sera l'instance de classe Date.
 
`$Date->getSql()` : Renvoi la date dans un format correspondant à ce qu'attends un champ datetime sur mysql.

Il est possible en utilisant `$Date->getSql(true)` d'obtenir un tableau qui renverra sur la clé 0 la partie date et sur la clé 1 la partie time.

`$Date->lstTimeZone()` : Renvoi une liste de toutes les TimeZone disponibles.<br>
`$Date->lstTimeZoneContinent()` : Renvoi la liste des continents disponibles dans les TimeZones.<br>
`$Date->lstTimeZonePays($continent)` : Renvoi la liste des pays disponibles dans les TimeZones pour un continent donné en paramètre.<br>
`$Date->setZone($timezone)` : Modifie le TimeZone de l'objet DateTime.

`$Date->aff_simple($tout, $minuscule)`<br>
Cette méthode renvoi la date dans un format compréhensible par l'homme.<br>
Le premier paramètre (`$tout`) indique si on renvoi toute la date (date et time) ou seulement la date.<br>
Le second paramètre (`$minuscule`) indique si toute la date doit être en minuscule ou pas. Sinon la première lettre sera mise en majuscule.

Cette méthode peut renvoyer : 
```
$tout == 1

Il y a 1s ou il y a 1s
Il y a 1min ou il y a 1min
Il y a 1h ou il y a 1h
Hier à 00:00 ou hier à 00:00
Le 00/00 à 00:00 ou le 00/00 à 00:00
Le 00/00/0000 à 00:00 ou le 00/00/0000 à 00:00 (si l'année n'est pas la même)
```
```
$tout == 0

Il y a 1s ou il y a 1s
Il y a 1min ou il y a 1min
Il y a 1h ou il y a 1h
Hier ou hier
Le 00/00 ou le 00/00
Le 00/00/0000 ou le 00/00/0000 (si l'année n'est pas la même)
```
Ainsi que `Maintenant` ou `maintenant` si c'est à l'instant même et qu'importe la valeur de `$tout`

# Form
Cette classe permet créer un token et de le vérifier.

Un token est une valeur, mise dans un champ de type hidden, permettant de vérifier que les données envoyées en post viennent bien du formulaire et non d'un robot qui ne serait pas passé par la page du formulaire.

Lors de l'instance de la classe `Form`, il doit être mis en paramètre l'id du formulaire (ou un id permettant de l'identifier).
```php
$MyForm = new Form('idDeMonForm');
```
La méthode `$MyForm->create_token()` renvoi un token. Il s'agit d'une chaîne de caractère.<br>
La méthode `$MyForm->verif_token()` permet de vérifier si le token est bon. Il renvoi un booléen.

# Ram
Cette classe utilise un serveur memcache permettant ainsi de stocker des informations directement dans la ram. Attention cependant des variables de type ressources ne peuvent y être stocké.

Si l'extension php memcache n'est pas installé il n'est pas possible d'utiliser cette classe.<br>
[Une issue](https://github.com/bulton-fr/bfw/issues/57) est en cours pour permettre d'utiliser d'autres classe php telle que `php_memcached`.

L'instance de cette classe est créé par le système. L'instance est disponible avec la variable $Memcache. 

La méthode `val($cle, $data, $expire)` permet de lire et de stocker une valeur.<br>
Par défaut elle récupère une donnée, mais si la clé n'existe pas, via les second et troisième paramètre elle stocke la valeur sur le serveur memcache puis la renvoie.<br>
Le premier paramètre est la "clé". Il s'agit d'une sorte d'id qui permettra par la suite d'identifier la valeur (tel un nom de variable).<br>
Le second paramètre est la donnée à stocker.<br>
Enfin le troisième paramètre est la date d'expiration. Par défaut cette valeur est mise à 0 ce qui signifie qu'elle ne disparaitra jamais. Sinon il s'agit du temps soit en timestamp soit en seconde à partir de la date d'aujourd'hui. Il s'agit du temps durant lequel la clé existera sur le serveur memcache. Une fois ce temps expiré la valeur est supprimé du serveur memcache.

Exemple :
```php
$Memcache->val('maintenant', time());
$Memcache->val('user1', array('id' => 1, 'pseudo' => 'bulton'));
$Memcache->val('infocpu', '/proc/meminfo');
```

La méthode `maj_data($cle, $data, $expire)` permet de mettre à jour la valeur d'une clé.<br>
Le fonctionnement est identique à la méthode val();

La méthode `if_val_exists($cle)` permet de vérifier si la clé $cle existe. Renvoie true ou false.<br>
La méthode `maj_expire($cle, $expire)` permet de modifier la date d'expiration de $cle. $expire fonctionne exactement pareil que pour la méthode val();<br>
La méthode `delete($cle)` permet de supprimer la clé $cle du serveur memcache.

# Visiteur
La classe Visiteur permet d'obtenir plein d'informations sur le Visiteur. L'instance de la classe s'obtient via `$Visiteur`.<br>
Cette classe est basée sur le code créé par Minimix.

`$Visiteur->getBot()` : Permet de savoir s'il s'agit d'un robot, et si oui lequel<br>
`$Visiteur->getHost()` : L'host du visiteur<br>
`$Visiteur->getIp()` : L'ip du visiteur<br>
`$Visiteur->getLangue()` : La langue du visiteur (exemple : "Français")<br>
`$Visiteur->getLangueInitiale()` : Les initiales de la langue du visiteur (exemple : "fr")<br>
`$Visiteur->getNav()` : Le navigateur utilisé par le visiteur<br>
`$Visiteur->getOs()` : Le système d'exploitation du visiteur<br>
`$Visiteur->getProviens()` : L'url d'où vient le visiteur<br>
`$Visiteur->getUrl()` : L'url actuelle

Il existe aussi une gestion des proxy, malheureusement, le résultat est très variable/approximatif.

# XmlWriterCustom
Il s'agit d'une classe écrite à l'origine par Simon Willison. Je l'ai remise à jour pour php5.<br>
Cette classe permet de générer un document xml facilement.

Prenons en exemple le document xml suivant :
```xml
<?xml version="1.0" encoding="utf-8"?>
<users>
    <user id="1">
        <pseudo>bulton</pseudo>
        <mdp val="toto"  />
    </user>
    <user id="2">
        <pseudo>admin</pseudo>
        <mdp val="toto" />
    </user>
</users>
```

Pour générer ce fichier avec la classe, il faut utiliser le code php suivant : 
```php
<?php
$xml = new XmlWritter_custom;
$xml->push('users');
$users = array(array('id' => 1, 'pseudo' => 'bulton'), array('id' => 2, 'pseudo' => 'admin'));
foreach($users as $user)
{
    $xml->push('user', array('id' => $user['id']));
    $xml->element('pseudo', $user['pseudo']);
    $xml->emptyelement('mdp', array('mdp' => 'toto'));
    $xml->pop();
}

$xml->pop();
echo $xml->getXml();
```

Ainsi comme vu dans l'exemple<br>
`push($nom, $attribut);` permet de créer une balise<br>
`pop();` permet de fermer la dernière balise ouverte avec push.<br>
`element($nom, $content, $attribut);` Permet de créer un élément simple<br>
`element_cdata($nom, $content, $attribut);` Permet de créer un élément simple avec ![CDATA<br>
`emptyelement($nom, $attribut);` permet de créer un élément auto-fermant<br>
`getXml();` retourne le xml généré

`$nom` est le nom de l'élément
`$content` est le contenu de l'élément
`$attribut` sont les attributs de la balise.