# ToDo
## Coté serveur
- Mettre à jour la liste des adresses IP des utilisateurs, afin de ne pas avoir d’IP invalide (Les FAI ne fournissent pas obligatoirement une IP publique fixe).
- Modifier le serveur afin qu'il utilise une base de donnée à la place d'un fichier texte pour stocker les adresses ip.<br>
- Faire en sorte que le serveur puisse communiquer les nouvelles adresses ip aux utilisateurs connectés<br>

## Coté SXP
- L’application doit pouvoir demander régulièrement les adresses des autres client SXP, afin de tenir le réseau à jour.
<br><br>

# Conseils pour des évolutions

## Serveur d'IP

- Faire en sorte que le serveur puisse communiquer les nouvelles adresses ip (des nouveaux connectés) aux utilisateurs connectés.

Une solution:

Sur le serveur node-js, utiliser le package socket.io, Afin que lorsqu’un nouvel utilisateur SXP se connecte, le serveur broadcast l’adresse ip de ce dernier à tous les autres utilisateurs connectés.