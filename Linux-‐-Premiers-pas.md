# Linux

# Le terminal
Loin d'être exhaustive, cette liste présente les commandes (terminal Unix) les plus utiles.
- `whoami` : affiche l’id de l’utilisateur
- `cd <dossier>` : (change directory) ouvre le sous-dossier <dossier>
> [!TIP]
> Pour revenir dans le dossier parent, utiliser `cd ..`
- `pwd` vous permet de connaitre le chemin absolu du dossier courant
- `cat "fichier"`: permet d'afficher l'ensemble de "fichier"
> [!TIP]
> Vous pouvez utiliser respectivement 'head' et 'tail' pour afficher les 10 premières (resp les 10 dernières) si le fichier est long
- `mkdir "nom_de_dossier"` : permet de créer un dossier dans le dossier courant
- `cp fichier1 dossier` : copie "fichier1" dans "dossier" 
> [!TIP]
> Il est possible de copier davantage de fichiers d'un coup avec `cp fichier1 fichier2 ... fichierN dossier`
- `ls` : (listing) affiche l’ensemble des fichiers et/ou dossiers contenu dans le dossier courant
> [!TIP]
> Utiliser le flag `-a`, pour afficher même les fichiers et dossiers cachés.