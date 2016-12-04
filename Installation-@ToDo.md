# Prérequis
Pour l'installation du tracker SXP il est nécessaire d'être dans un **réseau** dans lequel vous avez **les droits administrateurs**.<br>
Autrement dit, vous devez pouvoir ouvrir certains ports du router afin que le serveur puisse être contacté.

# SXP 
L’installation du logiciel SXP reste inchangée.<br>
Se reporter au Wiki https://github.com/pja35/SXP/wiki/Installation.<br>

## SXP sur Windows 10
Nous avons essayer d'installer SXP sur Windows 10 comme indiqué sur le Wiki https://github.com/pja35/SXP/wiki/Installation<br>
Mais cela n'a pas fonctionné en ce qui concerne electron
voici comment procéder pour lancer le front-end:<br>
- Télécharger la dernière version d'electron sur https://github.com/electron/electron/releases <br>(electron-v1.4.2-win32-x64 pour Windows 64 bit par exemple)
- Décompresser electron dans le répertoire de votre choix
- Ouvrir le répertoire et lancer electron.exe
- Ouvrir le répertoire du projet SXP et aller dans _/src/main/js_
- Il ne reste plus qu'à drag & drop le fichier main-electron.js dans l'application electron

# Serveur d’IP 
## Linux (ubuntu) 
il faut installer node-js ainsi que npm avec les commandes suivantes :
sudo apt-get install node
sudo apt-get install npm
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


