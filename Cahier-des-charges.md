# Parcours Biodiversité

## Description du contexte du projet

Une équipe de passionné de la nature voudrait sensibiliser le plus grand nombre de personnes à la biodiversité de Louvain-La-Neuve. Ils désireraient mettre en place un moyen de mettre en valeurs toute la richesse et la beauté de la biodiversité de Louvain-La-Neuve.

A ce jour, La ville de LLN dispose seulement d’un parcours touristique à travers des QR codes pour découvrir la ville. Il serait donc intéressant de compléter celui-ci par un parcours Biodiversité mettant en valeurs ses arbres, ses oiseaux, … En bref l’écosystème représentant si bien la ville de Louvain-La-Neuve.

 
## Les objectifs du projet

L’objectif principal poursuivi par ce projet est d’implémenter une balade interactive depuis un smartphone en vue de découvrir la biodiversité de Louvain-la-Neuve.
 De plus l’aspect d’un développement vert (Green It) devra se refléter au fil de ce projet. 

Différentes balades seront définies selon différents critères comme le temps à y consacrer, le quartier de la ville à visiter, la catégorie qu’il souhaite découvrir (plantes, protection, mammifère) afin de satisfaire le plus grand nombre de personnes. 

Ce parcours pourra être accessible depuis n’importe quels points d’intérêts mis à dispositions. 

La partie applicative consistera donc à donner accès aux ressources de ces points d'intérêts, soit en lecture pour le public soit en écriture pour les gestionnaires du site. Ces ressources seront de types textes informatifs, photos, vidéos, son, etc.
 Tous ces points seront accessibles depuis un service de cartes type OpenStreepMap. 

Le design sera basé selon les critères de l’UCL. Les différents types de contenus du site seront fournis par UCL et son équipe en charge du projet. 

Cette application web se devra être facile d’utilisation via son smartphone afin de fournir une expérience la plus agréable possible. Un système de guidage GPS devra aussi aider les utilisateurs au bon déroulement de leurs promenade.  

## Les contraintes techniques

Différents éléments au développement de ce projet s’apparentent à des contraintes techniques, ou non comme :      

\-    Le temps assez court avant de livrer le produit finit et fonctionnel

\-    Le code design de l’UCL à respecter

\-    S’adapter à la base de données du client ainsi qu’à son serveur

\-    Utilisation de langages informatiques encore non maîtrisés

 
## Descriptions des besoins fonctionnelles

**Priorité n°1 :**   
En tant qu’utilisateur, je veux avoir accès au site internet depuis mon ordinateur.

Cela consiste à développer le front-end en mettant en place la structure principale du site. C’est-à-dire une page "Accueil" contenant une barre de menu et ses différentes catégories, une description du site et du projet (hors base de données).  
Sur cette même page "Accueil", figurera la carte de LLN utilisant l'API OpenStreetMap, un affichage de celle-ci sans les points de repères est pour l'instant suffisant. 
Les catégories seront donc "Accueil", "Parcours", "Points Biodiversités", "Mon compte".  
Chacune de ces catégories sera cliquable et intégré de façon permanente sur le site (hardcodé).

Il s’agit du développement du site vitrine pour l’instant. Voici un schéma plus ou moins représentatif du résultat attendu :   
<p align="center">
   <img size 40% src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/SchemaSiteWeb.png">
<p/>

**Priorité n°2 :**   
En tant qu’utilisateur, lorsque je me rends sur l’application web, j’ai besoin d’avoir accès à la carte (OpenStreetMap) et y voir tous les points de repères.  

Cette carte provenant de l'API OSM, plus précisément leeflet, sera sur la page "Accueil". Chaque points de repères (implémenté dynamiquement via la bdd où sont les coordonnées) sera cliquable et renverra vers la sous-page descriptive du point d’intérêt en question (sous l'onglet "Points Biodiversités").  
Sous chacune de ces sous-pages figurera un bouton "retour" qui renverra sur la page d'Accueil.  
Et inversement, depuis l'onglet "Points Biodiversités" vers la position de ce point sur la carte (sous l'onglet "Accueil").  
La carte de LLN ressemblera à celle-ci:  
<p align="center">
<img size="40%" src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/CarteLLN.png"> 
<p/>
  
**Priorité n°3 :**  
Sous l'onglet "Points Biodiversités", figurera une liste de tous les points de bioversités disponibles. La liste pourra être filtrée selon leurs catégories. La page Points Bio devra ressembler à cet exemple :  
<p align="center">
<img size="40%" src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/PointsBio.jpg">
<p/>
En cliquant sur un point de la liste, un appel à notre API sera faite afin de récupérer toutes les informations nécessaires concernant ce point. 

