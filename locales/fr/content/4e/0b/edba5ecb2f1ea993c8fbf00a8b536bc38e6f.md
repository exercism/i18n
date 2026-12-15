# Itérateurs

Parcourir un tableau avec un compteur demande quatre lignes de gestion avant même de commencer le moindre travail :

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

Le compteur, le test de fin et le pas n'ont rien à voir avec le fait de semer des graines. Un **itérateur** s'occupe des trois.

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!` fournit un élément à chaque tour, et met fin à la boucle quand il n'y en a plus. Pas de compteur, et aucun risque de dépasser la fin du tableau.

## Interroge d'abord l'itérateur

Quand un itérateur n'a plus rien à fournir, la boucle s'arrête à cet endroit, au milieu de la ligne qui l'a appelé. Tout ce que cette ligne avait déjà fait reste fait. Sather parcourt une ligne de gauche à droite ; ainsi, dans

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

`"Sow "` a déjà été affiché quand `elt!` ne trouve plus rien, et la sortie se termine par un `Sow ` superflu. Mets la valeur dans une variable sur une ligne à part, comme ci-dessus, puis utilise-la. Rien ne s'est encore produit quand cette ligne met fin à la boucle.

## Le point d'exclamation

Le `!` marque un itérateur. Tu en as déjà croisé trois (`until!`, `while!` et `break!`), et ils suivent la même règle : **un itérateur ne peut être appelé qu'à l'intérieur d'une boucle.** Écrire `crops.elt!` en dehors d'une boucle est une erreur.

Un itérateur appelé à l'intérieur d'une boucle est interrogé pour une valeur à chaque tour. Quand il n'en a plus, la boucle se termine immédiatement, où que se trouve l'appel dans le corps.

## Quatre pour commencer

`elt!` donne les éléments d'un tableau ou d'une _string_, dans l'ordre.

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

Les éléments d'une _string_ sont ses caractères, donc sur une _string_, `elt!` donne un `CHAR` à chaque tour :

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!` compte. `1.upto!(3)` donne 1, 2, 3 puis met fin à la boucle.

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

Quand seul le nombre de tours compte, `times!` est plus simple. `3.times!` exécute la boucle trois fois et ne fournit rien du tout, donc il n'y a aucune variable à nommer ; c'est une instruction à part entière :

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!` met fin à la boucle tout de suite, donc le corps ne s'exécute pas du tout.

Compter de `0` à `.size - 1` donne les positions d'un tableau, pour les cas où la position compte autant que la valeur :

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!` compte dans l'autre sens. `3.downto!(1)` donne 3, 2, 1. Compter de `.size - 1` jusqu'à `0` parcourt les positions de la dernière à la première, ce qui est le moyen rapide de trouver le *dernier* de quelque chose : on s'arrête au premier que l'on rencontre en remontant.

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

Les parenthèses ont leur importance. Sans elles, `crops.size - 1.downto!(0)` compte à rebours à partir de `1`, et non de la dernière position, car l'appel a lieu avant la soustraction.

`stepto!` compte par pas de n'importe quelle taille. `1.stepto!(9, 2)` donne 1, 3, 5, 7, 9 : de `1` à `9`, deux par deux. Il s'arrête avant de dépasser la fin, donc `1.stepto!(10, 4)` donne 1, 5, 9. Un pas négatif compte à rebours : `10.stepto!(0, -5)` donne 10, 5, 0.

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

Toutes les quatre sont des routines ordinaires qui se terminent par un `!`, et on les appelle donc toutes avec un point, sur un tableau comme sur un nombre.

## Garder le résultat

La boucle se termine toute seule, donc tout ce qui est calculé à l'intérieur doit être conservé dans une variable déclarée **à l'extérieur**. Sinon, la valeur disparaît en même temps que la boucle.

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## Découpe une _string_

`(s + c).split!(c)` donne les morceaux de la _string_ `s` séparés par le caractère `c`, chaque morceau se terminant par `c` :

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

Retire le dernier caractère de chaque morceau pour obtenir les mots isolés :

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
