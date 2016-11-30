# Serveur d'IP

Faire en sorte que le serveur puisse communiquer les nouvelles adresses ( des nouveaux connecté ) ip aux utilisateurs connectés.

Une solution:

Sur le serveur node-js, utiliser le package socket.io, Afin que lorsqu’un nouvelle utilisateur SXP se connecte, le serveur broadcast l’adresse ip de ce dernier à tous les autres utilisateurs connectés.