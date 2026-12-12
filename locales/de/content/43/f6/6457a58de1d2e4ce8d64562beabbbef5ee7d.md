# Überblick

**List Comprehensions** in MoonScript (`[...]`) bieten eine deklarative Syntax, mit der du 1-basierte Sequenztabellen aus Schleifen und Filtern aufbaust.

## Syntax und Formen

Jede List Comprehension wertet einen Ausgabeausdruck für jede Iteration einer oder mehrerer `for`-Klauseln aus und sammelt die Ergebnisse in einer neuen Sequenz:

- **Iteration über eine Sequenz**: `[expr for item in *seq]` (auch über Ausschnitte wie `*seq[2, 4]`).
- **Numerischer Bereich**: `[expr for i = start, stop]` oder `[expr for i = start, stop, step]` (`stop` ist eingeschlossen, `step` ist standardmäßig `1`).
- **Filtern**: `[expr for item in *seq when condition]` überspringt Iterationen, bei denen `condition` `false` oder `nil` ist.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

Die eckigen Klammern sind es, die daraus eine Comprehension machen.
Ohne sie ist eine `for`-Klausel nach einer Anweisung eine einzeilige Schleife, die keine Tabelle aufbaut.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```


## Mehrfach-`for`-Comprehensions und die Platzierung von `when`

Du kannst beliebig viele `for`-Klauseln in ein einziges `[...]` verketten.
Die Klauseln werden von links nach rechts ausgeführt, von der äußersten bis zur innersten Schleife, und jede `for`-Klausel kann eine eigene `when`-Bedingung mitbringen:

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

Mehrfach-`for`-Comprehensions sind besonders praktisch, um eine Sequenz von Sequenzen abzuflachen (`[item for inner in *outer for item in *inner]`) oder alle Kombinationen aus mehreren Sequenzen zu bilden.

## Wie Comprehensions nach Lua kompiliert werden

MoonScript kompiliert eine List Comprehension in eine lokale Tabelle `_accum_0` und einen Zähler `_len_0` in einem Lua-Block `do ... end`. So vermeidest du den Overhead von `table.insert` bei jeder Iteration:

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

Ergibt der Ausgabeausdruck bei einer Iteration `nil`, ohne dass eine `when`-Bedingung diese Iteration überspringt, wird `_len_0` trotzdem erhöht und es entsteht ein `nil`-Loch in der Sequenz.
Nutze immer `when`, um unerwünschte Elemente herauszufiltern, statt `nil` zurückzugeben.

## Stilkonvention im Track

Laut Konvention des Tracks sind List Comprehensions imperativen `for`-Schleifen vorzuziehen, die `table.insert` auf einem leeren `{}` aufrufen, wann immer die Transformation oder der Filter sauber in eine Comprehension passt.
Mehrzeilige `for`-Schleifen sind für komplexe zustandsbehaftete Logik reserviert, bei der eine Comprehension schwerer zu lesen wäre.
