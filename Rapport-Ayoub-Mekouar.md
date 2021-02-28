Un document pdf (max 5 pages) qui contient : 
Stratégie employée pour la gestion des versions avec Git
Solutions choisies
-Préciser pourquoi
-Quelles sont les alternatives ?
Difficultés rencontrées
-Impacts
-Solutions / Blocages
Temps de développement / tâche
Code
Commenter une fonction ou un composant (max 100 lignes) que vous avez écrit et qui vous semble élégant ou optimal 
Commenter une fonction ou un composant (max 100 lignes) que vous avez écrit et qui mériterait une optimisation ou amélioration
# Identifiant Git Hub : Ayoub555555
## Taches effectuées : voir les issues => 
- Afficher le Tableau des départements lors du clique sur un département front
- Faire un loader qui se lance à l’exécution de l'application qui charge toutes les données dans des objets pour éviter les temps de chargement back front
- Nav Bar front
- Router front
- Tableau back front
- Ecrire dans le wiki les problemes rencontres et les solutions apportées documentation
- Authentification basic back front
- Formulaire de contact front
- Tester les api avec post man et avoir une collection complète back
- Ecrire les différentes fonctions CRUD de la BDD back
- Finaliser la structure de données back
## A propos du Git : 
### Nos branches : 
   -Main : production
   -Unreviewed-Works : branche de développement
Nous avons opté pour une stratégie des plus standard et des plus efficaces. Nous avons choisis de créer une branche par fonctionnalité principale de notre projet. Au terme d'un travail potable et fonctionnel un merge (ou rebase) se fait sur la Branche Unreviewed-Woks. Une fois par semaine une pull request serait faîte depuis unreviewed-works vers main. le code reviewer se charge de revoir le code le linter et donner d’éventuelles améliorations possibles. Malheureusement seule une pull request fût faite car à chaque fin de semaine nous avons encore du code non potable dans unreviewed-works malgré des avancements significatifs. Lors d'un merge vers unreviewed-works chacun doit s'assurer d'une gestion des conflits qui ne laisse pas d'erreur qui font planter l'application. Nous aurions put faire une branche par composant mais nous aurions eu des soucis pour s'y retrouver dans les commits car parfois un composant a besoin d'autres. Nous aurions pût aussi faire une approche par page mais vu que dans nos pages 

## Solutions choisies
### Afficher le Tableau des départements lors du clique sur un département front
Cette fonctionnalité est la table que l'on doit afficher afin de l’étailler un peu j'ai ajouté une pagination et un sorting en plus de la recupération des données depuis la BDD.
Décomposé en plusieurs composants (row, row data, tabheader et departementDataLoader). dont chacun fait une partie du travail ce qui a causé pas mal de problèmes pour passer les hooks entre les différents composants. Pour la pagination et le sorting je le fait directement dans le composant principal departement-data-tab pour éviter de perdre beaucoup de temps pour passer les state entre les composants. Un important composant de css a été implémenté en SASS afin de faire correspondre avec le thème dans departement-data-tab.css
En alternative j'aurais pût essayer de trouver un paquet de npm qui permet d’implémenter une table comme celle là. Un composant générique ce qui m'aurait fait gagner du temps mais qui n'aurait pas permit de démontrer mes compétences
### Faire un loader qui se lance à l’exécution de l'application qui charge toutes les données dans des objets pour éviter les temps de chargement back front
Etant à l'initiative de cette idée j'ai pas eu le temps de l’implémenter j'ai donc géré la promise dans mon composant, j'ai ajouté un load spinner mais que j'ai laissé en commentaire. l'idée est de charger directement un objet et non pas lancer la promise dans le composant afin de rendre le render du composant plus propre. L'alternative aurait été de faire ce que je n'ai pas fait.
### Nav Bar front
Au lieu d'une nav bar nous avons décider sur chacun des composant de mettre un bouton de retour afin de ne pas passer par la précédent du navigateur. 
j'ai fait un composant qui en gère deux et j'ai fait en sorte que l'authentification renvoi à la carte de la France afin de ne pas avoir de bouton de connexion qui ne servirait à rien dans notre cas. le bouton est générique mais pas vraiment car il n'est générique que pour les régions.
Une alternative aurait été de mettre une nav tout en haut de l'application afin de pouvoir aller vers le composant qui nous intérressé.
### Router front
A l'image de ce qu'on a vu en cours on a toutes les routes vers nos composants.
une alternative aurait été d'utiliser une autre librairie que react-router-dom pour gérer cette partie.





