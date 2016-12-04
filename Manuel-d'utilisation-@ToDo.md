# Lancement des Applications

## Serveur

Pour lancer le serveur, l'aide du terminal, se placer dans le dossier `cheminDuProjet/ServeurJxta/`.<br>
Une fois dans le bon dossier, tapez la commande:<br>

    node server.js

## SXP

cf. [Wiki installation](https://github.com/pja35/SXP/wiki/Installation)

# Cas d'utilisation
## Prérequis

Afin de pouvoir tester SXP sur Internet, il faut être au moins deux utilisateurs..<br>
Chaque utilisateur doit être dans un réseau où il possède des droits administrateurs (réseau domestique par exemple).

## Cas d'utilisation

Lancer le serveur.



Pour voir les produits des autres utilisateurs, il faut qu’un serveur soit en mis en place ou que des adresses ip d’autres utilisateurs soit stockées en local.


Il faut aussi que l’utilisateur qui crée les produits que l’on souhaite voir soit connecté et qu’il ne se soit pas déconnecté après la création des produits sinon les advertisements seront perdus. 


Lors de la connection du premier utilisateur, celui ci enverra son adresse ip au serveur mais n’en récupère aucune car le serveur n’a stocké que celle-ci.


L’utilisateur devra se reconnecter afin de mettre à jour les nouvelles adresses ip des autres clients SXP qui se sont connectés entre temps.
