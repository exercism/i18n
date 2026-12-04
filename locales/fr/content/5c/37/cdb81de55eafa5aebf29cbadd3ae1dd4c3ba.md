# Itération sur les tableaux

Tcl traite l'itération sur les tableaux comme un modèle général et composable, partagé par `foreach`, `lmap` et `lfilter`.
Avec `lseq` pour générer des plages numériques, ces commandes permettent de construire, transformer, filtrer et parcourir des tableaux sans compteur d'indice manuel ni variable d'accumulation mutable.

## `foreach` avec plusieurs variables

Dans sa forme générale, `foreach` accepte une ou plusieurs paires de tableaux de variables et de tableaux de valeurs avant le corps de la boucle :

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Quand un tableau stocke des enregistrements groupés de manière séquentielle (par exemple des paires clé-valeur, des coordonnées ou des tables à plat), passe un tableau de noms de variables entre accolades comme `varlist1` :

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Si la longueur du tableau n'est pas un multiple exact du nombre de variables, les éventuelles variables restantes lors de la dernière itération sont définies à `""` :

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` avec plusieurs tableaux

Pour parcourir deux tableaux ou plus en parallèle, alterne les arguments de type tableau de variables et de type tableau de valeurs avant le corps :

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

La boucle effectue autant d'itérations que le tableau le plus long l'exige.
Les tableaux plus courts renvoient `""` une fois leurs éléments épuisés.
Tu peux aussi combiner la décomposition en plusieurs variables et l'itération sur plusieurs tableaux dans un seul appel à `foreach` :

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Transformer des tableaux avec `lmap`

`lmap` utilise la même syntaxe que `foreach`, mais renvoie un nouveau tableau contenant le résultat du corps de chaque itération :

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

Utiliser `continue` dans `lmap` évite d'ajouter un élément pour cette itération, et `break` sort de la boucle plus tôt tout en renvoyant les éléments collectés jusqu'ici :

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

Préfère `lmap` au fait d'initialiser un tableau vide et d'appeler `lappend` dans `foreach`.
Note que `lmap` fonctionne par valeur et ne modifie pas le tableau d'entrée.

## Filtrer des tableaux avec `lfilter` (Tcl 9.1)

`lfilter` (introduit dans Tcl 9.1) partage la même syntaxe de boucle :

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Il évalue `body` à chaque itération et conserve les éléments pour lesquels le script renvoie une valeur booléenne vraie :

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Nuances importantes de `lfilter`

- **Le corps est un script Tcl, pas une expression `expr`** : écris `{expr {$n > 3}}`, pas `{$n > 3}`.
  Une expression brute comme `{$n > 3}` tente d'invoquer le nombre substitué comme nom de commande et échoue.
- **Collecte avec plusieurs variables et plusieurs tableaux** : quand `lfilter` utilise plusieurs variables ou plusieurs tableaux, seule la valeur de la **première variable du premier tableau de variables** est collectée dans le résultat :

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` et `break`** : comme dans `lmap`, `continue` saute l'élément courant (sans le conserver), et `break` arrête l'itération plus tôt et renvoie les éléments collectés jusqu'ici.

## Générer des séquences avec `lseq` (Tcl 9.0)

`lseq` (introduit dans Tcl 9.0) génère un tableau de nombres (entiers ou valeurs à virgule flottante) sans avoir besoin d'une boucle `for` :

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

Tu peux aussi préciser un pas avec `by` ou un nombre fixe d'éléments avec `count` :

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

### Pièges courants de `lseq`

- **Sens et signe du pas** : `lseq 5 to 1` utilise automatiquement un pas de `-1`, mais si tu fournis un pas `by` explicite dont le signe s'éloigne de la valeur finale (par exemple `lseq 1 to 5 by -1`), `lseq` renvoie un tableau vide `{}`.
- **Pas de mot-clé `from`** : `lseq` prend `start` directement comme premier argument (`lseq 1 to 5`, pas `lseq from 1 to 5`).
- **Arrondi en virgule flottante** : comme pour toute arithmétique en virgule flottante IEEE 754, les pas fractionnaires peuvent accumuler de minuscules différences d'arrondi ; préfère un `lseq` entier mis à l'échelle dans `lmap` lorsque des valeurs décimales exactes sont nécessaires.
