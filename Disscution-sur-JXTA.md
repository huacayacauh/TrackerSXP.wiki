# Fonctionnement de JXTA

## Introduction
JXTA est un **ensemble de protocoles**, définissant des opérations pour établir un réseau entre différents pairs.
Ces protocoles sont **indépendant de toutes technologies**, ainsi plusieurs pairs peuvent se connecter entre eux, en ayant une implémentation de JXTA dans différents langages.<br>
L'implémentation de **JXTA en Java s'appelle JXSE**.

La communication entre les pairs s'effectue par le biais de documents XML.

## Connection entre pairs & problématique
### En local

La connexion des pairs en locale est **bien supporté** par JXTA, des annonces faite en mode **broadcast** sont émises afin de trouver tous les autres pairs connecter.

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
Dans la littérature sur JXTA, il est admis au vue des problématiques décrites ci-dessus qu'il n'est pas possible de mettre en place un réseau P2P pur, une solution est apporté en introduisant un nouveau type de pair; **Le super-peer**.<br>
Ce pair doit avoir une adresse ip publique fixe et être accessible (ie Avoir ses ports d'ouvert) <br>
Nous avons essayé cette stratégie, mais sans résultat satisfaisant. Le super-peer pouvait voir tous les autres pairs mais les pairs ne se voyaient pas entre eux.

## Avec serveur
L'utilisation du serveur permet d'avoir une ip fixe à laquelle les utilisateurs peuvent se connecter. Le serveur sert a récupérer/stocker les adresses ip des utilisateurs et à les redistribuer à tous les autres utilisateurs.<br>
Il y a aussi la possibilité d'utiliser plusieurs serveurs interconnectés, où les adresses ip seraient dupliquées sur chacun entre d'eux pour garder le réseau en fonctionnement, même si un ou plusieurs serveurs venaient à tomber en panne.

# Remarque
## Election d'un Super-peer parmi tous les pairs
Pourquoi ne pas mettre en place un système de super-peer possédant les adresses de tous les autres pairs ?<br>
Et de ce fait, jouer le rôle de serveur pendant l'utilisation du logiciel.<br>
Lors de l'arrêt de ce pair, délégué la tache de super-peer à un autre pair sur le réseau.<br>
<br>
Cela n'est pas possible en pratique car l'adresse du super-peer (serveur d'ip) est changeante, un nouveau client voulant rejoindre le réseau ne peut en aucun cas réussir car il ne connaît pas l'adresse du super-peer actuel.
