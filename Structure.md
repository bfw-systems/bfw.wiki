Voici la structure du framework
* configs : Les fichiers de configuration du framework et des modules
* controllers : Les fichiers correspondant au contrôleur (MVC)
* modeles : Les différents modèles SQL (MVC)
* modules : Les différentes modules à charger pour l'application
* vendor : Composer (le nom du dossier peut changer via la configuration de composer)
* view : Les vues (MVC)
* web : Tout ce qui est accessible sur le projet. Par exemple les assets.

Lors d'une installation par défaut, 3 fichiers sont créé : 
* .htaccess : Mit à la racine, il permet de rediriger toutes les requêtes vers le fichier /web/index.php
* web/index.php : Reçoit toutes les requêtes entrantes et appel le framework
* configs/bfw-config.php : Le fichier de configuration du framework
<br><br>

#### Le fichier web/index.php
Ce fichier nécessite plus de détail.<br>
De base, sont contenu est très simple : 
```php
<?php
//--- Config pour le kernel BFW ---
//Si besoin.
//--- Config pour le kernel BFW ---

require_once('../vendor/bulton-fr/bfw/src/bootstrap.php');
```

Il permet de définir des configurations pour le framework avant son initialisation.<br>
Ceci peut être utilisé par exemple pour redéfinir le `$rootpath` si le dossier `/vendor` est un lien symbolique. Le framework cherchant sont chemin par rapport au dossier vendor, si le vendor est un lien symbolique, le framework se perd. Redéfinir le `$rootpath` dès le départ permet de lui indiquer clairement le chemin vers la racine du projet.

Ensuite vient le require afin de lancer le framework.