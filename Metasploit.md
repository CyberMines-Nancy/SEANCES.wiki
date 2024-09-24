## Présentation de Metasploit

[Metasploit](https://www.metasploit.com/) est principalement un logiciel d'exploitation de failles de sécurité connues (ou du moins c'est pour cela qu'il sera utilisé à CyberMines). Il permet d'écrire ses propres exploits et de les partager avec la communauté. Le logiciel est en partie open-source et possède une version payante. 

## Utilisation
Pour lancer le framework, il suffit de taper ```msfconsole``` dans votre terminal. 
![image](https://github.com/user-attachments/assets/89d414b7-1751-4488-a292-65a1c0a05453)

A partir de là, vous avez accès à toute les commandes de Metasploit, pour utiliser un exploit particulier, il faut faire la commande suivante : 

```use chemin_de_l_exploit```

Après avoir défini l'exploit à utiliser vous devez le configurer à votre guise ; pour savoir les champs à remplir il suffit de taper ```info``` et metasploit vous montrera les champs obligatoires à remplir avec leur description. Pour mettre à jour les arguments il faut utiliser la commande ```set ARGUMENT VALEUR```

Après avoir configuré votre exploit, il suffit de lancer la commande ```run``` et laisser la magie opérer. 

## Exemple sur la room FowSniff
Nous allons utiliser un exploit de bruteforce sur le serveur mail (pop3) de l'entreprise FowSniff. L'exploit que nous allons utiliser se situe à ```auxiliary/scanner/pop3/pop3_login```. Nous utilisons donc la commande ```use auxiliary/scanner/pop3/pop3_login``` pour charger notre exploit. 

![image](https://github.com/user-attachments/assets/7841a6d9-657b-4c67-835a-ed5b46916de0)

Lançons ensuite la commande ```info``` pour voir les arguments nécessaires à rentrer : 

![image](https://github.com/user-attachments/assets/09a58b48-8d12-40fd-9fed-ea8a7faa46c2)

Suite aux indications fournies dans la room, l'objectif est de casser le mot de passe de l'utilisateur seina. Pour cela, on commence par exécuter la commande set USER seina. Ensuite, il faut spécifier le fichier contenant les mots de passe à utiliser pour l'exploit avec la commande set PASS_FILE password.txt (en supposant que la liste de mots de passe se nomme bien password.txt). Enfin, pour définir la cible de l'attaque, on met à jour l'argument RHOSTS en exécutant la commande set RHOSTS 10.10.43.1, en remplaçant l'IP par celle de la cible. Il suffit finalement de taper la commande ```run``` pour lancer l'exploit. 