Il s'agit ici d'expliquer la procédure d'installation habituelle d'un module. Cependant il est recommandé de se fier à la procédure expliqué par le module concerné si elle est différente.
<br><br>
Il s'agit de passer via composer.<br>
Normalement vous l'avez déjà récupéré pour installer le framework.

Dans le fichier `composer.json`, il s'agit d'ajouter la ligne correspondante.
Par exemple : 
```json
{
    "require": {
        "bulton-fr/bfw": "@stable",
        "bulton-fr/bfw-mon-module": "@stable"
    }
}
```
De lancer l'installation via composer 
```
php composer.phar install
```

Puis, afin de charger le module dans le dossiers modules et de lancer le système d'installation propre au module
```
./vendor/bin/bfw_loadModules
```