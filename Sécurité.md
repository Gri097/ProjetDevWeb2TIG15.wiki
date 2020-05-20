## Accès Base de donnée

### Via notre code 
La création d'un compte utilisateur pour la base de donnée à été créé. Celui-ci a des droits restreints comme le faites de ne pas pouvoir « delete » une table, il a donc l'unique permission de « select ». Ce qui dans le cadre de notre application est largement nécessaire. 
Il est donc utilisé au niveau des « settings »  dans notre code Django lors de la communication avec la base de donnée. 

Pour finir, le compte user n'a accès qu'à la base de donnée « arbres_remarquables » qui elle contient les informations nécessaire pour le contenu du site vitrine. 

### Via l'extérieur
Nous utilisons une base de donnée mysql connecté sur le port 3306. Celle ci à été mise en place afin de n'être accessible qu'en localhost pour éviter toute manipulation extérieur. 

### Version 

<p align="center">
   <img size 40% src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/versionReact.png">
<img size 40% src="https://github.com/Gri097/ProjetDevWeb2TIG15/blob/master/Cahier%20des%20charges/pythonVersion.png">
<p/>

