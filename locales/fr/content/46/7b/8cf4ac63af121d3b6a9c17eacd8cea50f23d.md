# Tests

Chaque exercice dispose d'un programme de test, `test.sno`. Il lit le fichier de solution, le compile avec `CODE` et l'exécute une fois pour chaque cas de test.

Avant chaque exécution, le programme de test affecte les variables que lit ta solution : celles dont le nom commence par `INPUT.`, comme `INPUT.YEAR`, et `PROPERTY`, le nom de la propriété testée.
Ta solution dépose sa réponse dans `RESULT`.
Le squelette de chaque exercice montre les variables d'entrée qu'il utilise.

## Lance les tests

Depuis le dossier de l'exercice, lance :

```shell
snobol4 test.sno
```

Le programme affiche une ligne par test, qui se termine par `... OK` ou `... FAIL`, puis un résumé du genre `9 tests. 9 passes, 0 failures.`.
Son code de sortie est le nombre d'échecs.

Pour ne lancer que certains tests, indique leurs numéros :

```shell
snobol4 test.sno 2 5 7
```

Pour lister les tests et leurs numéros :

```shell
snobol4 test.sno -list
```

## Lance ta solution seule

La première ligne de chaque squelette lit l'entrée saisie au clavier quand tu lances la solution seule :

```snobol4
 INPUT.YEAR = IDENT(DESCRIPTION) INPUT
```

Le programme de test affecte `DESCRIPTION`, donc pendant les tests `IDENT` échoue et la ligne ne fait rien.
Pour voir ta réponse quand tu lances `snobol4 leap.sno` et saisis une année, ajoute `OUTPUT = RESULT` juste avant la ligne `END`.

## Écris ta solution

- Garde toute ta solution au-dessus de la ligne `END` du fichier de solution.
- Ne saute pas vers `END` depuis ta solution.
  Laisse-la s'arrêter au bout de sa dernière instruction, ou saute vers une étiquette de ton cru placée juste avant `END`.
- Les lignes de commentaire, qui commencent par `*`, et les lignes de continuation, qui commencent par `+` ou `.`, fonctionnent comme dans n'importe quel programme SNOBOL4.
- Les variables conservent leur valeur d'un test à l'autre, alors affecte chaque variable avant de l'utiliser.
