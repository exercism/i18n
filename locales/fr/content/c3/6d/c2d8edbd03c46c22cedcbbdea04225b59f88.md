# Les lambdas et `apply`

En Tcl, on n'a pas toujours besoin de définir un `proc` nommé pour une transformation ou un comparateur court. On peut représenter une fonction anonyme (une **lambda**) sous forme de liste et l'invoquer avec `apply`.

## Comment définir et appeler des lambdas (`apply`)

Une lambda est une liste de deux éléments `{argList body}`, et `apply lambda ?arg ...?` l'exécute avec les arguments fournis :

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

Tout comme `proc`, `argList` prend en charge plusieurs paramètres, des valeurs par défaut (`{x {step 1}}`) et un `args` variadique :

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## Comment utiliser les lambdas avec `lmap`, `lfilter` et `lsort -command`

Comme une lambda n'est qu'une valeur de type liste, on peut la stocker dans une variable, la passer à une procédure et l'appliquer dans `lmap` ou `lfilter` :

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

Pour trier une liste selon un ordre personnalisé, `lsort` accepte une option `-command cmdPrefix`.
Un **préfixe de commande** est une commande (accompagnée de ses éventuels arguments de tête) à laquelle `lsort` ajoute les deux éléments comparés comme arguments supplémentaires.
Ta commande de comparaison doit renvoyer un entier négatif si le premier élément précède le second, `0` s'ils sont égaux, ou un entier positif si le premier vient après le second.

Passe `[list apply $cmp]` comme préfixe de commande pour trier avec une lambda :

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

Remarque que `[list apply $byScoreDesc]` construit un préfixe de commande de deux éléments de façon sûre, sans interpolation de _strings_.
