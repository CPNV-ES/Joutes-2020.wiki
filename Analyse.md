    Document : Bilan du projet v1.0
    Projet : Joutes 
    Dernière modification: 17 juin 2021
    Auteurs: Zaïd Schouwey, William Hausmann, Cyril Goldenschue

## Fonctionnalités 2020

[Fonctionnalités 2020](Fonctionnalité-actuelle)

# Bilan du projet en juin 2021

## Fonctionalités ajoutées

### Ergonomie
#### Ajustement de l'ergonomie du site
- Changement des couleurs.
- Utilisation du même format pour tous les boutons.

### Inscription
#### Authentification
- On peut se connecter à l'application avec son compte Azure du CPNV.
- Les droits sont par défaut tous les mêmes (student)
- On peut se déconnecter.


### Événement
#### Création d'un événement
- L'administrateur peut créer un événement depuis la page principale.
- Pour créer un événement il faut un titre et une image.
- Drag and drop de l'image pour une utilisation facilitée.
    - Les seules extensions acceptées sont .png, .jpg, .jpeg.
    - Peu importe la taille de l'image elle est redimensionnée pour aller dans la zone d'affiche de l'image lors du listage des événements.

#### Changement d'état
- Un bouton permet de passer à l'état suivant avec une confirmation car c'est une action irréversible.

### Tournois
#### Duplication de tournois
- On peut choisir de dupliquer un tournoi déjà existant depuis la page de création de tournois.
- Les tournois à dupliquer sont visibles par rapport au sport qui est sélectionné.
- Les équipes, les parties et les résultats ne sont pas dupliqués avec le tournois

#### Page d'accueil du tournois
- La liste des équipes inscrites a été supprimée dans la partie "visualisation".
- Changement du style du tableau d'affichage.
- On peut voir dans quelle poule provient une équipe en survolant la cellule contenant le nom de l'équipe dans le tableau.

### Poules
#### Fermeture d'une poule
- On peut fermer une poule avec un bouton sur la page de visualisation du tournoi.
- Le bouton est activé quand tous les matches ont un score inséré et que l'état de la poule est "en cours".
- Le bouton est désactivé quand les conditions ne sont pas réunies.

#### Amélioration de l'édition d'une poule
- On peut changer le nom de la poule quand elle est "en préparation".
- On peut supprimer la poule quand elle est "en préparation".
- On peut passer à l'état suivant quand on a complétement rempli la poule grâce à un bouton.
- Il est possible de retourner sur page d'accueil du tournoi avec le bouton de retour en arrière.

#### Gestion des matches
- Quand la poule est dans l'état "En préparation" il est possible d'ajouter
- Quand un match est créé on peut choisir quelles équipes s'affronteront ainsi de l'heure du match et le terrain.
- Lors d'ajouts, d'édition ou de suppression il est possible de sauvegarder les modifications, avec un bouton, pour appliquer ces modifications.
- Pour supprimer les matches il est possible d'en sélectionner plusieurs en même temps puis de sauvegarder les modifications.

#### Changement d'état
- On peut changer d'état si les conditions sont réunies pour grâce à un bouton en haut de la page.
- On ne peut pas retourner dans un état précédent, il faut donc faire attention quand on change l'état de la poule.

### Utilisateurs
#### Affichage
- Depuis la page d'accueil du site et en étant connecté en tant qu'administrateur, il est possible de voir un onglet "Personnes".
- Dans l'onglet "Personnes" une liste des utilisateurs s'étant déjà connectés est affichée.
- On peut voir le nom, prénom, rôle d'une personne ainsi que les équipes et les événements où un utilisateur a participé.
- On peut rechercher un utilisateur dans la liste.
- On peut trier la liste par colonne.

#### Gestion
- On peut modifier le rôle d'une personne depuis la page "Personne".
- On peut sélectionner plusieurs personnes puis cliquées sur le bouton "Supprimer" qui est apparu en haut de la liste pour supprimer les utilisateurs.

### SwissCenter
#### Déploiement
- Mise en place du projet sur Swisscenter (joutes.mycpnv.ch)

### Matches
#### Insérition d'un score
- On peut insérer un score depuis la page de détails de la poule quand elle est dans l'état "en cours".
- Un bouton permet de sauvegarder les scores insérés.
- Lors de la sauvegarde les rangs sont mis à jour et la page est rafraichie.



## Bilan de la marche du projet

Le projet s'est globalement bien déroulé, la communication en équipe était claire et tous les membres étaient informés de l'avancement des tâches du projet.

Les tâches étaient distribuées en fonction du travail fini précédemment. Par exemple quelqu'un travaillait sur les poules, il récupérait alors une autre tâche liée aux poules. L'équipe a décidé que chaque personne se spécialiserait dans un type de donnée (poule, tournois, user, etc.) pour être plus productif. Chaque personne partageait son travaille lors des daily meetings ou des reviews ce qui a permis à l'équipe d'avoir des connaissances dans d'autres domaines que le sien.

Ainsi, une personne en difficulté pouvait toujours demander de l'aide à ses collègues même s'ils sont moins calés sur le sujet.


## Améliorations possibles

- Définition d'une charte graphique
    - Actuellement les couleurs des boutons/fonds ne sont pas claires il serait bien de créer une charte graphique pour que ces informations soient définies.

- Inscription
    - Pour le moment il est possible de se connecter sur le site, mais il n'est pas possible de s'inscrire à un tournoi.
    - Il faudra ajouter cette fonctionnalité pour que projet soit utilisable pour les futures joutes.

- Création d'équipe
    - Il faudrait ajouter une fonctionnalité permettant de créer une nouvelle équipe
    - Il faudrait aussi pouvoir rejoindre une équipe tant qu'elle n'est pas complète.
    - La taille de l'équipe est réglée automatiquement par le tournois où l'équipe est créée.

- Visionnage
    - Il faudra faire une fenêtre permettant de voir l'ordre des matches pour une poule. Cette fenêtre serait affichée sur un écran de télévision.

- Gestion des anciens élèves
    - Si un élève termine le CPNV il est supprimé des étudiants il faudra que cet élève soit supprimé de la base de données du site en même temps.

- Onglet "Tournois"
    - Actuellement l'onglet "Tournois" affiche tous les tournois existants.
    - Nous proposons de transformer cet onglet en "Mes tournois" il afficherait les tournois où l'utilisateur connecté voit tous les tournois où il participe.

- Visionnage des équipes dans une poule
    - Il faudra faire une maquette pour l'affichage des équipes par classement.
    - Nous proposons:
        - De fusionner la colonne "classement" à "équipe" pour garder une table large.
        - De mettre le classement devant le nom de l'équipe.
        - De ne pas afficher les classements avant que la poule soit "en cours".
        - De mettre le mot "horaire" à la place de "commence à" dans l'en-tête du tableau.
        - De mettre le format suivant pour le nom de la poule : "1 - A" ce qui correspond à "numéro de phase - nom de la poule".

- État événement/poule
    - Il faudra ajouter dans le modèle des poules et des évènements des fonctions permettant d'avoir un retour de l'état actuel.
    - Ces fonctions permettraient d'ajouter des fonctionnalités en rapport à l'état de l'événement ou de la poule.

- Protection des routes
    - Il faut ajouter des protections aux routes car actuellement elles sont sans défense ce qui permet à un utilisateur malveillant d'accéder à des fonctionnalités qu'il n'est pas censé voir.
