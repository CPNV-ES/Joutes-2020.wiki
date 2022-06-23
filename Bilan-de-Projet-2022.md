    Document : Bilan du projet 
    Projet : Joutes 
    Auteurs: Noah Delgado, Anthony Bouillant, Robiel Tesfazghi

# Bilan du projet en juin 2022

## Apport techniques

### Seeder
des modification on été faites dans les seeders pour permettre de seed la base de donné sans donnée de test en cas de déploiement en production. 
* Séparation des seeders de données de test et des seeders natif
* Création d'une architecture de dossier visant à séparé les natifs et ceux de test
* Création d'un seeder global permettant d'appeler les seeders voulu selon l’environnement définit dans le .env

## Fonctionnalités ajoutées

### Événement
#### M'inscrire à un événement 
* Lorsqu'un participant, Organisateur ou Gestionnaire est connecté sur la page d'accueil, cette dernière propose de s'inscrire aux événements qui sont dans l'état ‘inscriptions’ et dont l'utilisateur n'est pas encore inscrit.
* Lorsque la proposition d’inscription est cliquée, l’application demande à l'utilisateur de choisir son rôle entre `participant` ou `Gestionnaire`. Une fois le choix effectué, l'utilisateur retombe sur la page d’accueil comme déjà inscrit.
* Lorsqu'aucun événement n’est dans l'état ‘inscriptions’ et que l'utilisateur n'est pas déjà inscrit à un événement actuel, la page d’accueil indique qu’il n’y a aucun événement prévu
* Lorsqu'un événement est dans l'état ‘inscriptions’ ou ‘en cours’ et que l'utilisateur y est déjà inscrit, la page d’accueil indique qu'il est déjà inscrit et sous quel rôle (participant ou gestionnaire)
* La page d’accueil montre les événements ‘Terminés’ auxquels l'utilisateur a participé.
#### Vérifié l’inscription de toutes
* Lorsque un organisateur est connecté un bouton "Nombre d'inscription: xxx" est visible sur un événement en inscription.
* Le bouton "Nombre d'inscription:xxx" indique un pourcentage d'inscription.
* Lorsque le bouton est cliqué la page de status d’inscription est affiché.
* La page status d’inscription affiche la liste de toutes les classes connu de l'application et liste les élèves de chaque classe(trié par nom de famille).
* la liste affiche également le status d’inscription de chaque élève. 
#### Afficher les matches à venir
* Lorsque un organisateur est connecté un bouton "Affichage Kiosque" est disponible dans la page de détail d'un événement en cours.
* Lorsque le bouton est cliqué la page de carrousel des tournois est affiché
* La page affiche un carrousel de tournois ayant au moins une poule dans l'état "Prête" ou "En cours"
* Les pages du carrousel contiennent le nom l'état et les matches de chaque pool dans l'état "Prête" ou "En cours" du tournoi en question
* Les matches sont regroupé par pool et sont listé seulement si ils n'ont pas de score inscrit et sont trié par ordre chronologique
* L'heure, les équipes participante ainsi que le terrain sont affiché pour chaque matche.
* Si l'heure d'un match est passé et que le match le précédant sur le même terrain n'a pas de score inscrit, il devient alors rouge pour indiqué le retard (le précédant). 
#### Voir mon programme
* Lorsqu'un participant est connecté, un bouton "Mon Programme" est disponible dans la page d’un événement auquel le participant est inscrit
* Lorsque le bouton est cliqué, le participant est rediriger sur une page affichant les tournois auxquels il est inscrit (au travers d’une équipe). Pour chaque tournoi, sont affichés les heures de début et fin, ainsi que le nom de son équipe.

### Equipe
#### Créer une équipe
* Lorsqu'un participant est connecté, un bouton "Créer une équipe" est disponible sur la page d'un tournoi faisant partie d'un événement en préparation.
* Lorsque le bouton est cliqué, le participant est redirigé vers une page pour saisir un nom d'équipe . le nom de l'équipe doit comporter plus de 4 caractères et n'existe pas encore dans l'application.
* Lorsque la nouvelle équipe est soumise, le participant revient à la page du tournoi, visible et un message (flash) confirme la création.
* Lorsque la création de l'équipe est soumise au formulaire avec un nom qui n'a pas passé la critique requise, le participant revient à la page du tournoi et un message (flash) indique le rejet.

#### Finaliser mon équipe
* Lorsqu'un participant est capitain, un bouton "Complète" est disponible sur la page de détail d'une équipe en formation.
* Lorsque le bouton est cliqué, le participant reçoit un message de confirmation instantané et la page indique que l'équipe est en attente de validation.

#### Valider les équipes
* lorsqu'une équipe a été validée par un organisateur, elle contient une checkmark dans la colonne Valid.
* lorsqu'une équipe est complète, le capitaine de l'équipe annonce que l'équipe est complète en cliquant sur une checkmark dans la colonne complète.
* lorsqu'une équipe a été annoncée complète par son capitaine, elle contient une coche dans la colonne 'Complète'. 
* lorsqu'une équipe annoncée complète mais non validée contient deux boutons : Valider et Refuser : dans sa colonne 'Valide'.
* Lorsque l'organisateur clique sur le bouton 'Valider', l'équipe est validée et un message confirme le succès de l'opération.
* Lorsque l'organisateur clique sur le bouton 'Refuser', un message confirme le succès de l'opération, l'équipe n'est pas validée et son statut 'Complet' est annulé.

