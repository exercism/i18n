# Indices

## Général

- Entoure toujours d'accolades les expressions de condition de `for` et de `while` (`for {set i 0} {$i < $len} {incr i}` et `while {$days < $len}`), et n'enferme pas les sous-expressions des conditions dans `[expr {...}]`.
- Privilégie `foreach` pour parcourir tous les éléments d'une liste dans l'ordre, et `for` pour travailler avec des bornes d'indices précises ou des pas personnalisés.
- Les commandes de boucle de Tcl renvoient `""`, donc initialise une variable accumulatrice avant la boucle et renvoie-la ensuite.
- Consulte le [concept Boucles][loops], le [concept Listes][lists], ainsi que les pages du manuel officiel de Tcl 9.0 pour [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break] et [`continue`][tcl-continue].

## 1. Calcule le nombre total d'oiseaux en visite

- Utilise `foreach` pour parcourir chaque relevé quotidien de `$birdsPerDay` (en passant comme premier argument un nom de variable sans `$`).
- Ajoute le relevé de chaque jour à un total courant avec `incr`.

## 2. Calcule le nombre d'oiseaux en visite pendant une semaine donnée

- Calcule l'indice de début de `$week` avec `expr {($week - 1) * 7}`, puis l'indice de fin (exclu) `7` jours plus loin.
- Utilise une boucle `for` de l'indice de début à l'indice de fin, en accédant à chaque élément avec `lindex`.

## 3. Corrige une erreur de comptage

- N'oublie pas que `incr` accepte un argument de pas (`incr i 2`), que tu peux placer directement dans le script `next` d'une boucle `for`.
- Lis l'élément courant avec `lindex`, ajoute `1`, puis mets à jour la variable locale `birdsPerDay` à l'indice `$i` avec `lset`.

## 4. Trouve combien de jours il a fallu pour atteindre un nombre d'oiseaux cible

- Traite le cas `$target <= 0` dès le départ en renvoyant `0`.
- Utilise une boucle `while` qui continue tant qu'il reste des jours dans `$birdsPerDay` et que ton total cumulé est encore inférieur à `$target` (ou sors plus tôt avec `break` dès que `$total >= $target`).
- Une fois la boucle terminée, vérifie si `$total` a atteint `$target` pour choisir entre renvoyer le nombre de jours ou `-1`.

## 5. Additionne les nombres d'oiseaux des jours chargés avant une panne de caméra

- Parcours `$birdsPerDay` avec `foreach` pour examiner le relevé de chaque jour.
- Si le relevé vaut `-1`, sors immédiatement de la boucle avec `break`.
- Si le relevé est inférieur à `5`, saute le reste de l'itération avec `continue` avant de l'ajouter à ton total de jours chargés.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
