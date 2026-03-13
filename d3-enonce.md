# Devoir 3 : Pile Chainée

## Contexte


Vous allez implémenter une pile (stack) pour stocker des entiers positifs en vous basant sur une liste doublement chainée comme structure sous-jacente. L’objectif du devoir est de compléter une petite partie de l’implémentation de la liste sous-jacente, puis d’utiliser cette liste pour implémenter la pile.

Le but du devoir est de vous faire pratiquer la différence entre un type de données abstrait (`Pile`) et une implémentation concrète (`ListeDoublementChainee`).

Vous pouvez supposer que les valeurs fournies aux méthodes sont valides; il n’est pas demandé de vérifier qu’elles sont positives.

Je vous donne les interfaces suivantes:

- `Liste` : une liste standard (add, get, set, remove, size)
- `Pile` : une pile standard (push, pop, top). Voir Capsule 5 du module 6.

et les classes:

- `Noeud` : englobe la valeur d'un entier positif
- `ListeDoublementChainee`: une implémentation de l'interface `Liste` comme une liste doublement chainée. Voir Capsule 4 du module 6. Inclut la classe `NoeudDouble`, qui est une sous-classe interne de la classe `Noeud`
- `PileChainee` : une implémentation de l'interface `Pile` qui utilise une `Liste`

Vous avez aussi:

- `Main`: pour expérimenter
- `Autograder` et `AutograderSansJunit`

## À faire

Vous devez implémenter les «TODO» suivants:

- `ListeDoublementChainee.add(int value)`
- `PileChainee.push(int value)`
- `PileChainee.pop()`
- `PileChainee.top()`
- `PileChainee.isEmpty()`

Les méthodes de `PileChainee` que vous implémentez doivent utiliser l'attribut interne `Liste elements`, défini dans la ligne 6 et initialisé dans la ligne 9 du constructeur de la classe. Vous ne devez pas ajouter d’attribut, ni utiliser un tableau ou une autre structure parallèle dans `PileChainee`. Toute la pile doit reposer sur l’attribut `elements`.

L’implémentation interne de la pile peut utiliser la liste `elements` de la manière que vous jugez appropriée, tant que le comportement externe de la pile respecte les opérations standards (`push`, `pop`, `top`).

Le comportement de `pop()` et `top()` lorsque la pile est vide est déjà spécifié dans les commentaires du code squelette. Référez-vous à ces commentaires et implémentez les méthodes en conséquence. Il n’est pas demandé d’ajouter une gestion particulière des exceptions dans ce devoir.

**Fichiers à modifier et à soumettre:**

- `ListeDoublementChainee.java`
- `PileChainee.java`

**Fichiers à NE PAS soumettre:**

Je remplacerai ces fichiers par mes propres versions lors de la correction. Toute solution qui dépend de modifications dans ces fichiers échouera. Assurez-vous donc que votre solution ne dépend pas de changements dans ces fichiers:

- `Autograder.java`
- `AutograderSansJunit.java`
- `Liste.java`
- `Main.java`
- `Noeud.java`
- `Pile.java`

## Vérification

Je vous fournis un fichier `Main.java` pour tester manuellement et des fichiers `Autograder.java` et `AutograderSansJunit.java` pour la notation.

## Compilation

Si vous le préférez, vous pouvez utiliser le `Makefile` fourni pour compiler et tester votre code:

- `make compile`: Vérifier que votre code compile.
- `make test`: Lancer les tests unitaires (JUnit).
- `make test-custom`: Lancer les tests unitaires sans JUnit.
- `make run`: Lancer la Main.

Le [Makefile](https://fr.wikipedia.org/wiki/Make) est fourni pour votre commodité et sera utilisé lors de la correction pour compiler et exécuter votre code. 

## Notes et consignes

- **Java pur seulement** : Pas de `ArrayList`, pas de `List`, pas de `Map`, pas de `Stream`. Utilisez uniquement des variables simples et des objets.
- **Exceptions** : Vous n'avez pas besoin de gérer les exceptions (try/catch) pour ce devoir.
- **IA Générative** : Comme pour les autres devoirs, ces tâches sont triviales pour une IA. L'objectif est que **vous** compreniez comment ces types de données abstraits se combinent. Copier une solution sans comprendre vous pénalisera dans l'examen final.
- Je vais compiler votre code sur Linux avec le Makefile donné.
- Tout code qui ne compile pas automatiquement  vaudra **0**. Assurez vous de bien nommer les fichiers soumis et d'organiser les classes dans les mêmes packages que dans le code squelette.
- Ce devoir comporte 10 tests unitaires. Chacun vaut 0.5 sur 5.
- Vous devez soumettre exactement ces deux fichiers: `ListeDoublementChainee.java` et `PileChainee.java`.


