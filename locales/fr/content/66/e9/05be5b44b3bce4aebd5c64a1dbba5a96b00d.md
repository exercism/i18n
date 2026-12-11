# À propos

Dans la plupart des langages, une fonction ne renvoie qu'une seule valeur.
Pour en renvoyer plusieurs, ils les regroupent dans un n-uplet, un tableau ou un objet, que l'appelant décompose ensuite.

Scheme sait faire la même chose, avec une liste ou une paire.
Mais il peut aussi renvoyer plusieurs valeurs directement, sans construire de structure de données pour les contenir.
Les valeurs arrivent sous forme de valeurs distinctes, et l'appelant donne un nom à chacune.

## Renvoyer plusieurs valeurs

`values` renvoie tous ses arguments, sous forme de valeurs distinctes :

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

Dans la REPL, Guile comme Chez Scheme affichent chaque valeur sur sa propre ligne.
Dans Guile, cela ressemble à ceci :

```text
$1 = 1
$2 = 4
```

`(values x)` avec un seul argument équivaut à `x`, et `(values)` sans argument ne renvoie aucune valeur.

## Recevoir plusieurs valeurs

Un appel de procédure qui renvoie plusieurs valeurs ne peut pas être utilisé là où l'on attend une seule valeur, par exemple comme argument d'une autre procédure ou dans un `let`.
À la place, R6RS propose des formes qui les reçoivent.

### `let-values`

`let-values` est comme `let`, mais chaque liaison comporte une liste de noms, un pour chaque valeur :

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Attention aux parenthèses.
Les liaisons forment une liste, comme dans `let` ; chaque liaison est une liste contenant les noms et l'expression ; et les noms forment eux aussi une liste.
Une seule liaison commence donc par trois parenthèses ouvrantes.

Il peut y avoir plusieurs liaisons, et chacune peut avoir un nombre quelconque de noms :

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Comme pour les paramètres d'un `lambda`, dont parle le [concept Lambda][concept-lambda], un point devant le dernier nom regroupe les valeurs restantes dans une liste, et un nom unique sans parenthèses les regroupe toutes :

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

Le nombre de noms doit correspondre au nombre de valeurs, sauf s'il y a un point.
Un nombre de valeurs trop grand ou trop petit provoque une erreur, aussi bien dans Guile que dans Chez Scheme :

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` évalue toutes les expressions avant de lier le moindre nom, comme `let`.
`let*-values` les lie une par une, comme `let*`, si bien que les expressions suivantes peuvent utiliser les noms précédents :

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` est la forme de base sur laquelle les autres sont construites.
Elle prend deux procédures : un *producteur*, qu'elle appelle sans argument, et un *consommateur*, qu'elle appelle avec les valeurs renvoyées par le producteur, en arguments :

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

Passer `list` comme consommateur est un moyen rapide de voir toutes les valeurs que renvoie une procédure.
`let-values` est généralement plus lisible, puisque les noms sont placés à côté des valeurs.

## Des procédures intégrées qui renvoient plusieurs valeurs

R6RS en propose quelques-unes.
`partition` vient du [concept Procédures d'ordre supérieur][concept-higher-order-procedures], et `hashtable-entries` du [concept Tables de hachage][concept-hash-tables].

| Procédure            | Renvoie                                                    | Exemple                        |
| -------------------- | ---------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | les résultats de `div` et de `mod`                         | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | les résultats de `div0` et de `mod0`                       | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | la racine carrée entière, et ce qui reste                  | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | les éléments qui réussissent un test, et ceux qui échouent  | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | les clés d'une table de hachage, et les valeurs dans le même ordre | deux vecteurs          |

`div-and-mod` renvoie en un seul appel les résultats de `div` et de `mod`, dont parle le [concept Nombres][concept-numbers].
Calculer les deux en une fois coûte moins cher que d'appeler `div` et `mod` séparément.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` renvoie le plus grand entier dont le carré ne dépasse pas son argument, ainsi que la différence :

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## Des valeurs ou une liste ?

Renvoyer plusieurs valeurs indique au lecteur que la procédure en renvoie toujours exactement ce nombre, chacune avec sa propre signification.
Une liste indique qu'il peut y en avoir un nombre quelconque, toutes du même genre.

Les valeurs évitent aussi de construire une liste pour la démonter aussitôt.

Mais des valeurs ne peuvent pas être stockées, placées dans une liste, ni transmises comme un seul argument.
Quand les résultats doivent rester groupés, par exemple dans une table de résultats, renvoie une liste ou un enregistrement, dont parle le [concept Enregistrements][concept-records].

Pour transformer des valeurs en liste, utilise `list` comme consommateur de `call-with-values`.
Pour transformer une liste en valeurs, utilise `apply`, du [concept Procédures d'ordre supérieur][concept-higher-order-procedures], avec `values` :

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Là où Guile et Chez Scheme diffèrent

R6RS déclare que renvoyer plusieurs valeurs là où l'on en attend une seule est une erreur, mais laisse les implémentations libres de faire ce qu'elles veulent.

Guile garde discrètement la première valeur et ignore les autres :

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme signale une erreur :

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Ainsi, du code qui fonctionne dans Guile peut échouer dans Chez Scheme.
Ne te fie pas au comportement de Guile : reçois les valeurs avec `let-values` ou `call-with-values`.

Au milieu d'un corps, là où le résultat est jeté, plusieurs valeurs passent sans problème dans les deux :

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Au-delà de R6RS

`define-values` définit un nom pour chaque valeur, au niveau supérieur ou au début d'un corps :

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Il fonctionne aussi bien dans Guile que dans Chez Scheme, et fait partie de R7RS, une version plus récente de la norme Scheme, mais pas de R6RS.

`receive`, de [SRFI-8][web-srfi-8], lie les valeurs d'une seule expression :

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile a besoin de `(use-modules (srfi srfi-8))` avant, et Chez Scheme ne le propose pas.

## Pour aller plus loin

- Les [fonctionnalités de contrôle][ref-r6rs-control] dans R6RS, pour `values` et `call-with-values`, et les [constructions de liaison][ref-r6rs-binding] pour `let-values` et `let*-values`.
- [Valeurs multiples][web-tspl-values] dans _The Scheme Programming Language_.
- [Valeurs multiples][ref-guile-values] dans le manuel de Guile.

[ref-r6rs-control]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.15
[ref-r6rs-binding]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.6
[ref-guile-values]: https://www.gnu.org/software/guile/manual/html_node/Multiple-Values.html
[web-tspl-values]: https://www.scheme.com/tspl4/control.html#./control:h8
[web-srfi-8]: https://srfi.schemers.org/srfi-8/srfi-8.html
[concept-lambda]: https://exercism.org/tracks/scheme/concepts/lambda
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
[concept-hash-tables]: https://exercism.org/tracks/scheme/concepts/hash-tables
[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
[concept-records]: https://exercism.org/tracks/scheme/concepts/records
