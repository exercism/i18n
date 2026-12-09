# Lambdák és az `apply`

A Tcl-ben nem mindig kell nevesített `proc`-ot definiálnod egy rövid átalakításhoz vagy egy összehasonlító függvényhez. Egy névtelen függvényt (**lambda**) is ábrázolhatsz listaként, és az `apply` segítségével hívhatod meg.

## Lambda definiálása és meghívása (`apply`)

A lambda egy kételemű lista, `{argList body}`, és az `apply lambda ?arg ...?` a megadott argumentumokkal futtatja:

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

Az `argList` a `proc`-hoz hasonlóan több paramétert, alapértelmezett értékeket (`{x {step 1}}`) és variadikus `args`-ot is támogat:

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## Lambdák használata a `lmap`, a `lfilter` és az `lsort -command` paranccsal

Mivel a lambda nem más, mint egy listaérték, eltárolhatod egy változóban, átadhatod egy eljárásnak, és meghívhatod a `lmap` vagy a `lfilter` belsejében:

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

Ha egy listát saját rendezési szabály szerint szeretnél sorba rendezni, az `lsort` fogad egy `-command cmdPrefix` opciót.
A **parancs-előtag** egy parancs (és az esetleges kezdő argumentumai), amelyhez az `lsort` az összehasonlítandó két elemet további argumentumként fűzi hozzá.
Az összehasonlító parancsodnak negatív egész számot kell visszaadnia, ha az első elem megelőzi a másodikat, `0`-t, ha egyenlők, illetve pozitív egész számot, ha az első követi a másodikat.

A lambda alapú rendezéshez add meg a `[list apply $cmp]` kifejezést parancs-előtagként:

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

Figyeld meg, hogy a `[list apply $byScoreDesc]` string-behelyettesítés nélkül, biztonságosan épít fel egy kételemű parancs-előtagot.
