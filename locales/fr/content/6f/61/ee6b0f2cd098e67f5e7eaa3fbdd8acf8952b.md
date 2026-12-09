# À propos

Les listes sont la structure de données centrale de Scheme, comme dans tous les Lisp : le nom Lisp vient de « list processing ». Le code Scheme s'écrit lui-même sous forme de listes, comme les parenthèses le suggèrent.

## Paires

Une liste se construit à partir de [paires][ref-r6rs-pairs-lists]. Une paire contient deux valeurs et se fabrique avec `cons`. `car` renvoie la première valeur d'une paire, et `cdr` (qui se prononce « could-er ») renvoie la seconde.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

Une paire seule s'affiche avec un point entre ses deux valeurs. Les noms étranges `car` et `cdr` viennent de [l'ordinateur sur lequel Lisp a été écrit pour la première fois][wiki-car-cdr].

## Listes

Une liste est une chaîne de paires. Le `car` de chaque paire contient un élément, et le `cdr` contient le reste de la liste. La chaîne se termine par la liste vide, notée `'()` (le signe de citation est expliqué plus bas).

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

Cette structure est une [liste simplement chaînée][wiki-linked-list]. Une chaîne qui se termine par `'()` s'appelle une *liste propre*, et elle s'affiche sans points. Tout ce qui suit dans ce concept concerne les listes propres.

### Crée des listes

Construire une liste à partir de paires est fastidieux, alors il existe deux façons plus courtes.

`list` prend un nombre quelconque d'arguments et renvoie une liste de leurs valeurs :

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

Un signe de citation `'` devant une liste l'écrit telle quelle, comme donnée. Rien à l'intérieur n'est évalué :

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

Sans le signe de citation, `(1 2 3)` essaierait d'appeler le nombre `1` comme procédure, ce qui provoque une erreur.

Le signe de citation est l'abréviation de la forme spéciale [`quote`][ref-r6rs-quote], dont on parlera dans le [concept Symboles][concept-symbols].

Aucune des procédures de ce concept ne modifie une liste : elles renvoient toutes une nouvelle liste, ou une partie d'une liste existante.

Une liste citée est une constante, et elle ne doit jamais être modifiée sur place par des procédures comme `set-car!` (du [concept Listes d'association][concept-association-lists]).

Une liste peut contenir n'importe quel mélange de valeurs, y compris d'autres listes :

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### Ajoute en tête

`cons` ajoute un élément en tête d'une liste, sans modifier l'originale :

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

C'est rapide, car cela ne crée qu'une seule nouvelle paire, quelle que soit la longueur de la liste. La nouvelle liste partage ses autres paires avec l'ancienne.

Attention à l'ordre des arguments : le nouvel élément vient en premier. Si le premier argument est lui-même une liste, il devient un seul élément du résultat :

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### Décompose les listes

Sur une liste, `car` renvoie le premier élément et `cdr` renvoie le reste de la liste.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

La liste vide n'a ni premier élément ni reste, donc `(car '())` et `(cdr '())` provoquent des erreurs.

Les combinaisons de `car` et de `cdr` ont leurs propres noms, qui se lisent de droite à gauche. Par exemple, `cadr` est le `car` du `cdr`, c'est-à-dire le deuxième élément.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RS définit ces noms pour un maximum de quatre lettres entre le `c` et le `r`, comme `cadddr`.

### Teste les listes

`null?` teste si une valeur est la liste vide, et `pair?` si c'est une paire, ce qu'est toute liste non vide.

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?` teste s'il s'agit d'une liste propre, y compris la liste vide.

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()` n'est pas faux : en Scheme, seul `#f` est faux. Pour savoir si une liste est vide, utilise `null?`.

## Les procédures sur les listes

Voici quelques-unes des procédures de listes les plus utiles en R6RS. La plupart se trouvent dans la [bibliothèque de base][ref-r6rs-pairs-lists], et `member` dans les [utilitaires de listes][ref-r6rs-list-utilities].

`length` compte les éléments d'une liste. Une liste à l'intérieur d'une liste compte pour un seul élément.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append` met bout à bout un nombre quelconque de listes pour n'en faire qu'une.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse` renvoie une liste dont les éléments sont dans l'ordre inverse.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref` renvoie l'élément situé à une position donnée, en comptant à partir de 0. Une position au-delà de la fin de la liste provoque une erreur.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member` cherche une valeur dans une liste. S'il la trouve, il renvoie le reste de la liste à partir de cette valeur ; sinon, il renvoie `#f`.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

Une liste non vide est considérée comme vraie, donc le résultat de `member` s'utilise directement comme test dans un `if` ou un `cond`. Si tu as besoin exactement de `#t`, convertis-le avec `(if (member x lst) #t #f)`.

`member` compare les valeurs avec `equal?`, qui fonctionne pour les nombres, les _strings_ et les listes. Pour les nombres, `equal?` compare aussi l'exactitude : `(member 2 '(1.0 2.0 3.0))` vaut `#f`, même si `(= 2 2.0)` vaut `#t`. Le [concept Égalité][concept-equality] explique `equal?`, ainsi que ses cousins plus rapides `memv` et `memq`.

## Vitesse

Une liste est rapide à utiliser par le début, et lente par la fin.

- `cons`, `car`, `cdr`, `null?` et `pair?` prennent le même temps très court, quelle que soit la longueur de la liste.
- `length`, `reverse`, `list-ref`, `member` et `append` parcourent la liste, donc elles mettent plus de temps sur une liste plus longue. `append` copie toutes les listes sauf la dernière.

C'est pourquoi on construit généralement une liste en ajoutant en tête, puis on la renverse à la fin si l'ordre compte.

## Pour aller plus loin

- [Les listes et les paires dans The Scheme Programming Language][web-tspl-lists].
- [Les paires][ref-guile-pairs] et [les listes][ref-guile-lists] dans le manuel de Guile.
- [Cons][wiki-cons] sur Wikipedia.

[ref-r6rs-pairs-lists]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.9
[ref-r6rs-quote]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.1
[ref-r6rs-list-utilities]: https://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-4.html#node_chap_3
[ref-guile-pairs]: https://www.gnu.org/software/guile/manual/html_node/Pairs.html
[ref-guile-lists]: https://www.gnu.org/software/guile/manual/html_node/Lists.html
[wiki-car-cdr]: https://en.wikipedia.org/wiki/CAR_and_CDR
[wiki-linked-list]: https://en.wikipedia.org/wiki/Linked_list
[wiki-cons]: https://en.wikipedia.org/wiki/Cons
[web-tspl-lists]: https://www.scheme.com/tspl4/objects.html#./objects:h3
[concept-symbols]: https://exercism.org/tracks/scheme/concepts/symbols
[concept-equality]: https://exercism.org/tracks/scheme/concepts/equality
[concept-association-lists]: https://exercism.org/tracks/scheme/concepts/association-lists
