# Indices

## Général

- Chaque procédure renvoie une procédure, donc son corps est un `lambda`.
- Le `lambda` peut utiliser les paramètres de la procédure qui l'entoure : c'est ce qui en fait une fermeture.
- Une transformation renvoie ses nouvelles coordonnées sous forme de tableau, donc récupère-les avec `car` pour la première, et avec le `car` du `cdr` pour la seconde.
  Le fichier `about.md` du [concept Listes][concept-lists] présente `cadr`, un raccourci pour ça.
- La [section R6RS sur les procédures][ref-r6rs-lambda] décrit `lambda`.

## 1. Traduis les coordonnées

- Le `lambda` prend les coordonnées du point, et les distances viennent des paramètres de `translate2d` lui-même.

## 2. Mets les coordonnées à l'échelle

- C'est la même forme que pour la tâche 1, avec un calcul différent.

## 3. Combine deux transformations

- `f` et `g` sont des procédures, donc le `lambda` peut les appeler.
- `g` prend deux nombres, mais `f` renvoie un tableau de deux nombres.
- Un `let` peut nommer le résultat de `f`, ce qui te permet d'en extraire les coordonnées.

## 4. Garde les formes sur le canvas

- `let*` peut nommer le résultat de `f`, puis chacune de ses coordonnées.
- Une comparaison comme `<=` peut prendre plus de deux arguments, ce qui rend la vérification d'un intervalle plus courte.
- Les deux coordonnées doivent être sur le canvas, alors combine les deux vérifications avec `and`.

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
