![0*GJqVesB1TRqlSj_e](https://github.com/user-attachments/assets/3a08e10e-1fee-4738-a83e-a1679e0f8f97)

[John the Ripper](https://www.openwall.com/john/) est un logiciel open-source de cassage de mots de passe.

L'un de ses avantages est qu'il inclut l'autodétection des fonctions de hachage utilisées (MD5, Blowfish, Kerberos, etc.).

### Exemple d'utilisation
La commande suivante essaye de casser les mots de passes hachés présents dans le fichier `passwd`, en se basant sur la wordlist `password.lst`. Le flag `--rules` indique à l'outil d'enrichir la wordlist en appliquant certaines transformations classiques.
```
john --wordlist=password.lst --rules passwd
```


### [Documentation](https://www.openwall.com/john/doc/)