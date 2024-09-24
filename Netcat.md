## Présentation de Netcat
> En [informatique](https://fr.wikipedia.org/wiki/Informatique), netcat, également abrégé nc, est un utilitaire permettant d'ouvrir des connexions [réseau](https://fr.wikipedia.org/wiki/R%C3%A9seau_informatique), que ce soit [UDP](https://fr.wikipedia.org/wiki/User_Datagram_Protocol) ou [TCP](https://fr.wikipedia.org/wiki/Transmission_Control_Protocol). Il est conçu pour être incorporé aisément dans un large éventail d'applications. En raison de sa polyvalence, netcat est aussi appelé le « [couteau suisse](https://fr.wikipedia.org/wiki/Couteau_suisse) du [TCP/IP](https://fr.wikipedia.org/wiki/TCP/IP) ». Il existe sur plusieurs [systèmes d'exploitation](https://fr.wikipedia.org/wiki/Syst%C3%A8me_d%27exploitation) et s'utilise en [ligne de commande](https://fr.wikipedia.org/wiki/Interface_en_ligne_de_commande).

***

## Utilisation 
>1.  ```nc IP port``` pour se connecter à un service
>2. ```nc -lvp port``` pour les connections entrantes

***

## Exemple d'utilisation pour la room Fowsniff CTF

Pour se connecter à un serveur mail POP3, on pourrait utiliser un client de messagerie classique, mais cette room propose de passer par netcat. Le port utilisé pour POP3 est le port 110, il suffit donc de se connecter au serveur mail à l'aide de la commande 

```nc 10.10.43.1 110``` en remplaçant l'IP précédente par celle du serveur. Il suffit ensuite de s'identifier sur le serveur en utilisant la commande ```USER <Utilisateur>``` en remplaçant <Utilisateur> par celui sur lequel on cherche à se connecter puis ```PASS <password>```. On peut ensuite lister les emails avec la commande ```LIST``` puis en lire un avec ```RETR <ID>``` avec <ID>, l'id du mail.