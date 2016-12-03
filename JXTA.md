# Fonctionnement de JXTA

## Introduction
JXTA est un **ensemble de protocoles**, définissant des opérations pour établir un réseau entre différents pairs.
Ces protocoles sont **indépendant de toutes technologies**, ainsi plusieurs pairs peuvent se connecter entre eux, en ayant une implémentation de JXTA dans différents langages.<br>
L'implémentation de **JXTA en Java s'appelle JXSE**.

La communication entre les pairs s'effectue par le biais de documents XML.

## Connection entre pairs
### En local

La connexion des pairs en locale est bien supporté par JXTA, des annonces faite en mode broadcast sont émises afin de trouver tous les autres pairs connecter.

### Sur Internet
La connexion entre pairs via Internet n'est pas une tâche aisée.
En effet, ici pas de broadcast possible, le seul moyen de contacter un pair est de connaître son adresse et son numéro de port sur lequel il écoute.
Les problèmes ne s'arrête pas là.
Dans le but de palier à la pénurie d'adresses ipv4, le mécanisme de translation d'adresse a été mis en place.<br>
Cela casse la connectivité de bout-en-bout (pair à pair).
Il faut donc connaître l'adresse ip publique afin de pouvoir contacter un pair.

#### résumé