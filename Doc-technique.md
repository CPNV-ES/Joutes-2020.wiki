# Documentation technique
Ce document centralise des informations techniques utiles aux développeurs de l'application.
## Contexte
Cette application sera utilisée par les professeurs de sport lors des joutes sportives de fin d'année. Elle sert à organiser plusieurs tournois lors d'un évènement. Les élèves peuvent s'inscrire à des équipes créées lors d'un évènement. Il y a aussi une gestion des roles d'utilisateurs.
## Application actuelle
Joutes est hébergé sur [SwissCenter](https://joutes.mycpnv.ch). Le développement se fait en local. Lors d'une release sur master, il faut déployer l'application avec capistrano comme expliqué dans le Readme.
## Base de donnée
[Lien vers la doc de la db](https://github.com/CPNV-ES/Joutes-2020/wiki/Database)
## Outils utilisés
### Mix
Mix est une surcouche de webpack qui permet de gérer les assets facilement, il est fourni dans l’installation de base de Laravel, et propose une configuration par défaut prévue pour être utilisée avec les vues blade.

Mix se charge de transpiler tous les assets utilisés côté client de l’application (JavaScript et css). Il utilise une configuration par défaut qui suffit à nos besoins, on peut cependant facilement la modifier à travers le fichier webpack.mix.js.

Les fichiers originaux, sont situés dans le dossier resources/assets et sont transpilés par mix dans public/** dépendant du type d’asset.

Le fichier webpack.mix.js décrit exactement quels fichiers sont transpilés vers quelle destination.

Pour lancer la génération des assets il existe 3 commandes à taper à la racine du projet:

* npm run dev transpile pour le développement (avec sourcemaps)
* npm run watch retranspile automatiquement à chaque modification de fichier
* npm run prod transpile pour la production (minifié et nommé avec un hash)
* La configuration de base de mix utilise plusieurs modules webpack qui permettent : 

JavaScript
* Utiliser le standard de code ES63
* Utiliser les imports de modules (à la node.js)
* Réécriture des urls (pour charger les modules node js)

SASS
* Réécriture des urls ( ~ permet des charger un module .js)
### Composer
Composer est un logiciel gestionnaire de dépendances libre écrit en PHP. Il permet à ses utilisateurs de déclarer et d'installer les bibliothèques dont le projet principal a besoin.

### Npm
npm est le gestionnaire de paquets officiel de Node.js.
## Technologies utilisées
* Laravel / Blade / Php
* JS / jQuery
* SCSS


## Installation
[Doc d'installation](https://github.com/CPNV-ES/Joutes-2020/wiki/Proc%C3%A9dure-d'installation)
## Pratiques appliquées
Les conventions classiques de laravel ont été appliquées. Rien de spécial n'est à relever.
## Définitions
### Pool
Groupe d'équipes qui vont s'affronter dans des matches jusqu'à obtention d'un classement final.
Une pool est dans l'un des quatre états suivants:
1. Préparation: on est en train de définir ses participants, horaires, matches, etc...
2. Prête: on peut la visualiser mais sans rien modifier
3. En cours: on peut introduire des résultats de match
4. Terminée: on peut la visualiser mais sans rien modifier, le classement est définitif
### Participants à une pool
Il faut distinguer deux types de participants:
1. **Concret** : une des équipes inscrites au tournoi, dont on peut afficher le nom dans le planning des matches et le classement
2. **Abstrait** : une équipe qui ne sera identifiée que quand le classement des poules de la phase précédente sera définitif. Exemple: une poule de quatre équipes en phase 2 regroupe le premier et le deuxième de deux poules de la phase 1
Les participants d'une poule sont définis par la table `contenders`, qui est définie comme suit:
```
id,int(10) unsigned,NOT NULL
pool_id,int(10) unsigned,NOT NULL
team_id,int(10) unsigned,NULL
pool_from_id,int(10) unsigned,NULL
rank_in_pool,int(11),NULL
``` 
mode_id,int(10)
- `pool_id` est la clé étrangère qui place le participant dans une poule
- Si le participant est abstrait, alors:
  - `team_id` est nul
  - `pool_from_id` identifie la poule de la phase précédente d'où viendra le participant concret
  - `rank_in_pool` dit le combien-tième du classement de cette poule sera le participant concret
- Si le participant est concret, il est identifié par `team_id` 

Exemples:
1. `id`=19, `pool_id`=4, `team_id`=82  => Le participant 19 est concret (équipe 82), il est inscrit à la poule 4
2. `id`=122, `pool_id`=12, `team_id`=null, `pool_from_id`=4, `rank_in_pool=2`  => Le participant 122 est abstrait, ce sera le 2ème du classement de la poule 4
3. `id`=122, `pool_id`=12, `team_id`=82, `pool_from_id`=4, `rank_in_pool=2`  => Quelque temps plus tard, le participant 122 est devenu concret, c'est l'équipe 82, qui s'est classée 2ème de la poule 4

### Évènement
Groupe d'équipes qui vont s'affronter dans des matches jusqu'à la fin de tous les évènements.
Un évènement est dans l'un des quatre états suivants:
1. Préparation: on est en train de définir ses tournois, horaires, matches, etc...
2. Inscription: les participants peuvent créer des équipes dans les tournois qu'ils veulent et si inscrire.
3. En cours: on peut introduire des résultats de match
4. Terminée: on peut la visualiser mais sans rien modifier, le classement est définitif


### Différents états de l'application

Il y a deux diagrammes d'état.
* Un pour l'événement et un pour les pools. 
* Les deux dépendent l'un de l'autre.
* On ne peut pas passer une pool en "Ready" tant que l'évenement n'est pas lui même "En cours". 
* De même pour l'évenement : il ne peut pas être en état "Terminé" tant que toutes les pools ne sont pas dans l'état "Terminée".

![état des évenements](https://github.com/CPNV-ES/Joutes-2020/blob/master/docs/application_states.png)




