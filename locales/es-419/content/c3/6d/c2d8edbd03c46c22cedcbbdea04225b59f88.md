# Lambdas y `apply`

En Tcl, no siempre necesitas definir un `proc` con nombre para una transformación o un comparador cortos. Puedes representar una función anónima (una **lambda**) como una lista e invocarla con `apply`.

## Definir y llamar lambdas (`apply`)

Una lambda es una lista de dos elementos `{argList body}`, y `apply lambda ?arg ...?` la ejecuta con los argumentos dados:

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

Igual que con `proc`, `argList` admite varios parámetros, valores predeterminados (`{x {step 1}}`) y `args` variádicos:

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## Usar lambdas con `lmap`, `lfilter` y `lsort -command`

Como una lambda es solo un valor de tipo lista, puedes guardarla en una variable, pasarla a un procedimiento y aplicarla dentro de `lmap` o `lfilter`:

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

Para ordenar una lista con un criterio de orden personalizado, `lsort` acepta la opción `-command cmdPrefix`. Un **prefijo de comando** es un comando (junto con los argumentos que lo preceden) al que `lsort` le agrega como argumentos adicionales los dos elementos que se comparan. Tu comando de comparación debe devolver un entero negativo si el primer elemento va antes que el segundo, `0` si son iguales, o un entero positivo si el primero va después del segundo.

Pasa `[list apply $cmp]` como prefijo de comando para ordenar con una lambda:

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

Fíjate que `[list apply $byScoreDesc]` construye un prefijo de comando de dos elementos de forma segura, sin interpolación de strings.
