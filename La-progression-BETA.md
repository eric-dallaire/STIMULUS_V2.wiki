## LA PROGRESSION
_Ceci est une version beta expérimentale de la progression._

[Voir la vidéo explicative de la progression](https://www.youtube.com/watch?v=xIBZQgBhQBM&ab_channel=Dahakar)

La progression se base sur un système de status qui est unique à chaque noeud et à chaque étudiant du groupe.

Parlons avant tout de la base de données. Il y a deux tables qui sont utilisés pour contrôler la progression des étudiants.

## LA BASE DE DONNÉES

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/82b66dc6-54d2-4634-9818-2011ae792aa4)

La table _Noeud_ possède une colonne status où 3 status sont possibles.

le status 0 est le status du noeud initial, créer automatiquement lors de la création du graph. Il ne peut pas être consulté et ne sert qu'à contenir d'autre noeuds.

Le status 1 correspond au status bloqué du noeud.

le status 2 correspond au status débloqué du noeud.

Mais nous allons y revenir.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/111eaa2e-e080-480f-8aa6-b64b160ebf68)

La table _Noeud_Etudiant_ contient une instance entre chaque noeud et chaque étudiant du groupe que possède le graphe.

Noté ici que cette table possède également un status.

Le status 1 correspond au noeud bloqué par le professeur.

Le status 2 correspond au status non consulté (couleur rouge).

le status 3 correspond au status en cours (couleur jaune).

le status 4 correspond au status complété (couleur verte).

le status 5 correspond à un noeud bloqué par la progression. Lorsque le noeud parent de celui-ci n'est pas complété, il sera bloqué par la progression.


