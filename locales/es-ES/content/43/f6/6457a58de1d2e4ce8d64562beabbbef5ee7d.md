# Acerca de

Las **comprensiones de listas** (`[...]`) de MoonScript ofrecen una sintaxis declarativa para construir tablas de secuencia con índices que empiezan en 1 a partir de bucles y filtros.

## Sintaxis y formas

Cada comprensión de listas evalúa una expresión de salida en cada iteración de una o varias cláusulas `for` y recoge los resultados en una secuencia nueva:

- **Iteración sobre una secuencia**: `[expr for item in *seq]` (incluidos los rangos con segmentos como `*seq[2, 4]`).
- **Rango numérico**: `[expr for i = start, stop]` o `[expr for i = start, stop, step]` (`stop` incluido, y `step` vale `1` por defecto).
- **Filtrado**: `[expr for item in *seq when condition]` omite las iteraciones en las que `condition` es `false` o `nil`.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

Los corchetes son lo que la convierte en una comprensión.
Sin ellos, una cláusula `for` después de una instrucción es un bucle de una sola línea, que no construye una tabla.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## Comprensiones con varios `for` y posición de `when`

Puedes encadenar tantas cláusulas `for` como quieras dentro de un mismo `[...]`.
Las cláusulas se ejecutan de izquierda a derecha, desde el bucle más externo hasta el más interno, y cualquier cláusula `for` puede llevar su propia guarda `when`:

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

Las comprensiones con varios `for` resultan muy prácticas para aplanar una secuencia de secuencias (`[item for inner in *outer for item in *inner]`) o para generar todas las combinaciones a partir de varias secuencias.

## Cómo se compilan las comprensiones a Lua

MoonScript compila una comprensión de listas en una tabla local `_accum_0` y un contador `_len_0` dentro de un bloque de scope `do ... end` de Lua, lo que evita la sobrecarga de `table.insert` en cada iteración:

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

Si la expresión de salida se evalúa como `nil` en una iteración que ninguna guarda `when` haya omitido, `_len_0` se incrementa igualmente y crea un hueco de `nil` en la secuencia.
Usa siempre `when` para filtrar los elementos que no quieras, en lugar de devolver `nil`.

## Convención de estilo del track

Por convención del track, siempre que la transformación o el filtro encajen bien en una comprensión, conviene preferir las comprensiones de listas a los bucles `for` imperativos que llaman a `table.insert` sobre un `{}` vacío.
Reserva los bucles `for` de varias líneas para la lógica compleja con estado, en la que una comprensión sería más difícil de leer.
