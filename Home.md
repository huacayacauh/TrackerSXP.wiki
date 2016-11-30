Welcome to the TrackerSXP wiki!
Wiki


# Home


Ce logiciel propose à ses utilisateurs de pouvoir poster des annonces afin d’initier des contrats d’échanges. Ce logiciel adopte une philosophie pair à pair.


# Installation
## SXP 
L’installation du logiciel SXP reste inchangée. Se reporter au Wiki pja35.
Afin que l’application fonctionne en dehors de la boucle locale, il est nécessaire que certains ports tcp soient ouverts, il est avéré que Jxta ne fonctionne donc pas sur des réseaux Internet fournis par de la 3G ou 4G, ainsi que dans des structures complexes et protégées telles que les réseaux universitaires. 


## Serveur d’IP 
### Linux (ubuntu) 
Il faut installer node-js ainsi que npm avec les commandes suivantes :
sudo apt-get install node
sudo apt-get install npm


Puis dans le dossier du serveur, entrez la commande :
npm install
Et pour lancer le serveur, tapez la commande :
node server.js


### Windows 
Il faut installer node-js ainsi que npm :
node js et npm : https://nodejs.org/en/download/


dans le dossier du serveur
ouvrir la console npm et faire :
npm install 
pour lancer le serveur faire :
node server.js






# Architecture


## SXP
L'architecture globale de SXP ne change pas mise à part pour le module network.


Un nouveau package est introduit, le package Tracker





## Serveur d’IP
Le serveur permet de stocker les adresses ip des utilisateurs afin de les redistribuer afin de permettre une interconnexion entre les utilisateurs de l’application.


Les Ip des serveurs ainsi que la liste des autres clients SXP sont stockées dans le répertoire src/main/ressources sous des fichiers textes


# Module : Network


## SXP
Nous avons effectué de nombreux testes afin de mettre en place un réseau P2P pur (i.e sans serveurs), cela c’est avéré impossible dans la pratique notamment à cause du NAT qui casse la connectivité de bout en bout. Mais aussi à cause des ports fermés par défaut sur les “boxes” des FAI.


Nous avons dû introduire une nouvelle technologie au projet, uPnP. Cette utilisation se justifie par la nécessité d’avoir des ports ouvert afin que le protocole Jxta puisse fonctionner.
Deux nouvelle librairie sont à ajouter au dossier /libs :
teleal-common-1.0.13.jar
weupnp-0.1.2.jar


Suite à ces tests nous avons opté pour un serveur d’ip minimaliste récoltant les ip des utilisateurs de SXP afin de les redistribuer à tous les clients, ainsi chaque pair est visible par les autres pairs


L’application SXP envoie/reçoit/met à jour le fichier d’adresses ip par le biais d’une classe Tracker 


## Tracker

### uPnP
Une nouvelle classe voit le jour PortOpener, elle se situe dans network.utils


### Serveur d’IP 
Au démarrage, l’application utilisateur envoie son adresse ip au serveur en utilisant la route http://”ip-serveur”/request/”ip-utilisateur 
L’application SXP récupère en même temps la liste des ip des autres utilisateurs afin qu’elle s’y connecte


Le serveur teste les adresses ip envoyés par les utilisateurs et vérifie qu’elle soit bien au format IPV4. 




# Manuel d'utilisation


Pour voir les produits des autres utilisateurs, il faut qu’un serveur soit en mis en place ou que des adresses ip d’autres utilisateurs soit stockées en local.


Il faut aussi que l’utilisateur qui crée les produits que l’on souhaite voir soit connecté et qu’il ne se soit pas déconnecté après la création des produits sinon les advertisements seront perdus. 


Lors de la connection du premier utilisateur, celui ci enverra son adresse ip au serveur mais n’en récupère aucune car le serveur n’a stocké que celle-ci.


L’utilisateur devra se reconnecter afin de mettre à jour les nouvelles adresses ip des autres clients SXP qui se sont connectés entre temps.


# TODOs


Mettre à jour la liste des adresses IP des utilisateurs, afin de ne pas avoir d’IP invalide (Les FAI ne fournissent pas obligatoirement une IP publique fixe).


Faire en sorte que le serveur puisse communiquer les nouvelles adresses ip aux utilisateurs connectés 


L’application doit pouvoir demander régulièrement les adresses des autres client SXP, afin de tenir le réseau à jour.

