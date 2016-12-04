# Lancement des Applications

## Serveur

Pour lancer le serveur, à l'aide du terminal, se placer dans le dossier `cheminDuProjet/ServeurJxta/`.<br>
Une fois dans le bon dossier, tapez la commande:<br>

    node server.js

## SXP

cf. [Wiki installation](https://github.com/pja35/SXP/wiki/Installation)

# Cas d'utilisation
## Prérequis

Afin de pouvoir tester SXP sur Internet, il faut être au moins deux utilisateurs.<br>
Chaque utilisateur doit être dans un réseau où il possède des droits administrateurs (réseau domestique par exemple).

## Cas d'utilisation

Pour voir les produits des autres utilisateurs, il faut qu’un serveur soit en mis en place.<br>

Lorsqu'un utilisateur **crée un item**, **il ne doit pas se déconnecté** sinon les avertissements seront **perdus**.<br>

Lors de la **connexion du premier utilisateur**, celui ci enverra son adresse ip au serveur mais n’en **récupère aucune** car le serveur n’a stocké que celle-ci.<br>
L’utilisateur devra **se reconnecter** afin de **mettre à jour** les nouvelles adresses ip des autres clients SXP qui se sont connectés entre temps.<br>

Ci-dessous voici la suite d'action à effectuer :

### Utilisateur A
Lancer le serveur. <br>
Se rendre sur http://www.mon-ip.com/ et communiquer son ip à l'utilisateur B.

Lancer SXP.<br>
Créer un compte.<br>
S'authentifier.<br>

### Utilisateur B

Ouvrir le fichier `cheminDuProjet/src/main/ressources/ipserveur.txt`<br>
Ajouter l'adresse ip publique de l'utilisateur A en première ligne du fichier.<br>
Lancer SXP.<br>
Créer un compte.<br>
S'authentifier.<br>

### Utilisateur A

Relancer SXP.<br>
S'authentifier.<br>
Créer un item.<br>

### Utilisateur B

Rechercher l'item de A. (cela peut prendre plusieurs secondes) <br>
Créer un autre item.<br>

### Utilisateur A

Rechercher l'item de B.<br>

