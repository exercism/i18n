# Descrizione

Le **list comprehension** di MoonScript (`[...]`) offrono una sintassi dichiarativa per costruire tabelle sequenza con indici che partono da 1, usando cicli e filtri.

## Sintassi e forme

Ogni list comprehension valuta un'espressione di output a ogni iterazione di una o più clausole `for` e raccoglie i risultati in una nuova sequenza:

- **Iterazione su una sequenza**: `[expr for item in *seq]` (compresi gli intervalli con slice, come `*seq[2, 4]`).
- **Intervallo numerico**: `[expr for i = start, stop]` oppure `[expr for i = start, stop, step]` (`stop` incluso, con `step` che vale `1` per impostazione predefinita).
- **Filtro**: `[expr for item in *seq when condition]` salta le iterazioni in cui `condition` è `false` o `nil`.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

Le parentesi quadre sono ciò che rende un'espressione una list comprehension.
Senza di esse, una clausola `for` dopo un'istruzione è un ciclo su una sola riga: non costruisce una tabella.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## List comprehension con più `for` e posizione di `when`

Puoi concatenare un numero qualsiasi di clausole `for` dentro un'unica `[...]`.
Le clausole vengono eseguite da sinistra a destra, dal ciclo più esterno a quello più interno, e ogni clausola `for` può avere la propria guardia `when`:

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

Le list comprehension con più `for` sono particolarmente comode per appiattire una sequenza di sequenze (`[item for inner in *outer for item in *inner]`) o per costruire tutte le combinazioni a partire da più sequenze.

## Come vengono compilate le list comprehension in Lua

MoonScript compila una list comprehension in una tabella locale `_accum_0` e un contatore `_len_0` dentro un blocco di scope `do ... end` di Lua, evitando il costo di `table.insert` a ogni iterazione:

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

Se l'espressione di output vale `nil` in un'iterazione che nessuna guardia `when` ha saltato, `_len_0` viene comunque incrementato e si crea un buco `nil` nella sequenza.
Filtra sempre gli elementi indesiderati con `when` invece di restituire `nil`.

## Convenzione di stile del track

Per convenzione del track, preferisci le list comprehension ai cicli `for` imperativi che chiamano `table.insert` su un `{}` vuoto, ogni volta che la trasformazione o il filtro sta comodamente dentro una list comprehension.
Riserva i cicli `for` su più righe alla logica complessa con stato, dove una list comprehension sarebbe più difficile da leggere.
