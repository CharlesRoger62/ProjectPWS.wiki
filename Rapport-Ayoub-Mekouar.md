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
## Taches effectuées : voir les issues
## A propos du Git : 
### Nos branches : 
   -Main : production
   -Unreviewed-Works : branche de développement
Nous avons opté pour une stratégie des plus standard et des plus efficaces. Nous avons choisis de créer une branche par fonctionnalité principale de notre projet. Au terme d'un travail potable et fonctionnel un merge (ou rebase) se fait sur la Branche Unreviewed-Woks. Une fois par semaine une pull request serait faîte depuis unreviewed-works vers main. le code reviewer se charge de revoir le code le linter et donner d’éventuelles améliorations possibles. Malheureusement seule une pull request fût faite car à chaque fin de semaine nous avons encore du code non potable dans unreviewed-works malgré des avancements significatifs. Lors d'un merge vers unreviewed-works chacun doit s'assurer d'une gestion des conflits qui ne laisse pas d'erreur qui font planter l'application.

branche par composant, branche par page 

