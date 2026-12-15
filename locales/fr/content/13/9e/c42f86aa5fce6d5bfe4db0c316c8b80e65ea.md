# Itérateurs personnalisés

Tu utilises des itérateurs depuis `bird-survey`. Maintenant, tu en écris un.

## yield

Un itérateur ressemble à une routine avec deux différences : son nom se termine par `!`, et il transmet des valeurs avec `yield` au lieu de `return`.

```sather
   rising!(start : INT) : INT is
      size ::= start;
      loop
         yield size;
         size := size * 2;
      end;
   end;
```

`yield` donne une valeur à la boucle qui a appelé l'itérateur, puis **attend**. Quand cette boucle repasse, l'itérateur reprend juste après le `yield`, avec tout exactement comme il l'a laissé : ses variables, sa propre boucle, sa position.

C'est ce qu'est un itérateur : une routine qui peut s'interrompre au milieu et reprendre.
Une pâte qui double de taille toutes les heures vaut 50, puis 100, puis 200, et `size` se souvient où elle en était :

```sather
   loop
      3.times!;
      #OUT + BAKERY::rising!(50) + " ";
   end;
   -- 50 100 200
```

`rising!` ne se termine jamais tout seul ; la boucle présentée ici s'arrête en même temps que `times!`.

## Ending

Un itérateur se termine de deux façons.

**Épuisement.** Quand la boucle propre à l'itérateur se termine, ou que la routine atteint sa fin, c'est fini, et la boucle qui l'a appelé se termine immédiatement.

**quit.** `quit` le termine sur-le-champ, sans transmettre de valeur.

```sather
   fits!(trays : ARRAY{INT}, room : INT) : INT is
      used ::= 0;
      loop
         tray ::= trays.elt!;
         used := used + tray;
         if used > room then quit; end;
         yield tray;
      end;
   end;
```

Cela transmet la taille des plateaux qui entrent dans un four jusqu'à ce que le suivant ne puisse plus y tenir, puis s'arrête. Si les plateaux s'épuisent avant, il se termine aussi. `quit` est à un itérateur ce que `return` est à une routine, sauf qu'il ne porte aucune valeur : il n'y a plus rien à transmettre.

## once

Un argument marqué `once` n'est évalué qu'une seule fois, au démarrage de la boucle, plutôt qu'à chaque tour :

```sather
   rising!(once start : INT) : INT is
```

Utilise-le pour tout ce qui ne change pas entre les tours, c'est-à-dire la plupart des arguments. Les itérateurs de la bibliothèque le font : `upto!(once i : SAME)`.

## Itérateurs sans valeur

Un itérateur n'a pas besoin de produire de valeur. `times!` en est un, et un itérateur de ta fabrication peut en être un autre :

```sather
   batches!(once count : INT) is
      loop
         count.times!;
         yield;
      end;
   end;
```

Un `yield` seul ne transmet rien et laisse simplement la boucle tourner.

## Où se trouve la position

Chaque *endroit du programme* qui appelle un itérateur conserve sa propre position, ce qui explique pourquoi appeler le même itérateur deux fois dans le corps d'une même boucle le parcourt deux fois. Maintenant, tu comprends pourquoi : les deux appels sont deux routines distinctes en pause.
