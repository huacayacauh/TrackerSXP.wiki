# Fonctionnement de JXTA

## Introduction
JXTA est un **ensemble de protocoles**, définissant des opérations pour établir un réseau entre différents pairs.
Ces protocoles sont **indépendant de toutes technologies**, ainsi plusieurs pairs peuvent se connecter entre eux, en ayant une implémentation de JXTA dans différents langages.<br>
L'implémentation de **JXTA en Java s'appelle JXSE**.

La communication entre les pairs s'effectue par le biais de documents XML.

## Connection entre pairs & problématique
### En local

La connexion des pairs en locale est **bien supporté** par JXTA, des annonces faite en mode **broadcast **sont émises afin de trouver tous les autres pairs connecter.

### Sur Internet
La connexion entre pairs via Internet n'est pas une tâche aisée.<br>
En effet, ici **le broadcast est impossible**, le seul moyen de contacter un pair est de connaître son **adresse ip** et son **numéro de port** sur lequel il écoute.<br>
Les problèmes ne s'arrête pas là.<br>
Dans le but de palier à la pénurie d'adresses ipv4, le mécanisme de **translation d'adresse** a été mis en place.<br>
Cela **casse la connectivité** de bout-en-bout (pair à pair).<br>
Il faut donc connaître l'adresse **ip publique** (celle du router) afin de pouvoir contacter un pair.

Pour résumé, pour établir une connexion via internet entre un pair A vers un pair B. Il faut :<br>
- Avoir l'ip publique de B<br>
- Connaître le port sur lequel JXTA écoute<br>
- Ouvrir les ports du router de B<br>
Et de manière analogue si B veut répondre à une requête de A.<br>

# Solutions
## Sans serveur
Dans la littérature sur JXTA, il est admis au vue des problématiques décrites ci-dessus qu'il n'est pas possible de mettre en place un réseau P2P pur, une solution est apporté en introduisant un nouveau type de pair; **Le super peer**.<br>
Ce pair doit avoir une adresse ip publique fixe et être accessible (ie Avoir ses ports d'ouvert) <br>


## Avec serveur
L'utilisation du serveur permet d'avoir une ip fixe au-quelle les utilisateurs peuvent se connecter. Le serveur sert a récupérer et stocker les adresses ip des utilisateurs et a les redistribuer a tous les autre utilisateurs.
Il y a aussi la possibilité d'utiliser plusieurs serveur interconnectés ou les adresses ip seraient dupliquée sur chacun d'eux pour garder le réseau en fonctionnement même si un ou plusieurs serveurs venaient a tomber en panne.

