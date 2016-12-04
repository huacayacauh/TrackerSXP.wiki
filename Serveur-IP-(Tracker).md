# Fonctionnement

Le serveur d'adresse ip a été fait avec node-js et utilise les packages : 
- `express` pour utiliser les routes qui seront appelées avec des requêtes HTTP
- `fs` pour écrire et lire dans le fichier de stockage des adresses ip

Le serveur possède une route `http://"ipServeur":"port"/request/"ip"` où : 
- ipServeur est l'adresse ip publique du serveur
- port est le port sur le quel le serveur va écouter (il faut qu'il soit ouvert)
- ip est l'adresse ip du client qui appelle la route 

Quand cette route est appelée, le serveur vérifie si il a déjà enregistré l'adresse ip dans le fichier `ips.txt`. Si elle n'est pas enregistrée il la rajoute, ensuite il renvoie le contenu du fichier au client.

