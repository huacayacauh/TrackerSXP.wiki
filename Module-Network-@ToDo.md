# SXP
Nous avons effectué de nombreux tests afin de mettre en place un réseau P2P pur (i.e sans serveurs), cela c’est avéré impossible dans la pratique notamment à cause du NAT qui casse la connectivité de bout en bout. Mais aussi à cause des ports fermés par défaut sur les “boxes” des FAI.

Suite à ces tests nous avons opté pour un serveur d’ip minimaliste récoltant les ip des utilisateurs de SXP afin de les redistribuer à tous les clients, ainsi chaque pair est visible par les autres pairs.


L’application SXP envoie/reçoit/met à jour le fichier d’adresses ip par le biais d’une classe Tracker 

L'application SXP doit posséder les adresses ip publique des autres pairs.<br>
Pour cela il est nécessaire quelle se connecte au serveur d'ip.<br>
Pour pouvoir envoyer son adresse ip au serveur et récupérer les adresses des autres pairs.<br>
Bien entendu, il faut avoir l'adresse du serveur.<br>
Ces informations sont stocker dans un fichier texte de configuration `src/main/ressources/ipserveur.txt`.<br>
On y trouvera une adresse de serveur par ligne.

#Tracker

Le tracker de SXP est situé dans le package `network.Tracker`.<br>
Dans ce package, il est implémenté une classe `Tracker`

`Tracker` à pour rôle de faire un appel au serveur et d’enregistrer les adresses ip des autres clients SXP.<br>
Pour cela la classe possède la méthode `requete()`.
Cette méthode récupère l'adresse ip publique du routeur, puis lit le fichier de configuration `ipserveur.txt` afin d'y obtenir les ip des serveurs.<br>
Une fois cela fait, elle essaye de contacter un serveur de la liste pour lui envoyer son adresse ip,<br>
en utilisant la route `http://"ip-serveur"/request/"ip-utilisateur"`<br>
Le serveur réponds à cette requête en envoyant la liste des ip de tous les pairs.
Cette liste est au format `ip1;ip2;ip3;...`
La méthode enregistre ces ip dans le fichier `src/main/ressources/ips.txt`,
puis découpe cette liste et retourne un tableau ip.

La méthode `requete()` est appelé dans `network.factories.PeerFactory.createAndStartPeer(...)`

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