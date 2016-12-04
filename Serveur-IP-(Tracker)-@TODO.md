# Fonctionnement
@TODO

Le serveur d'adresse ip a était fait avec node-js et utilise les packages : 
- express pour utiliser les routes qui seront appelées avec des requête http
- fs pour écrire et lire dans le fichier de stockage des adresses ip

Le serveur possède une route http://"ipServeur":"port"/request/"ip" ou : 
- ipServeur est l'adresse ip public du serveur
- port est le port sur le quel le serveur va écouter (il faut qu'il soit ouvert)
- ip est l'adresse ip du client qui appelle la route 


Quand cette route est appelée le serveur vérifie si il a déjà enregistré l'adresse ip dans le fichier "ips.txt" si elle n'est pas enregistré il la rajoute ensuite il renvoi le contenu du fichier au client

