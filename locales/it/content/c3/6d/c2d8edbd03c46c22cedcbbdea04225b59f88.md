# Le lambda e `apply`

In Tcl, non serve sempre definire un `proc` con un nome per una breve trasformazione o un comparatore. Puoi rappresentare una funzione anonima (una **lambda**) come lista e chiamarla con `apply`.

## Definire e chiamare le lambda (`apply`)

Una lambda è una lista di due elementi `{argList body}`, e `apply lambda ?arg ...?` la esegue con gli argomenti indicati:

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

Proprio come `proc`, `argList` supporta più parametri, valori predefiniti (`{x {step 1}}`) e `args` variadici:

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## Usare le lambda con `lmap`, `lfilter` e `lsort -command`

Dato che una lambda è solo un valore di tipo lista, puoi salvarla in una variabile, passarla a una procedura e applicarla dentro `lmap` o `lfilter`:

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

Per ordinare una lista con un criterio personalizzato, `lsort` accetta l'opzione `-command cmdPrefix`.
Un **prefisso di comando** è un comando (con eventuali argomenti iniziali) a cui `lsort` aggiunge come argomenti extra i due elementi da confrontare.
Il comando di confronto deve restituire un intero negativo se il primo elemento viene prima del secondo, `0` se sono uguali, o un intero positivo se il primo viene dopo il secondo.

Passa `[list apply $cmp]` come prefisso di comando per ordinare con una lambda:

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

Nota che `[list apply $byScoreDesc]` costruisce un prefisso di comando di due elementi in modo sicuro, senza interpolazione di stringhe.
