Ce document n'est qu'un simple résumé de la [room TryHackMe Nmap](https://tryhackme.com/r/room/furthernmap)

# Qu'est ce que la commande Nmap ?

La première chose que fait un hacker avant de pénétrer ou d'attaquer des systèmes, c'est d'analyser le "paysage" de ce qu'il attaque. Par là, nous voulons dire qu'il a besoin de regarder quelles services tournent sur la cible. Cela se fait souvent à l'aide d'outils de scan de réseau, et Nmap (Network Mapper) est l'un des plus populaires et des plus puissants parmi eux.

Nmap permet de scanner les ports, de détecter les services actifs sur une machine cible, de déterminer les versions des logiciels, et même de déduire le système d'exploitation utilisé.

# Les principaux type de scan

En ce qui concerne les méthodes de scan de ports, on en compte 3 basiques types de scans : 
* TCP
* SYN
* UDP

Bien sûr, il en existe une multitudes d'autres types de scans. Nous vous conseillons de regarder le manuel de Nmap et/ou de faire des recherches sur internet pour vous documenter.

## TCP
Pour faire un scan TCP, on utilise le switch -sT.

La méthode TCP utilise le concept du "three-way handshake". 

![](https://muirlandoracle.co.uk/wp-content/uploads/2020/03/image-2.png)

Pour faire simple, lors de l'établissement d'une connexion, l'ordinateur envoie une demande contenant un bit SYN (synchronise) au serveur pour demander l'initialisation d'un connexion. Le serveur répond avec un paquet contenant les bits SYN et ACK (acknowledgement) comme "accusé de réception". Finalement, l'ordinateur envoie un paquet avec le bit ACK, confirmant ainsi la réussite de la connexion.
C'est ce que le scan TCP fait.
Si le port concerné est fermé, le serveur cible renvoie un paquet TCP avec le flag RST (Reset).

![](https://i.imgur.com/vUQL9SK.png)

Si un pare-feu protège le port alors le serveur cible ne renverra rien et le port sera considéré comme filtré.



