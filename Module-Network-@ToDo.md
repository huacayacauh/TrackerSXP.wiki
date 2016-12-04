# SXP
Nous avons effectué de nombreux tests afin de mettre en place un réseau P2P pur (i.e sans serveurs), cela c’est avéré impossible dans la pratique notamment à cause du NAT qui casse la connectivité de bout en bout. Mais aussi à cause des ports fermés par défaut sur les “boxes” des FAI.





Suite à ces tests nous avons opté pour un serveur d’ip minimaliste récoltant les ip des utilisateurs de SXP afin de les redistribuer à tous les clients, ainsi chaque pair est visible par les autres pairs.


L’application SXP envoie/reçoit/met à jour le fichier d’adresses ip par le biais d’une classe Tracker 

#Tracker

Dans le package network.Tracker, une classe Tracker est implémentée.
Cette classe à pour rôle de faire un appel au serveur et d’enregistrer les adresses ip des autres clients SXP. Les fichiers contenant les ip sont enregistrés dans src/main/ressources

La méthode requete() est appelé dans network.factories.PeerFactory.createAndStartPeer(String impl, String tmpFolder, int port) 

# uPnP

Nous avons dû introduire une **nouvelle technologie** au projet, **uPnP**.<br>
Cette utilisation se justifie par la nécessité d’avoir des ports ouvert afin que le protocole Jxta puisse fonctionner.<br>
Deux nouvelles librairies ont été ajouter au dossier `/libs` :<br>
- `teleal-common-1.0.13.jar`
- `weupnp-0.1.2.jar`

Une nouvelle classe a été implémenté: `PortOpener`.<br>
Elle se situe dans le package `network.utils`.<br>

Cette classe a pour but **d’ouvrir et fermer les ports** du routeur.<br>
Pour ouvrir un port, il suffit d’appeler `openPort(int port)`.<br>
En cas de **fermeture de l’application**, la méthode `handleExit(final int port)` est appelée,<br>
cette méthode fait un appel à `closePort(int port)` afin de **fermer les ports automatiquement**.


# Serveur d’IP
Au démarrage, l’application utilisateur envoie son adresse ip au serveur en utilisant la route http://”ip-serveur”/request/”ip-utilisateur 
L’application SXP récupère en même temps la liste des ip des autres utilisateurs afin qu’elle s’y connecte


Le serveur teste les adresses ip envoyés par les utilisateurs et vérifie qu’elle soit bien au format IPV4. 