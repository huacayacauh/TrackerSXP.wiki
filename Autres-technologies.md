#P2PNAT


P2PNAT est une technique proposée en 2005 par Bryan Ford du Massachusetts Institute of
Technology, Pyda Srisuresh de Caymas Systems, Inc. et Dan Kegel. Il vise à créer des
Communication entre les pairs NAT-ed.<br><br>
L'idée est d'avoir un pair central auquel deux pairs NAT-ed sont connectés à une connexion TCP. Quand ils veulent communiquer les uns avec les autres, ils cherchent d'abord l'adresse traduite de l'autre avec l'aide du serveur pair. Ensuite, ils initient tous deux une connexion TCP vers l'autre pair en utilisant le même port qu'ils utilisaient pour se connecter au pair central et attendent jusqu'à ce que la connexion TCP soit établie avec succès.<br><br>
Cette méthode repose entre autres sur le fait que les NAT accepteront une requête de communication TCP entrante sur le port utilisé pour envoyer une requête de communication TCP sortante au peer cible avant que la requête sortante ait été notifiée comme acceptée par le peer cible. Cette séquence d'événements TCP n'est pas nécessairement acceptée par tous les NAT.<br><br>

![](https://raw.githubusercontent.com/BaptisteBlouin/GL-TP1/master/p2Pna.png)
<br><br>
#UPnP
En ce qui concerne la traversée NAT, Universal Plug-and-Play est une technique par laquelle les appareils peuvent communiquer avec le routeur et leur dire de transmettre le port de trafic externe à un hôte interne dans le LAN. Les routeurs doivent supporter cette technologie pour fonctionner.<br>
Malheureusement, cette technique n'est pas sûre et peut être utilisée par des pirates pour effectuer de nombreuses attaques. 
Par exemple, une application malveillante pourrait laisser le trafic indésirable entrer par le routeur.

Nous implémentons une partie de Upnp dans SXP pour ouvrir les ports.<br><br>


#NATBlaster

La technique NATBlaster a été proposée par Andrew Biggadike, Daniel Ferullo, Geoffrey Wilson, Adrian Perrig de l'Université Carnegie Mellon en 2005. Elle se présente comme ceci :<br>
1. Deux pairs A et B derrière différents NAT sont connectés à un pair central.<br>
2. Ils initient tous deux une connexion TCP factice en définissant un TTL faible dans le premier paquet TCP (c'est-à-dire SYN). Cela crée un trou dans les NAT respectifs, mais une notification d'échec TTL est renvoyée à chaque pair émetteur.<br>
3. Les informations recueillies sont transmises à chaque autre pair par l'intermédiaire du pair central.<br>
4. Les deux pairs envoient une réponse de requête de connexion TCP acceptée à l'autre pair.<br>
5. La traversée du NAT est établie.
Cette méthode ne nécessite pas de spoofing de paquets. Cependant, elle utilise des séquences d'événements TCP qui ne sont pas toujours acceptées par tous les NAT.<br><br>

![](https://raw.githubusercontent.com/BaptisteBlouin/GL-TP1/master/natbla.png)

Sources : [Pratical jxta ii](https://fr.scribd.com/doc/47538921/Practical-JXTA-II) (page 99 - 111)




