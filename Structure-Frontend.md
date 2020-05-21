# React App

## Détail de la structure des fichiers Frontend

### Avantage de React (Reactjs)

*  La grande particularité de React est l'utilisation de « Component » (Composant). Cette fonctionnalité nous a été fort utile dans le développement de notre application Web. Ayant 160 sous page à afficher (pour le détail de chaque point de biodiversité), il nous a juste suffit de mapper notre liste (160 fois donc) et ensuite créer 160 Component personalisé.  
*  La 2ème est le « state » et le « props » ceux-ci servent à stocker des informations lorsqu'on passe d'un Composant à un autre (parents-enfants)

### Utilisation 

<p align="center">
<img size="40%" src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/reactApp.png"> 
<p/>

* Sur l'image ci-dessus vous pouvez voir qu'il y a un dossier « components ». Celui-ci contient donc bien tout nos composant. Chaque page est représenté par son propre composant.
* Notre barre de navigation étant le composant « Navbar » il nous a suffit de la mettre au dessus de notre application pour qu'elle fasse son apparition en tant que « header » de chaque page/composant.