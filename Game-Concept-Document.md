# Nom du groupe (studio)

Obedient Cat.
![obedient_cat](https://user-images.githubusercontent.com/45590488/228515332-893eb063-b832-41e8-b75f-4ef21e706e6c.png)


# Quel est le titre de votre jeu ?

Notre jeu s'appelle "PacketPanic"

# Comment se répartissent approximativement les rôles dans votre équipe ? (à choix: programmeur·se, game design, graphisme, son, narration, chef·fe de projet, ergonomie, playtesting, etc.)

Gilles : programmation, Design et implementation de l'interface graphique (GUI). 

Emiliano : Design graphique des éléments, ambiance, son

Lorenzo : Game level design, narration

Ugo : programmation du réseau, des niveaux

# En 200 mots max, quel est le pitch (actualisé) de votre jeu ?

Avec notre jeu nous voulons gamifier la transmission de données à travers l’internet. Le jeu consiste en la création d’un paquet de données qui doit traverser des parcours plus ou moins compliqués pour transmettre un message à la destination. Il s’agit donc d’un jeu de puzzle, où l’on « code » le paquet de façon qu’il suit un parcours déterminé par le joueur.

Il va y avoir plusieurs niveaux, avec plusieurs éléments qui vont être ajoutés au fur et à mesure de façon à représenter les différents éléments de l’internet, de ses protocoles et les complications qui peuvent apparaitre lorsqu’on transmet des données.

Le paquet devra traverser des passages à travers de nœuds différents, inspirés à des éléments réels, comme des passages à travers de VPN ou des nœuds de filtrage. Il faudra surtout passer à travers un nœud DNS, car sinon on ne connaitra même pas l’adresse de destination.

De cette façon on apprend aux joueurs comment les paquets doivent passer par plusieurs étapes et protocoles et comment les nœuds différents interagissent avec le paquet.


# Selon le schéma vu lors du premier cours (slide 23), décrivez de manière succinte (100 à 150 mots) comment la matière scientifique que vous prévoyez de gamifier dans votre jeu se répartit entre :

- thématisation (le contexte dans lequel prend place le jeu),
- incorporation (comment la matière scientifique devient mécanique de jeu), et
- transmission (ce qui est explicitement ou implicitement communiqué aux joueur·se·s).
- De plus, comment ces connaissances scientifiques seront-elles présentées, ou expliquées ? (Par ex. dans un mode d'emploi, un tutoriel, un écran de jeu, un écran de chargement, une interface, une cinématique, etc.)


Notre jeu présentera des concepts simplifiés des protocoles régissant Internet au travers d’analogies. Ainsi, la thématique du réseau est au cœur du jeu, à travers différents niveaux de réseaux, ainsi que par l’interface avec laquelle le joueur interagira qui évoquera les terminaux utilisée par les « administrateurs systèmes » d’Internet pour effectuer des commandes. 

Des connaissances sur les protocoles sont tout d’abord incorporées grâce au fonctionnement des différents « nodes » du réseau par lequel le joueur doit passer, et qu’il devra maîtriser pour atteindre son but. Puis ces connaissances liées aux nodes seront explicitées sous forme de paragraphes explicatifs à la fin d’un niveau pour illustrer l’analogie avec le monde réel.

Enfin, pour aider l’utilisateur à se repérer dans les commandes possibles, une documentation sera fournie, et contiendra elle aussi des connaissances liées aux réseaux.


# En 100 mots environ, décrivez le gameplay (comment se joue votre jeu) et une ou plusieurs mécaniques de votre jeu (ce qu'attend le jeu du joueur ou de la joueuse, quels sont les inputs possibles, comment le jeu les gère, quels feedbacks donne le jeu).

Le but du jeu est de concevoir un packet pour qu'il arrive à une destination sur un réseau. Le gameplay est formé en deux phases de jeu qui tournent en boucle, Design du packet à envoyer puis envoi du packet sur le réseau. La partie design demande au joueur d'écrire un morceau de pseudocode dans un éditeur de texte pour définir le comportement du packet avec les noeuds du réseau. Le "script" (Header du packet) évolue au fur et a mesure de la compréhension du réseau et de ses composants par le joueur. Une sorte de documentation archaïque est disponible au joueur sous l'éditeur pour l'aider.

Une fois que le joueur a fini, il peut envoyer son paquet sur le réseau et le voir se déplacer de noeud en noeud, en espérant atteindre sa destination, et analyser les règles qui dirigent ce réseau. Le but est de comprendre comment les différents noeuds traitent le paquet pour les utiliser a son avantage en essayant différents paquets. Les premiers niveaux serviront a comprendre la syntaxe et l'interaction avec les nodes, puis des concepts de réseau seront introduits avec des nodes plus complexes et des réseaux plus fournis.

# Quel moteur/plateforme/éditeur de jeu avez-vous choisi et pourquoi ? (Rien ne vous empêche de changer de moteur plus tard.)

Nous avons choisi de réaliser ce jeu en Godot. Parmi les moteurs de jeu que nous avons eu le temps de rechercher, Godot nous a paru comme étant flexible et relativement simple à exploiter. Nous n'avons pas besoin d'un moteur de jeu particulièrement puissant ou spécialisé, mais nous avons besoin de flexibilité.

# Quel(s) jeu(x) a ou ont inspiré votre démarche ?

3 jeux en particulier ont inspiré la conception de notre jeu. Tout d'abord, Bridge Simulator est un jeux où l'on construit des ponts dans le but de faire traverser des voitures d'un côté à un autre. On conçoit un pont puis on le teste et on change le design si la tâche n'a pas été réussie. C'est le même principe auquel nous pensons pour nos paquets, il faut d'abord concevoir les actions du paquet face aux différents modes puis voir s'il arrive à sa destination, si ce n'est pas le cas il faut recommencer. 

Deuxièmement, Mini Metro est un jeu où l'on conçoit un réseau de métro. Le côté réseau de ce jeu sert comme inspiration au design que nous envisageons pour notre jeu. Donc l'inspiration est purement pour la conception du jeu, pas vraiment pour le gameplay.

Dernièrement, Myst est un jeu où l'on doit résoudre des puzzles et l'histoire du jeu est révélée à travers des sauts temporels. Le joueur doit faire des choix à partir des informations acquises lors de ces sauts. Cela inspire le côté découverte, exploration et "reverse engineering" des différentes mécaniques de notre jeu.