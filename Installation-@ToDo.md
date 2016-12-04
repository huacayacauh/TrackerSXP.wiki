# Prérequis
Pour l'installation du tracker SXP il est nécessaire d'être dans un **réseau** dans lequel vous avez **les droits administrateurs**.<br>
Autrement dit, vous devez pouvoir ouvrir certains ports du router afin que le serveur puisse être contacté.
### Remarque
Jxta ne fonctionne pas sur des réseaux Internet fournis par la 3G ou 4G, ainsi que dans des structures complexes et protégées telles que les réseaux universitaires, aéroports etc...<br>
La raison étant l'ouverture des ports TCP.

# SXP 
L’installation du logiciel SXP reste inchangée. Se reporter au Wiki https://github.com/pja35/SXP/wiki/Installation.<br>
Afin que l’application fonctionne en dehors de la boucle locale, il est nécessaire que certains ports tcp soient ouverts.<br>


# Serveur d’IP 
## Linux (ubuntu) 
il faut installer node-js ainsi que npm avec les commandes suivantes :

_sudo apt-get install node_

_sudo apt-get install npm_


Puis dans le dossier du serveur, entrez la commande :

_npm install_

Et pour lancer le serveur, tapez la commande :

_node server.js_


## Windows
il faut installer node-js ainsi que npm :
node js et npm : https://nodejs.org/en/download/


dans le dossier du serveur
ouvrir la console npm et faire :

_npm install_
 
pour lancer le serveur faire :

_node server.js_


