# Iteración de listas

Tcl trata la iteración sobre listas como un patrón general y componible que comparten `foreach`, `lmap` y `lfilter`.
Junto con `lseq` para generar rangos numéricos, estos comandos te permiten construir, transformar, filtrar y recorrer listas sin contadores de índice manuales ni variables acumuladoras mutables.

## `foreach` con varias variables

En su forma general, `foreach` acepta uno o más pares de listas de variables y listas de valores antes del cuerpo del bucle:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Cuando una lista guarda registros agrupados de forma secuencial (como pares clave-valor, coordenadas o tablas planas), pasa una lista entre llaves con los nombres de las variables como `varlist1`:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Si la longitud de la lista no es un múltiplo exacto de la cantidad de variables, las variables que sobren en la última iteración se establecen en `""`:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` con varias listas

Para recorrer dos o más listas al unísono, alterna argumentos de lista de variables y de lista de valores antes del cuerpo:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

El bucle se ejecuta tantas iteraciones como requiera la lista más larga.
Las listas más cortas devuelven `""` una vez que se agotan sus elementos.
También puedes combinar el desempaquetado de varias variables con la iteración de varias listas en una sola llamada a `foreach`:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Transformar listas con `lmap`

`lmap` usa la misma sinopsis que `foreach`, pero devuelve una lista nueva con el resultado del cuerpo de cada iteración:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

Usar `continue` dentro de `lmap` hace que no se agregue un elemento en esa iteración, y `break` sale del bucle antes de tiempo y devuelve los elementos reunidos hasta ese momento:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

Prefiere `lmap` antes que inicializar una lista vacía y llamar a `lappend` dentro de `foreach`.
Ten en cuenta que `lmap` trabaja por valor y no modifica la lista de entrada.

## Filtrar listas con `lfilter` (Tcl 9.1)

`lfilter` (introducido en Tcl 9.1) comparte la misma sinopsis de bucle:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Evalúa `body` en cada iteración y conserva los elementos en los que el script devuelve un valor Boolean verdadero:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Matices importantes de `lfilter`

- **El cuerpo es un script de Tcl, no una expresión de `expr`**: escribe `{expr {$n > 3}}`, no `{$n > 3}`.
  Una expresión suelta como `{$n > 3}` intenta invocar el número sustituido como nombre de comando y falla.
- **Recolección con varias variables y varias listas**: cuando `lfilter` usa varias variables o varias listas, en el resultado solo se recoge el valor de la **primera variable de la primera lista de variables**:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` y `break`**: igual que en `lmap`, `continue` omite el elemento actual (sin conservarlo) y `break` detiene la iteración antes de tiempo y devuelve los elementos reunidos hasta ese momento.

## Generar secuencias con `lseq` (Tcl 9.0)

`lseq` (introducido en Tcl 9.0) genera una lista de números (enteros o valores de punto flotante) sin necesidad de un bucle `for`:

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

También puedes indicar un paso con `by` o una cantidad fija de elementos con `count`:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### Trampas comunes de `lseq`

- **Dirección y signo del paso**: `lseq 5 to 1` avanza automáticamente de `-1` en `-1`, pero si das un paso explícito con `by` cuyo signo se aleja del valor final (como `lseq 1 to 5 by -1`), `lseq` devuelve una lista vacía `{}`.
- **No existe la palabra clave `from`**: `lseq` toma `start` directamente como primer argumento (`lseq 1 to 5`, no `lseq from 1 to 5`).
- **Redondeo de punto flotante**: como en toda la aritmética de punto flotante IEEE 754, los pasos fraccionarios pueden acumular pequeñas diferencias de redondeo; cuando necesites valores decimales exactos, prefiere un `lseq` entero escalado dentro de `lmap`.