Appel vers l'API (pour le moment en localhost, prochainement en ligne) : 
* http://localhost:8000/api/pointBiodiversite
* http://localhost:8000/api/parcours
* http://localhost:8000/api/famille

La base de données contiendra 3 tables :  
Concernant la table PointsBio, elle contiendra ces champs-ci : NomScientifique/NomFrancais/IdFamille/IdParcours/Localisation/EcorcesRemarquables(boolean)/  Critere2 (à définir)/lat/lng. A savoir que les données de localisations ne nous ont pas encore été fournies, Nous devons donc aller les chercher toutes une par une.  
Concernant la table Parcours, elle contiendra ces champs-ci :  IdParcours/NomParcours  
Concernant la table Famille, elle contiendra ces champs-ci : IdFamille/NomFamille

A savoir que le contenu multimédia ne sera pas stocké sur la DB mais simplement des liens renvoyant vers la plateforme de streaming (Youtube/Soundcloud).  

**Priorité n°4 :**  
En tant qu’utilisateur, je veux pouvoir choisir une balade prédéfinie depuis mon smartphone ou ordinateur. 

Un onglet « Parcours » doit figurer sur la barre du menu. Cette sous-page « Parcours » contiendra un outil de filtrage. Il y a aura le choix entre le temps de balade, le type de biodiversité à découvrir (animaux, arbres, …) et la distance.

Une liste de parcours prédéfinit qui correspondra au filtrage apparaîtront alors dynamiquement à l’écran. Chaque parcours renvoie vers une page descriptive de celui-ci. 

**Priorité n°5 :**   
En tant qu’administrateur, lorsque je suis sur le site web, je veux avoir accès à tous les points de repères existant et pouvoir les modifier/ajouter/supprimer. 

Cela consiste à développer une interface spécialement pour les administrateurs et leurs donner accès à la gestion de la base de données. Cela se fera à travers des boutons qui feront les requêtes à la base de données. 

**Priorité n°6 :**  
En tant qu’utilisateur, lorsque je scan un QR code je veux avoir accès à la description de cet endroit via mon smartphone, sous la catégories « Point Biodiversité ».

Cela consiste à développer chaque sous page du site principal afin qu’elles soient accessibles via les QR code.
Cette sous page sera "la même" que si l'on essaye d'y accéder via les points de la map ou via la liste des points de biodiversités situé sous l'onglet « Points Biodiversités ». C'est à dire même redirection pour l'accès aux informations détaillés d'un point précis sélectionné (US 11).

**Priorité n°7 :**  
En tant qu’utilisateur, lorsque j’accède au site internet depuis mon smartphone, je veux qu’il soit rapide, agréable et intuitif vu la taille de mon smartphone.

Cela implique de développer une interface pour smartphone, en plus de celle d’un PC. Critère d’acceptation : être parfaitement « user friendly ». 

**Priorité n°8 :**  
En tant qu’utilisateur, je veux avoir la possibilité de me créer un compte afin de pouvoir stocker diverses informations utiles pour la balade. Comme le parcours choisit, des points d’intérêts mit en favoris. 

**Priorité n°9 :**  
En tant qu’utilisateur, je veux pouvoir faire une balade personnalisée à l’avance depuis mon ordinateur. Cela implique de sauvegarder celle-ci sous l’onglet « Mon compte ».

**Priorité n°10 :**  
En tant qu’utilisateur, je veux avoir un historique des balades que j’ai déjà fait. Et toutes les informations liées à celles-ci, sous l’onglet « Mon compte ».

**Priorité n°11 :**  
En tant qu’utilisateur, je veux avoir accès à toutes les informations des différents points via mon ordinateur sans utiliser les QR code. Tout cela depuis le site web via l’onglet « Points Biodiversités » du menu, simplement en cliquant sur le nom d'un point me redirigera vers une page contenant les informations plus détaillé de celui-ci. Et via la map sous l'onglet « accueil » lorsque je clique sur un point de la map, j'accède également aux données de celui-ci (redirection identique, ainsi que identique aussi à la US 6). 

**Priorité n°12 :**  
En tant qu’utilisateur, je veux pouvoir commencer un parcours depuis n’importe quels points d’intérêts dans LLN sans difficultés. Cela signifie de prendre en compte la position actuelle de l’utilisateur et établir le parcours à partir de cela. 
 L’utilisateur pourra effectuer cette action sous l’onglet « Parcours », où un bouton « Commencer mon parcours » figurera. 

 

 

 