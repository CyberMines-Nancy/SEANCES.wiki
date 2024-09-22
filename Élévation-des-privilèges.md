Une élévation des privilèges, ou escalade de privilèges, est un mécanisme permettant à un utilisateur d'obtenir des privilèges supérieurs à ceux qu'il a normalement.

# Commandes à tester
* `sudo su` permet de passer super-utilisateur (l'utilisateur qui a les droits d'accès admin). Naturellement, cette commande est rarement autorisée mais elle reste à tester.
* `cat /etc/passwd` si autorisé, cette commande lit les identifiants stockés dans la machine
* `cat /etc/shadow` si autorisé, cette commande lit les mots de passe stockés dans la machine (leur hash)
* `sudo -l` permet de voir les commandes exécutables comme _root_ sans mot de passe ou avec le sien. Souvent, utiliser ensuite [gtfobins](https://gtfobins.github.io). Permet aussi de voir s'il est possible de conserver des variables d’environnement durant l’exécution (`env_keep`)
* `cat /proc/version` permet de voir les versions du kernel
* `su -c 'adduser "nom_utilisateur" sudo'` en tant que super-user, donner les droits admin à `nom_utilisateur`

## [gtfobins](https://gtfobins.github.io)
Gtfobins est un outil très utile pour explorer les diverses failles d'un système.

## [linpeas.sh](https://linpeas.sh/)
linpeas.sh est un outil utile pour faire un inventaire des vulnérabilités d'une machine. Souvent, on importera le fichier sur la machine cible, on le rendra exécutable avec `chmod +x linpeas.sh`, puis on l’exécutera avec `./linpeas.sh`

# Entraînement
La room [Linux PrivEsc](https://tryhackme.com/r/room/linuxprivesc) contient beaucoup d'exemples d'élévation des privilèges sur des systèmes Linux.