#### Team creation
* Lorsqu'un participant crée une équipe, il devient automatiquement le capitaine.
* Lorsqu'un participant est connecté, un lien est disponible dans sur la page d’un tournoi pour accéder à la "page de l'équipe" .
* Lorsque le bouton est cliqué, le participant est rediriger sur une page d’information des membres de l'équipe.
* Lorsqu'un participant est capitaine, un bouton 'check' est disponible sur le côté de chaque membre pour choisir le prochain capitain.
* Lorsque le capitain choisit le prochain capitaine, il devient un simple membre et reçoit un message de confirmation instantané et la page montre que le capitaine de l'équipe a changé.

### Poules
#### Générer des matches
* Les matches sont générés avec l'algorithme "round robin" : https://nrich.maths.org/1443
 * Lorsqu'un organisateur est connecté sur la page d'un tournoi qui appartient à un événement "en préparation" ou "en enregistrement". Un bouton "générer les matches" est présent sous chaque poule 'en préparation' qui n'a aucun match planifié
* L'action du bouton "générer les matches" redirige vers la page de détails de la poule, qui affiche les différents matches générés
* Lorsque la poule est créée avec le mode "Matches simple", la génération des matches fait affronter chaque équipe fictive une fois, et cela, de la manière la plus équitable possible. (ex. pas d'équipe qui joue 3 fois d'affilée
* Lorsque la poule est créée avec le mode "Aller-retour", la génération des matches fait affronter chaque équipe fictive deux fois, et cela, de la manière la plus équitable possible. (ex. pas d'équipe qui joue 3 fois d'affilée ...)
* Lorsque 6 équipes sur 8 sont connues nommément, mais que personne n'est inscrit pour l'instant en tant qu'équipe 7 et 8, la génération des matches en phase 1 utilise les noms concrets et fictifs.
* Lorsque les équipes des poules de phase N>1 sont toujours inconnues au moment de planifier les matches, la génération des matches utilisent les noms fictifs construits sur le modèle _rang_ de _poule_. 
#### Assigner les participants
* Lorsque le nombre d'équipes inscrites à un tournoi atteint le nombre maximum d'équipes du tournoi, le bouton pour ajouter une équipe n'est plus proposé.
*  lorsque l'inscription au tournoi est terminée, l'organisateur peut assigner ces équipes à des pools différents. 
   - en sélectionnant chaque équipe et en sélectionnant une poule
   - assigner ces équipes au hasard
* Lorsque la poule est terminée, un bouton "Terminer le pool" est avaiIable sur la page.
* Lorsque le bouton est cliqué, la liste des équipes de la phase supérieure de la poule affiche les noms réels des équipes au lieu de l'original "<pool> de <rank>".

### Administratif 
#### Gérer les rôles
* Redéfinition des rôles au sein du projet :
`ADMIN => Administrateur`
`GEST => Gestionnaire`
`PART => Participant`
`ORG => Organisateur`
* La page de rôles (/roles) supprimés du projet car devenu inutile
* Lorsqu'un administrateur est connecté sur la page des personnes (/users), une colonne rôle permet de modifier le rôle global d'un utilisateur.
* Pour un utilisateur qui a participé à plusieurs événements, la colonne ‘Participations’ montre les participations l’une sous l’autre avec: `L'événement`
`Le rôle spécifique de cet utilisateur durant cet événement`
* Dans la page des personnes (route ‘/users’), avec un événement qui est dans l'état ‘Inscriptions’ ou ‘En cours’ listé dans la colonne ‘participations’, le rôle spécifique de cet utilisateur durant cet événement est dans une dropdown list
* Lorsque l'administrateur change le rôle spécifique dans la colonne, "participations" , le nouveau rôle est enregistré et un message de confirmation est affiché.

## Bilan de la marche du projet
Le projet, c'est globalement bien déroulé de très grand apport technique ont été apporté ainsi qu'énormément de fonctionnalité technique permettant à l'application d'être plus fonctionnel que jamais. La dette technique du projet a été le plus gros facteur de ralentissement du projet, car malgré un travail acharné pour rattraper celle-ci, elle ralentissait forcément la progression de par son omniprésence. Le fonctionnement et la répartition du travail grâce à iceScrum à permis à chacun de travaillé indépendamment et à répartir la charge de travail de manière égale.

## Améliorations Possibles
#### Appel à l'API
Pour le bien de la vérification de l’inscription de toutes des appels à l'API de l'intranet on été mis en place. l'implémentation actuel fais que pour chaque événement affiché l'appel de récupération des étudiants est effectué ce qui pourrait avoir comme effet de ralentir l'application.
Pour remédié à ce problème il faudrait faire cette appel une fois et gardé le résultat stocké d'une quelconque manière en local et le mettre à jour uniquement en cas de modification des classes dans l'application.

#### Migrer sur la version 9 de laravel
Migrer sur la dernière version de laravel afin de bénéficier des derniers avantages.

#### Amélioration générale
* Optimiser le temps de chargement du login et de la page d'accueil
* Supprimer les query builders
* Faire respecter les formes normales en base de données
* Mise à jours de Bootstrap

## A faire
- la feature/poules est terminée, mais le composant de pool 'resources/views/components' dans la branche develop est refactorisé donc vous 
  devez modifier le composant de pool dans la branche feature/poules avant de fermer la feature afin qu'il n'y ait pas de conflit de merge.

- La génération des matches crée uniquement les matches mais ne prends pas en compte les temps entre chaque matches, ni les terrains. Il faut donc préciser une durée des matches et revoir l'algorithme afin qu'il assigne différents terrains.
