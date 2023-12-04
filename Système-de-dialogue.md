Système de dialogue
-------------------

Le système de dialogue contient **5 classes** principales:

* Condition : Prérequis à atteindre, par exemple trouver un objet spécifique.
* Replique : Ligne de dialogue, elle contient le texte, le parleur, et enfin une Liste de condition qui doit être remplie avant de pouvoir voir la ligne de dialogue.
* Conversation : Liste de Replique, qui contient une Liste de condition devant être remplie pour être déclenché.
* ConversationList : Liste de Conversation avec plusieurs fonctions utiles.

### FONCTIONNEMENT

Un PNJ (Personnage Non Joueur) sera en possession d'une liste de Conversation possibles. 
Les conversations dans cette liste seront en rapport avec ce PNJ en particulier, et seront dans un ordre défini par priorité.

Quand on veut parler avec ce PNJ spécifique, la liste de conversation possible sera filtrée pour n'inclure seulement celles qui ont toutes les conditions remplies.

Conversation a 3 fonctions principales : `start`, `next_line`, `display_bubble`; ainsi que l'index de la ligne actuelle, et la liste de Replique.

* `start` : Filtre les lignes invalides puis appelle `next_line`
* `next_line` : Vérifie qu'il y a une ligne qui suit, passe à la ligne suivante, puis appelle `display_bubble` 
  Si `next_line` n'a pas de ligne suivante, next\_line retournera null
* `display_bubble` : Appelle le Parleur (accessible depuis une référence dans la ligne de dialogue actuelle) pour qu'il affiche une bulle avec cette ligne de dialogue.

### PROBLEMES ACTUELS

~~Je vois pas comment afficher les dialogues quand on passe a la prochaine ligne~~ 
Solution trouvée : Créer une fonction `display_bubble` chez chacun des Parleurs, appelée a chaque fois que `next_line` change de ligne.

~~Aucune idée de comment mettre à jour les conditions des conversations. Par exemple, si le joueur gagne un objet, comment est ce que les lignes de dialogue peuvent elles accéder à cette information ?~~ 
Solution trouvée : Créer une classe DialogueManager avec toutes les conditions qui ont été remplies jusque là, puis quand une conversation doit commencer, check si les conditions sont remplies en vérifiant le DialogueManager avec les conditions du même nom.

### AJOUTS ADDITIONNELS QUI ARRIVENT

Choix dans les dialogues