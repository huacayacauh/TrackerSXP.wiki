# SXP
L'architecture globale de SXP ne change pas, mise à part pour le module network.


Un nouveau package est introduit, le package Tracker

[[https://github.com/BaptisteBlouin/SXP_Tracker/blob/master/Archi.png|alt=Archi]]

# uPnP

uPnP (Universal Plug and Play) a été choisi pour automatiser l'ouverture et la fermeture des ports du routeur appartenant au réseau sur lequel un client SXP est exécuté.

uPnP est un protocole rependu et majoritairement implémenté dans les routeurs des FAI les plus grand publique.


# Serveur d’IP 
Le serveur permet de stocker les adresses ip des utilisateurs afin de les redistribuer afin de permettre une interconnexion entre les utilisateurs de l’application.

Les Ip des serveurs ainsi que la liste des autres clients SXP sont stockées dans le répertoire `src/main/ressources` sous des fichiers textes


