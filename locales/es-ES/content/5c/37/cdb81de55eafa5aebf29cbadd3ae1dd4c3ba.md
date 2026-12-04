# Iteración de arrays

Tcl trata la iteración sobre arrays como un patrón general y componible que comparten `foreach`, `lmap` y `lfilter`.
Junto con `lseq` para generar rangos numéricos, estos comandos te permiten construir, transformar, filtrar y recorrer arrays sin contadores de índice manuales ni variables acumuladoras mutables.

## `foreach` con múltiples variables

En su forma general, `foreach` acepta uno o más pares de arrays de variables y arrays de valores antes del cuerpo del bucle:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Cuando un array almacena registros agrupados de forma secuencial (como pares clave-valor, coordenadas o tablas planas), pasa un array de nombres de variables entre llaves como `varlist1`:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Si la longitud del array no es un múltiplo exacto del número de variables, las variables sobrantes de la iteración final se establecen en `""`:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` con varios arrays

Para recorrer dos o más arrays al unísono, alterna los argumentos de array de variables y de array de valores antes del cuerpo:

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

El bucle se ejecuta tantas iteraciones como requiera el array más largo.
Los arrays más cortos producen `""` una vez agotados sus elementos.
También puedes combinar el desempaquetado con múltiples variables y la iteración con varios arrays en una sola llamada a `foreach`:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Transformación de arrays con `lmap`

`lmap` usa la misma sinopsis que `foreach`, pero devuelve un array nuevo que contiene el resultado del cuerpo de cada iteración:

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

Usar `continue` dentro de `lmap` omite añadir un elemento en esa iteración, y `break` sale del bucle antes de tiempo y devuelve los elementos recogidos hasta ese momento:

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

Es preferible usar `lmap` a inicializar un array vacío y llamar a `lappend` dentro de `foreach`.
Ten en cuenta que `lmap` se basa en valores y no muta el array de entrada.

## Filtrado de arrays con `lfilter` (Tcl 9.1)

`lfilter` (introducido en Tcl 9.1) comparte la misma sinopsis de bucle:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Evalúa `body` en cada iteración y conserva los elementos para los que el script devuelve un valor verdadero de tipo Boolean:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Matices clave de `lfilter`

- **El cuerpo es un script de Tcl, no una expresión de `expr`**: escribe `{expr {$n > 3}}`, no `{$n > 3}`.
  Una expresión sin envolver como `{$n > 3}` intenta invocar el número sustituido como nombre de comando y falla.
- **Recogida con múltiples variables y múltiples arrays**: cuando `lfilter` usa varias variables o varios arrays, solo se recoge en el resultado el valor de la **primera variable del primer array de variables**:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` y `break`**: igual que en `lmap`, `continue` omite el elemento actual (sin conservarlo) y `break` detiene la iteración antes de tiempo y devuelve los elementos recogidos hasta ese momento.

## Generación de secuencias con `lseq` (Tcl 9.0)

`lseq` (introducido en Tcl 9.0) genera un array de números (enteros o valores de coma flotante) sin necesidad de un bucle `for`:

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

También puedes especificar un paso con `by` o un número fijo de elementos con `count`:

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

### Errores comunes con `lseq`

- **Dirección y signo del paso**: `lseq 5 to 1` avanza automáticamente con un paso de `-1`, pero si proporcionas un paso explícito con `by` cuyo signo se aleja del valor final (por ejemplo, `lseq 1 to 5 by -1`), `lseq` devuelve un array vacío `{}`.
- **No hay palabra clave `from`**: `lseq` toma `start` directamente como primer argumento (`lseq 1 to 5`, no `lseq from 1 to 5`).
- **Redondeo de coma flotante**: como en toda la aritmética de coma flotante IEEE 754, los pasos fraccionarios pueden acumular pequeñas diferencias de redondeo; cuando se requieran valores decimales exactos, es preferible usar `lseq` con enteros y escalar el resultado dentro de `lmap`.
