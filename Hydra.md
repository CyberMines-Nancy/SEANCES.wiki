Hydra est un outil open-source puissant et rapide utilisé pour effectuer des attaques de brute force sur des services d’authentification à distance (SSH, FTP, HTTP, ...).

### SSH
Avec la commande suivante, Hydra tentera de se connecter via SSH à l'adresse `192.168.1.100` en tant que `username`, en utilisant la wordlist `wordlist.txt`.
```
hydra -l username -P wordlist.txt ssh://192.168.1.100
```

### FTP
_Simplement remplacer `ssh` par `ftp`_

### HTTP
_Simplement remplacer `ssh` par `http-get`_

[Hydra notes](https://github.com/gnebbia/hydra_notes)