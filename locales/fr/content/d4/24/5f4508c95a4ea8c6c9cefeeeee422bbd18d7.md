# Introduction

Fortran a été le premier langage de programmation de haut niveau largement utilisé.
Il est apparu pour la première fois en 1957, et il est encore développé et largement utilisé, en particulier pour le calcul scientifique.

Ce parcours utilise une forme moderne du langage, la norme Fortran 2008.
Le code est compilé et testé avec le compilateur GNU Fortran, GFortran.

## Modules

Dans ce parcours, chaque solution est un *module*, un conteneur nommé pour les constantes et les fonctions.
Les tests se trouvent dans un programme séparé, qui utilise ton module.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none` demande au compilateur de signaler une erreur si tu oublies de déclarer un nom.
  Pense toujours à l'inclure.
- `contains` sépare les déclarations des fonctions.
- `!` commence un commentaire, qui va jusqu'à la fin de la ligne.
  Dans le programme de ce parcours, `! =>` dans un exemple de code indique la valeur d'une expression.

Les fichiers de l'exercice contiennent déjà cette structure pour toi.

## Déclarations

Fortran est un langage à typage statique : chaque variable a un type fixe, que tu *déclares* avant d'utiliser la variable.
Ce concept n'utilise qu'un seul type, `integer`, pour les nombres entiers.

```fortran
integer :: width
```

L'attribut `parameter` déclare une constante.
Il faut lui donner une valeur, qui ne peut jamais changer :

```fortran
integer, parameter :: sides = 4
```

## Arithmétique

`+`, `-` et `*` additionnent, soustraient et multiplient, et les parenthèses regroupent comme on peut s'y attendre.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## Fonctions

Voici un module avec une constante et deux fonctions.
La première calcule le périmètre d'un carré, et la seconde le périmètre d'un cadre, placé à l'extérieur du carré avec un espace de chaque côté :

```fortran
module geometry
  implicit none

  integer, parameter :: sides = 4

contains

  integer function perimeter(length)
    integer, intent(in) :: length

    perimeter = sides * length
  end function perimeter

  integer function frame_length(length, gap)
    integer, intent(in) :: length
    integer, intent(in) :: gap
    integer :: outer_length

    outer_length = length + 2 * gap
    frame_length = perimeter(outer_length)
  end function frame_length

end module geometry
```

Appeler les fonctions donne ces résultats :

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- La première ligne donne le type du résultat, puis le nom de la fonction et ses arguments.
- Toutes les déclarations viennent en premier, avant toute autre instruction.
- Chaque argument doit aussi être déclaré.
  `intent(in)` indique que la fonction ne fait que le lire.
- Une fonction peut déclarer ses propres variables, comme `outer_length`, pour les valeurs dont elle a besoin en cours de route.
- Pour définir le résultat, affecte une valeur au nom de la fonction lui-même.
  Tu ne peux pas écrire `return` avec une valeur, comme tu le ferais en Python, en Java ou en JavaScript.
- Les fonctions peuvent utiliser les constantes du module, et s'appeler entre elles dans n'importe quel ordre.

Par convention, les noms sont des mots en minuscules séparés par des tirets bas, comme `frame_length`.
