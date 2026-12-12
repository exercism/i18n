# À propos

Les **compréhensions de listes** (`[...]`) de MoonScript offrent une syntaxe déclarative pour construire, à partir de boucles et de filtres, des tableaux indexés à partir de 1.

## Syntaxe et formes

Chaque compréhension de liste évalue une expression de sortie à chaque itération d'une ou plusieurs clauses `for`, puis rassemble les résultats dans une nouvelle séquence :

- **Itération sur une séquence** : `[expr for item in *seq]` (y compris les tranches de plages comme `*seq[2, 4]`).
- **Plage numérique** : `[expr for i = start, stop]` ou `[expr for i = start, stop, step]` (`stop` inclus, `step` valant `1` par défaut).
- **Filtrage** : `[expr for item in *seq when condition]` saute les itérations où `condition` vaut `false` ou `nil`.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

Ce sont les crochets qui en font une compréhension.
Sans eux, une clause `for` placée après une instruction n'est qu'une boucle d'une seule ligne, qui ne construit pas de tableau.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## Compréhensions à plusieurs `for` et position du `when`

Tu peux enchaîner autant de clauses `for` que tu veux dans un même `[...]`.
Les clauses s'exécutent de gauche à droite, de la boucle la plus externe à la plus interne, et chaque clause `for` peut être accompagnée de sa propre condition `when` :

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

Les compréhensions à plusieurs `for` sont particulièrement pratiques pour aplatir une séquence de séquences (`[item for inner in *outer for item in *inner]`) ou pour construire toutes les combinaisons à partir de plusieurs séquences.

## Comment les compréhensions se compilent en Lua

MoonScript compile une compréhension de liste en une table locale `_accum_0` et un compteur `_len_0`, à l'intérieur d'un bloc de portée Lua `do ... end`, ce qui évite le coût de `table.insert` à chaque itération :

```lua
-- doubled = [n * 2 for n in *nums]
local doubled
do
  local _accum_0 = { }
  local _len_0 = 1
  for _index_0 = 1, #nums do
    local n = nums[_index_0]
    _accum_0[_len_0] = n * 2
    _len_0 = _len_0 + 1
  end
  doubled = _accum_0
end
```

Si l'expression de sortie vaut `nil` pour une itération qu'aucune condition `when` n'a sautée, `_len_0` est tout de même incrémenté et crée un trou `nil` dans la séquence.
Utilise toujours `when` pour écarter les éléments indésirables plutôt que de renvoyer `nil`.

## Convention de style du parcours

Par convention du parcours, privilégie les compréhensions de listes aux boucles `for` impératives qui appellent `table.insert` sur un `{}` vide, dès lors que la transformation ou le filtre tient proprement dans une compréhension.
Réserve les boucles `for` sur plusieurs lignes à une logique complexe avec état, là où une compréhension serait plus difficile à lire.
