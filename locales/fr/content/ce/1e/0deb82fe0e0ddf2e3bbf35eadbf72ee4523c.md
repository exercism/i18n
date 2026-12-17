# Introduction

## Les _strings_

### Le type `character`

En Fortran, le type _string_ s'appelle `character`.
Un littéral _string_ s'écrit entre guillemets doubles ou entre guillemets simples :

```fortran
"Hello"
'Hello'
```

Chaque valeur de type `character` possède une *longueur*, qui fait partie de son type.
Une variable déclarée avec `character(len=n)` contient toujours exactement `n` caractères.
Une valeur plus courte est complétée par des espaces à la fin, et une valeur plus longue est tronquée :

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

Sans longueur, comme dans `character :: initial`, la longueur vaut 1.

Une constante peut tirer sa longueur de sa valeur, avec `len=*` :

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

Dans ce programme, les résultats qui sont des _strings_ sont affichés entre guillemets doubles, afin que l'on puisse voir les espaces aux extrémités.

### Les _strings_ comme arguments et comme résultats

Une fonction qui prend une _string_ la déclare avec `len=*`, pour accepter une _string_ de n'importe quelle longueur.

Une variable déclarée avec `character(len=:), allocatable` a une *longueur différée* : elle prend la longueur de ce qu'on lui affecte.
Une fonction qui renvoie une _string_ déclare généralement son résultat de cette façon, pour que celui-ci ait exactement la longueur nécessaire.
Une telle fonction a besoin de la clause `result`, qui donne au résultat un nom propre, afin qu'il puisse être déclaré comme n'importe quelle autre variable.
Dans cet exemple, le résultat s'appelle `greeting`, et la fonction le définit en affectant une valeur à `greeting`, et non à `greet` :

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### Longueur et espaces

| Fonction      | Résultat                                            |
| ------------- | -------------------------------------------------- |
| `len(s)`      | la longueur de `s`, espaces de fin compris          |
| `trim(s)`     | `s` sans les espaces de fin                         |
| `adjustl(s)`  | `s` avec ses espaces de début déplacés à la fin     |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl` conserve la longueur de la _string_, si bien que `trim(adjustl(s))` supprime les espaces aux deux extrémités.

### Concaténer des _strings_

L'opérateur `//` concatène deux _strings_.
La longueur du résultat est la somme de leurs longueurs, de sorte que les espaces à la fin de la première _string_ se retrouvent au milieu :

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### Sous-chaînes

`s(i:j)` est la partie de `s` qui va de la position `i` à la position `j`, les deux bornes comprises.
Les positions commencent à 1, et l'une ou l'autre borne peut être omise :

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

Si `j` est inférieur à `i`, la sous-chaîne est vide.
Sinon, les deux positions doivent se trouver dans la _string_ : le compilateur ne peut généralement pas les vérifier, et une position erronée donne un résultat faux, voire un plantage.

### Recherche

`index(s, sub)` renvoie la position où `sub` apparaît pour la première fois dans `s`, ou `0` s'il n'apparaît pas :

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### Comparer des _strings_

`==` et `/=` comparent des _strings_.
Avant de comparer deux _strings_ de longueurs différentes, Fortran complète la plus courte avec des espaces, si bien que les espaces de fin ne changent rien :

```fortran
"abc" == "abc   "   ! => .true.
```
