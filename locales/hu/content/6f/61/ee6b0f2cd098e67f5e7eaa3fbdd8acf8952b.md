# Részletes áttekintés

A listák a Scheme központi adatszerkezetei, akárcsak minden Lispben: a Lisp név a „list processing”, azaz listafeldolgozás kifejezésből ered.
A Scheme-kód maga is listákból áll, amire a zárójelek is utalnak.

## Párok

A lista [párokból][ref-r6rs-pairs-lists] épül fel.
Egy pár két értéket tartalmaz, és a `cons` eljárással hozhatod létre.
A `car` egy pár első értékét adja vissza, a `cdr` (ejtsd: „kudder”) pedig a másodikat.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

Egy önmagában álló pár kiírásakor a két értéke közé pont kerül.
A furcsa `car` és `cdr` nevek [attól a számítógéptől származnak, amelyre a Lispet először megírták][wiki-car-cdr].

## Listák

A lista párokból álló lánc.
Minden pár `car`-ja egy elemet tartalmaz, a `cdr` pedig a lista többi részét.
A láncot az üres lista zárja, amelyet `'()` alakban írunk (az idézőjelre később még visszatérünk).

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

Ez a szerkezet [egyszeresen láncolt lista][wiki-linked-list].
Az olyan láncot, amely `'()`-lel végződik, *szabályos listának* nevezzük, és kiíráskor nem jelenik meg benne pont.
Ebben a fogalomban minden a szabályos listákról szól.

### Listák létrehozása

A listát párokból felépíteni fárasztó, ezért két rövidebb út is kínálkozik.

A `list` tetszőleges számú argumentumot fogad, és az értékeikből álló listát adja vissza:

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

A lista elé tett `'` idézőjel szó szerint, adatként írja le a listát.
Semmi sem értékelődik ki benne:

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

Idézőjel nélkül a `(1 2 3)` megpróbálná az `1` számot eljárásként meghívni, ami hibához vezet.

Az idézőjel a [`quote`][ref-r6rs-quote] speciális forma rövidítése, amelyről a [szimbólumok fogalom][concept-symbols] szól bővebben.

Az ebben a fogalomban szereplő eljárások egyike sem módosít egy listát: mindegyik új listát ad vissza, vagy egy meglévőnek egy részét.

Az idézőjellel jelölt lista konstans, ezért soha nem szabad helyben módosítani olyan eljárásokkal, mint a `set-car!` (ezzel foglalkozik a [társítási listák fogalom][concept-association-lists]).

Egy lista bármilyen értékeket tartalmazhat, más listákat is beleértve:

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### Hozzáadás a lista elejéhez

A `cons` egy elemet fűz a lista elejére, az eredetit változatlanul hagyva:

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

Ez gyors, mert a lista hosszától függetlenül csak egyetlen új párt hoz létre.
Az új lista a többi párját a régivel közösen használja.

Figyeld meg az argumentumok sorrendjét: az új elem áll elöl.
Ha az első argumentum maga is lista, akkor egyetlen elemként kerül az eredménybe:

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### Listák szétszedése

Egy listán a `car` az első elemet adja vissza, a `cdr` pedig a lista többi részét.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

Az üres listának nincs első eleme és nincs maradéka, ezért a `(car '())` és a `(cdr '())` hibát eredményez.

A `car` és a `cdr` kombinációinak saját nevük van, és ezeket jobbról balra olvassuk.
Például a `cadr` a `cdr` `car`-ja, ami a második elem.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

Az R6RS a `c` és az `r` között legfeljebb négy betűig definiálja ezeket a neveket, például `cadddr`.

### Listák vizsgálata

A `null?` az üres listát vizsgálja, a `pair?` pedig azt, hogy az érték pár-e, márpedig minden nem üres lista pár.

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

A `list?` azt vizsgálja, hogy az érték szabályos lista-e, az üres listát is beleértve.

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

A `'()` nem hamis: a Scheme-ben csak a `#f` számít hamisnak.
Ha azt akarod ellenőrizni, hogy egy lista üres-e, használd a `null?`-t.

## Eljárások listákon

Az alábbiak az R6RS leghasznosabb lista-eljárásai közül valók.
A legtöbbjük az [alapkönyvtárban][ref-r6rs-pairs-lists] található, a `member` pedig a [lista-segédeszközök][ref-r6rs-list-utilities] között.

A `length` megszámolja egy lista elemeit.
A listán belüli lista egyetlen elemnek számít.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

Az `append` tetszőleges számú listát fűz össze eggyé.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

A `reverse` a lista elemeit fordított sorrendben tartalmazó listát adja vissza.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

A `list-ref` a megadott pozíción álló elemet adja vissza, a számozás 0-tól indul.
A lista végén túli pozíció hibát okoz.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

A `member` egy értéket keres egy listában.
Ha megtalálja, visszaadja a lista attól az értéktől kezdődő maradékát, egyébként `#f`-et ad vissza.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

Egy nem üres lista igaznak számít, így a `member` eredménye közvetlenül feltételként használható az `if`-ben vagy a `cond`-ban.
Ha pontosan `#t`-re van szükséged, alakítsd át így: `(if (member x lst) #t #f)`.

A `member` az `equal?` segítségével hasonlítja össze az értékeket, ami számokra, stringekre és listákra is működik.
Számoknál az `equal?` az egzaktságot is összeveti: a `(member 2 '(1.0 2.0 3.0))` eredménye `#f`, pedig a `(= 2 2.0)` `#t`.
Az `equal?`-ről és gyorsabb rokonaikról, a `memv`-ről és a `memq`-ról az [egyenlőség fogalom][concept-equality] szól.

## Sebesség

A listával elölről gyorsan, hátulról lassan lehet dolgozni.

- A `cons`, a `car`, a `cdr`, a `null?` és a `pair?` ugyanannyi rövid időt vesz igénybe, bármilyen hosszú is a lista.
- A `length`, a `reverse`, a `list-ref`, a `member` és az `append` végigjárja a listát, ezért hosszabb listán tovább tartanak.
  Az `append` az utolsó kivételével minden listát lemásol.

Ezért általában úgy érdemes listát építeni, hogy az elejére fűzöd az elemeket, és a végén megfordítod, ha számít a sorrend.

## További olvasnivaló

- [Listák és párok a The Scheme Programming Language című könyvben][web-tspl-lists].
- [Párok][ref-guile-pairs] és [listák][ref-guile-lists] a Guile kézikönyvében.
- [Cons][wiki-cons] a Wikipédián.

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
