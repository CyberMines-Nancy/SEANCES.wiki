# Linux

## Le terminal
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
- `id` : permet de voir à quel groupe appartient l'utilisateur
- `find` : permet à l'aide d'expression régulière de chercher des fichiers
> [!TIP]
> * Pour rechercher des fichiers avec un certain type de nom (par exemple finissant pas "js", on peut utiliser la commande `find -L /var/www -name "*.js"`
> * Pour rechercher les fichiers appartenant au groupe "user", on peut utiliser la commande : `find / -group users -type f 2>/dev/null`

## Histoire de Linux
Linux a été développé par Linus Torvalds en 1991 et désigne originalement le noyau constituant le système d'exploitation GNU/Linux. Un noyau est un programme qui gère les [ressources](https://fr.wikipedia.org/wiki/Ressource_(informatique)) de l’[ordinateur](https://fr.wikipedia.org/wiki/Ordinateur) et permet aux différents composants — [matériels](https://fr.wikipedia.org/wiki/Mat%C3%A9riel_informatique) et [logiciels](https://fr.wikipedia.org/wiki/Logiciel) — de communiquer entre eux. GNU (GNU is not UNIX) désigne quant à lui l'ensemble des programmes permettant d'interagir avec le noyau (cat, ls, cd...). 

