##Folder

votre robot doit être placé dans le dossier 'robots' à la racine du projet. Il doit avoir un nom unique formatté comme suite :

> robot-1.js

Le chiffre 1 représente l'id personnel du robot.


##La classe Robot

Cette classe est la base pour construire un nouveau Robot


###Constructor

La syntaxe du constructeur prend 3 arguments:

1. (string) Le nom de votre robot
2. (int) l'id de votre robot
3. (string) Le nom de l'auteur


###Basic architecture

La meilleur strucutre pour instancier votre Robot est de le placé dans une _closure _. Les méthodes _init _et _update _sont impératives.

Votre robot doit impérativement avoir la  forme suivante :

`(function(){

	var robby = new Robot('robby', 1, '@rdad');

	robby.init = function(){
	}

	robby.update = function(){ 
	}

	robotWalken.add_participation(robby);
})();`


###Init method

Est appelée une seule fois au début. Permet d'initialiser vos variables privées


###Update method

Appelée à chaque cycle de jeux. Dans  cette fonction vous pouvez utiliser les méthodes du robot afin de calculer votre prochaine action.

Cette action doit être unique.


##Participation

Quand vouss lancez une Map, le bouton configuration vous permet de selectionner les robots aui vont participer. Un nombre de robot maximum est indiqué sur la  première page.

Votre selection est mémorisée localement.
