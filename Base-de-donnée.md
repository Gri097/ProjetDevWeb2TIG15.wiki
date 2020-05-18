# Structure des tables

## Nos tables

<p align="center">
<img size="40%" src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/DataBase_Tables.png">
<p/>

## Choix :

La ressource principalement utilisé est ici le détail des points de biodiversités, ayant peu d'informations reçues par le client, nous avons décidé de les divisé en 3 tables: 

* pointBio
* famille
* parcours

Ceci afin de facilement trier par catégorie de famille ou de parcours dynamiquement.

A savoir que d'autre informations concernant le contenu n'a pas encore été fournit par le client. Comme le contenu multimédia mais ce seront simplement des liens renvoyant vers la plateforme de streaming (Youtube/Soundcloud).

N'ayant pas reçu beaucoup d'informations de la part du client, il ne nous est pas nécessaire de créer plus de tables. 

## Tables automatiquement généré via Django

<p align="center">
<img size="40%" src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/BaseDeDonnee/djangoTables.png">
<p/>

Les noms utilisés par Django sont assez intuitifs. Les plus importantes sont celles-ci :

* admin_log : contient toutes les informations effectuées par le ou les administrateurs
* auth_user : Contient les identifiants des différents compte avec leurs mots de passe chiffrés
