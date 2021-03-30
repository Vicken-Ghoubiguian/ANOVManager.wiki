* [Définition du besoin](#one),
* [Évolution du besoin](#two),
* [Définition et exploration de solutions alternatives](#three),
* [Quelques documents](#four),
* [Mot de la fin](#five)

<a name="one"></a>
# Définition du besoin

Le projet initial du FabLab Orles Valley consistait au départ à accueillir des entreprises, des auto-entrepreneurs et des start-up tout en mettant à leur disposition les machines (imprimantes 3D, fers à souder, robots...) et du conseil aux entreprises. Ce projet initial intégrait également une composante éducative en organisant des formations en modélisation et impression 3D, codage... Dans ce but, un système de gestion de tout le FabLab devait être développé. Il devait comporter les fonctionnalités suivantes:

* gestion des utilisateurs avec leur enregistrement dans la base de données,
* gestion des événements, des rendez-vous et des formations dispensées dans les locaux du FabLab Orles Valley,
* gestion des stocks avec enregistrement d'un nouveau produit dans la base de données ainsi que d'un nouveau type de produit,
* gestion des paniers des clients avec les produits empruntés et l'heure de retour,
* gestion des espaces du bâtiment avec possibilité d'en contrôler l'accès à certains types d'utilisateurs sur certains critères (heure et date de réservation, habilitations...),
* gestion de l'accès aux machines par les clients selon le crédit dont ils disposent et leurs habilitations, 
* gestion du crédit des clients pour l’utilisation des machines pour tant de temps et coutant tel prix,
* gestion de l'attribution des cartes RFID d'identification des clients

De plus, 
À partir de là, un cahier des charges a été rédigé et différents schémas et diagrammes UML ont été élaborés.

<a name="two"></a>
# Évolution du besoin



<a name="three"></a>
# Définition et exploration de solutions alternatives

Le projet avait démarré sur une solution initiale intitulée [Fab-manager](https://github.com/sleede/fab-manager). Si celui-ci comportait toutes les fonctionnalités nécessaires pour la gestion minimale du FabLab Orles Valley, celui-ci comportait également plusieurs problèmes:

* **Codé en Ruby**: l'application repose sur le framework **Ruby on Rails** qui a aujourd'hui vieilli même s'il reste encore utilisé,
* **Obsolescence de la partie JavaScript**: la partie JavaScript utilisait encore le framework **AngularJS** alors que ce dernier allait très prochainement devenir obsolète pour être remplacé par **Angular**,
* **Refondation du projet**: le projet était aussi en pleine refondation et redéfinition pendant que la piste de [Fab Manager]() était très sérieusement explorée,
* **Installation très complexe d'une version de développement**:
* **Critique d'un professionnel**: 

Pour obtenir de l'aide et des précisions dans le développement, je me suis inscrit sur le forum du projet juste [ici]().
Là j'ai engagé une discussion avec (alias [sylvainbx](https://github.com/sylvainbx)) le créateur du projet et gérant de la société sleede basé à Grenoble, dont voici le compte [GitHub](https://github.com/sleede) et le [site internet](https://www.sleede.com/). Très intéressé par l'idée d'une badgeuse pour l'accès aux locaux et l'utilisation des machines (partie intégrante du projet), il m'a proposé une entrevue à distance via Google meet qui s'est tenue au début du mois de mars 2020.

<a name="four"></a>
# Quelques documents

* [Présentation de prototypage](https://docs.google.com/presentation/d/1XGWjXl-P0qX5_n3dSKeDi0_nrdwqoUb8/edit#slide=id.p1),
* [Cahier des charges](https://docs.google.com/document/d/1iNctN_aXjyjsRL9llGXuxCkM3gWW5dEq/edit?usp=drive_web&ouid=118393984728422485675&rtpof=true),
* [Liste des tâches du projet - solution initiale de reprise d'un outil existant](https://docs.google.com/spreadsheets/d/1LrTPjKB_-OCXDMOOyd-yt42aFDv7QCcs/edit#gid=695945423),
* [Liste des tâches du projet - solution alternative de développement d'un nouvel outil](https://docs.google.com/spreadsheets/d/1BCKXCeNdYmsv6CHaVmOFWeoYhf7LY0kh/edit#gid=676335369),
* [Schéma technique](https://drive.google.com/drive/folders/1dZLLh8XQbwAJhj7saVVUBnMwLHtaBFuB),
* [Diagrammes UML (plantuml)](https://docs.google.com/document/d/1X67TlAF_NtH1ZSc0T3hezx6NPl1EKQSe/edit).

Diagrammes UML (png):
* [Diagramme de cas d'utilisation](https://drive.google.com/drive/folders/1dZLLh8XQbwAJhj7saVVUBnMwLHtaBFuB),
* [Diagramme de séquence sur l'enregistrement du client](https://drive.google.com/drive/folders/1dZLLh8XQbwAJhj7saVVUBnMwLHtaBFuB),
* [Diagramme de séquence sur l'ouverture de la porte](https://drive.google.com/drive/folders/1dZLLh8XQbwAJhj7saVVUBnMwLHtaBFuB),
* [Diagramme de séquence sur l'utilisation des machines](https://drive.google.com/drive/folders/1dZLLh8XQbwAJhj7saVVUBnMwLHtaBFuB).

<a name="five"></a>
# Mot de la fin

Pour conclure, la conception de ce projet a évolué en parallèle de l'évolution du projet d'ouverture du FabLab Orles Valley ainsi que de sa conception.