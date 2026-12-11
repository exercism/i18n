# Indices

## Général

- Utilise `string match ?-nocase? pattern string` pour toutes les tâches.
- Entoure toujours d'accolades `{...}` les motifs _glob_ littéraux, afin que Tcl n'interprète pas `[...]` ni `\` avant l'exécution de `string match`.
- Consulte la [page de manuel de `string` de Tcl][tcl-string] pour tous les détails sur la syntaxe de `string match` et des motifs _glob_.

## 1. Fais correspondre un chemin à un motif _glob_

- Passe directement `$pattern` et `$path` à `string match`.

## 2. Fais correspondre un chemin sans tenir compte de la casse

- Passe l'option `-nocase` avant `$pattern` et `$path` dans `string match`.

## 3. Vérifie la présence d'un chemin d'API versionné

- Combine le préfixe littéral `/api/v`, une classe de caractères à un seul chiffre `[0-9]`, un `/` littéral et `*` pour tout chemin qui suit.

## 4. Détecte une route avec caractère générique

- Échappe l'astérisque littéral avec `\*`, et entoure-le de caractères génériques `*` des deux côtés pour correspondre n'importe où dans `$route`.

## 5. Valide un _tag_ entre crochets

- Échappe le crochet ouvrant et le crochet fermant en `\[` et `\]`.
- Combine `?` (un caractère) avec `*` (zéro ou plusieurs caractères) entre les crochets pour exiger au moins un caractère à l'intérieur.

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
