Dans cet article, on voit comment affronter sa première room TryHackMe. La room prise en exemple est [Basic Pentesting](https://tryhackme.com/r/room/basicpentestingjt).

### Préliminaire
Pour lancer une room, vous avez besoin d'être connecté à un compte TryHackMe. Avoir un compte premium possède de nombreux avantages, mais toutes les rooms proposées au cours de cette année seront des _Free Room_, c'est-à-dire faisable sans compte premium.

### Rejoindre la room
Depuis la page de la room, la première étape est de la rejoindre, avec _Join Room_.

Ensuite, on peut lancer son _AttackBox_. Une [AttackBox](https://help.tryhackme.com/en/articles/6721845-the-attackbox-explained) est une machine virtuelle prête à l’emploi proposée par TryHackMe. Elle permet de travailler sur la room en utilisant un système Linux (distribution Ubuntu) avec tous les outils nécessaires déjà installés. Pendant la room, on n'interagira donc directement qu'avec le site web de TryHackMe.

> [!NOTE]
> Sans compte Premium, on ne peut pas lancer d'AttackBox pendant plus d'une heure par jour.

Ci-dessous, le lancement de l'AttackBox. Cela prend un certain temps.

<img width="1070" alt="lancement attackbox" src="https://github.com/user-attachments/assets/ea24f667-cc83-4973-9934-f0bcb346c599">

Une alternative aux AttackBox existe; lancer une machine virtuelle depuis sa propre machine. C'est largement faisable et possède des avantages, mais on préferera la première solution au cours des séances du mercredi.

### Manipuler l'AttackBox
Par défaut, l’AttackBox s’affiche en _Split View_, c’est-à-dire que vous avez d’un côté de votre écran la room et de l’autre la machine virtuelle. Vous pouvez également choisir de détacher la machine virtuelle pour l’afficher dans un autre onglet.

Si vous n’avez jamais utilisé de machine virtuelle auparavant, voyez l’AttackBox comme une autre machine sur lequel un système différent est installé. Vous pouvez la manipuler naturellement avec votre souris et votre clavier. Avec un compte gratuit, l’AttackBox n’a pas accès à Internet, mais ce n’est pas un problème.

Un point à noter concerne les copier-coller. Vous avez besoin d’une “interface” entre les presse-papiers de votre propre machine et celui de l’AttackBox. Cela est assuré par l’un des trois outils situés à gauche de l’AttackBox. Par exemple, vous pouvez l’utiliser pour coller l’adresse IP de la machine cible depuis la consigne de la room.

<img width="1070" alt="paste" src="https://github.com/user-attachments/assets/293fe913-45a3-45e8-8a8a-86c5c8ce2f55">


### Lancer la machine cible
Dans de nombreux cas, une machine "cible" (_Target Machine_) est associée. Il s'agit de la machine que l'on doit "attaquer", sur laquelle on doit trouver des informations, réussir à élever nos privilèges (_privilege escalation_), etc.

On la lance en cliquant sur _Start Machine_, généralement depuis la _Task 1_. Une fois lancée (et après un certain délai), ses informations apparaissent dans _Target Machine Information_. On trouvera en particulier son adresse IP et, comme pour l'AttackBox, un délai d'expiration (que l'on peut toutefois ici étendre).

<img width="710" alt="target machine info" src="https://github.com/user-attachments/assets/94654c0d-6feb-4227-b82c-021267b9a0e2">


> [!IMPORTANT]
> Notez bien que cette machine cible et votre AttackBox sont **deux machines distinctes**. Elles sont néanmoins connectées au même réseau, comme en témoigne le fait que leurs adresses IP commencent toujours par les mêmes nombres.

### Hacker !
Tout est prêt pour avancer dans la room.