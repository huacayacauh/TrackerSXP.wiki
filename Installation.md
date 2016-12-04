# Prérequis
Pour l'installation du tracker SXP, il est nécessaire d'être dans un **réseau** dans lequel vous avez **les droits administrateurs**.<br>
Autrement dit, vous devez pouvoir ouvrir certains ports de la box (routeur) afin que le serveur et SXP puissent être contactés.<br>
### SXP
Nous avons implémenté le protocole **uPnP** dans SXP, son rôle est **d'ouvrir les ports** du routeur **automatiquement**, afin de décharger l'utilisateur de cette tâche.<br>
Les routeurs activent ce protocole **par défaut**, si cela n'est pas le cas, deux possibilités s'offre à vous.<br>
En utilisant l'interface d'administration du routeur :<br>
- Activer le protocole uPnP sur le routeur.
- Ouvrir manuellement les ports du routeur : 
 - 9578
 - 9800
 - 9801

### Serveur tracker d'ip
Le serveur nécessite d'**ouvrir le port 3000** du routeur.<br>
Il faut **ouvrir** ce port **manuellement** via l'interface d'administration du routeur.

# Installation SXP 
L’installation du logiciel SXP reste inchangée.<br>
Se reporter au [Wiki](https://github.com/pja35/SXP/wiki/Installation).<br>

### SXP sur Windows 10
Nous avons essayé d'installer SXP sur Windows 10 comme indiqué sur le [Wiki](https://github.com/pja35/SXP/wiki/Installation#install-windows).<br>
Mais cela n'a pas fonctionné en ce qui concerne electron.<br>
voici comment procéder pour lancer le front-end:<br>
- Télécharger la dernière version d'electron sur https://github.com/electron/electron/releases
<br>(electron-v1.4.2-win32-x64 pour Windows 64 bit par exemple)
- Décompresser electron dans le répertoire de votre choix
- Ouvrir le répertoire et lancer `electron.exe`
- Ouvrir le répertoire du projet SXP et aller dans `/src/main/js`
- Il ne reste plus qu'à drag & drop le fichier `main-electron.js` dans l'application electron

# Installation Serveur d’IP 
## Linux (ubuntu) 
Il faut installer node-js ainsi que npm avec les commandes suivantes :

    sudo apt-get install node
    sudo apt-get install npm

Puis dans le dossier du serveur, entrez la commande :

    npm install

Et pour lancer le serveur, tapez la commande :

    node server.js

## Windows
Il faut installer node-js ainsi que npm :<br>
Pour cela, suivre le lien https://nodejs.org/en/download/

Dans le dossier du serveur
Ouvrir la console npm et faire :

    npm install
 
Pour lancer le serveur lancer la commande :

    node server.js


