Ce document est un simple résumé du début de la [room TryHackMe Nmap](https://tryhackme.com/r/room/furthernmap).

# Qu'est-ce que la commande Nmap ?

Avant de pénétrer ou d'attaquer un système, un hacker doit analyser le "paysage" de la cible. En d'autres termes, il doit identifier les services actifs sur celle-ci. Pour ce faire, il utilise des outils de scan de réseau, parmi lesquels Nmap (Network Mapper) est l'un des plus populaires et puissants.

Nmap permet de scanner les ports, de détecter les services actifs sur une machine cible, de déterminer les versions des logiciels et même de déduire le système d'exploitation utilisé.

# Les principaux types de scans

En ce qui concerne les méthodes de scan de ports, on distingue principalement trois types de scans de base :
* TCP
* SYN
* UDP

Il existe bien sûr une multitude d'autres types de scans. Nous vous conseillons de consulter le manuel de Nmap et de faire des recherches supplémentaires sur internet pour vous documenter.

## Scan TCP
Pour effectuer un scan TCP, on utilise l'option `-sT`.

La méthode TCP repose sur le concept du "three-way handshake".

![Three-way handshake](https://muirlandoracle.co.uk/wp-content/uploads/2020/03/image-2.png)

Pour simplifier, lors de l'établissement d'une connexion, l'ordinateur envoie une demande contenant un bit SYN (synchronise) au serveur pour initialiser une connexion. Le serveur répond avec un paquet contenant les bits SYN et ACK (acknowledgement) comme accusé de réception. Enfin, l'ordinateur envoie un paquet avec le bit ACK, confirmant ainsi la réussite de la connexion.
C'est ce que fait le scan TCP.
Si le port est fermé, le serveur cible renvoie un paquet TCP avec le flag RST (Reset).

![TCP scan](https://i.imgur.com/vUQL9SK.png)

Si un pare-feu protège le port, le serveur cible ne renverra rien et le port sera considéré comme filtré.

> [!NOTE]
> Par défaut, si les permissions sudo ne sont pas obtenues, Nmap effectue un scan TCP.

## Scan SYN
Pour effectuer un scan SYN, on utilise l'option `-sS`.

Le scan SYN reprend le principe du "three-way handshake" mais, au lieu d'envoyer ACK, le client envoie un flag RST.
Ce scan a pour principal avantage d'être relativement furtif. En renvoyant le flag RST, il empêche les anciens systèmes et certaines applications de détecter une intrusion, ceux-ci attendant de compléter le processus du "three-way handshake" pour établir la connexion. Le scan est également plus rapide puisqu'il ne nécessite aucune déconnexion avec le système cible.

> [!NOTE] 
> Par défaut, si les permissions sudo sont obtenues, Nmap effectue un scan SYN.

## Scan UDP
Pour effectuer un scan UDP, on utilise l'option `-sU`.

Les connexions UDP n'utilisent pas le principe du "three-way handshake". En fait, les connexions UDP envoient des paquets vers un port cible en espérant qu'ils parviennent à destination. 

> [!NOTE] 
> Pour plus d'informations sur les connexions TCP et UDP, nous vous conseillons la [room TryHackMe nommée Introductory Networking](https://tryhackme.com/r/room/introtonetworking).

Lorsqu'un paquet est envoyé à un port UDP ouvert, il ne devrait pas y avoir de réponse. Lorsque cela se produit, Nmap se réfère au port comme étant `ouvert|filtré`. En d'autres termes, il suspecte que le port est ouvert, mais qu'il pourrait être protégé par un pare-feu. Lorsqu'un paquet est envoyé à un port UDP fermé, la cible doit répondre par un paquet ICMP (ping) contenant un message indiquant que le port est inaccessible. Cela identifie clairement les ports fermés, que Nmap marque comme tels et passe à autre chose.

> [!IMPORTANT] 
> Le scan UDP est souvent plus lent et moins fiable que le scan TCP ou SYN, en raison de la nature non connectée du protocole UDP et des limitations dans la réponse des cibles. C'est pourquoi il est généralement conseillé de lancer un scan Nmap avec l'option `--top-ports <nombre>` activée pour scanner les <nombre> ports les plus utilisés.

# Room conseillés

[TODO]
