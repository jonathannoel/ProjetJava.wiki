## Présentation 

L'application "Bataille Navale" est un jeu à 2 joueurs en réseau ou bien à jouer seul contre l’ordinateur. 
Chaque joueur dispose de plusieurs bateaux placés sur une grille de 10x10 cases qui lui est propre. 
A tour de rôle, les joueurs indiquent une case à attaquer de la grille de l’adversaire, et ce afin de tenter de couler les bateaux adverses. 
Dès que l'un des joueurs a coulé tous les bateaux de son adversaire, il a gagné la partie. 

## Première étape du jeu : le placement des bateaux 

Pour chacun des 2 joueurs, l'application place aléatoirement des bateaux sur une grille de 10x10 cases. 
Les bateaux qui sont placés sont les suivants : 

* 1 porte-avion de 5 cases
* 2 croiseurs de 4 cases 
* 2 frégates de 3 cases 
* 3 zodiacs de 2 cases 

Les cases des bateaux doivent bien entendu être en ligne droite. Deux bateaux ne peuvent évidemment pas se superposer. Par contre, ils pourront être placés l'un à côté de l'autre (avoir des côtés communs). 

## Deuxième étape du jeu : la partie proprement dite 

Le joueur commence la partie en introduisant la cellule adverse qu’il aimerait attaquer. Si un bateau est présent sur cette case, l'application signale qu'un bateau est touché. Si aucun bateau n'est présent sur celle-ci, l'application signale qu'il s'agit d'un coup "à l'eau". 

## Fin du jeu 

Dès que l'un des 2 joueurs a touché toutes les cases contenant tous les bateaux de son adversaire, ce joueur est le gagnant de la partie : l'application signale que ce joueur a gagné. Ensuite, le joueur à la possibilité de recommencer une partie.    

## Utilisation   

Le jeu sera utilisable non seulement en interface console, mais aussi sur en interface graphique qui aura comme taille +- 600px et qui aura l’avantage d’avoir une vue plus détaillée du jeu.  Le jeu pourra être joué par deux personnes via deux terminaux différents.