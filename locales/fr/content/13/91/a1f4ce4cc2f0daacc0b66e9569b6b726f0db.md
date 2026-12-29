# Ajout aux instructions

## Spécificités de SNOBOL4

Le code dans `binary-search.sno` est exécuté une fois pour chaque test.
Avant chaque exécution, le test définit ces variables :

- `INPUT.ARRAY`, le tableau trié, une chaîne d'entiers séparés par `;`, par exemple `1;3;4;6;8;9;11`
- `INPUT.VALUE`, la valeur à chercher, un entier

Un tableau vide correspond à la chaîne nulle.

Place dans `RESULT` l'indice de la valeur dans le tableau, sous forme de nombre.
Le premier élément est à l'indice 0.

Si l'entrée n'est pas valide, place plutôt ce message d'erreur dans `RESULT` :

- `value not in array`
