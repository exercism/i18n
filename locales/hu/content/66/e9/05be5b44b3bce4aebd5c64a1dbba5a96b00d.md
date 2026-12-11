# Részletesen

A legtöbb nyelvben egy függvény egyetlen értéket ad vissza.
Több érték visszaadásához ezeket egy tuple-ba, egy tömbbe vagy egy objektumba csomagolják, amit a hívó aztán kibont.

A Scheme is tud ilyet, listával vagy párral.
De közvetlenül is visszaadhat több értéket, anélkül hogy adatszerkezetet építene a tárolásukra.
Az értékek különálló értékként érkeznek, és a hívó mindegyiknek nevet ad.

## Több érték visszaadása

A `values` minden argumentumát visszaadja, különálló értékként:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

A REPL-ben a Guile és a Chez Scheme is külön sorba írja az egyes értékeket.
Guile-ban ez így néz ki:

```text
$1 = 1
$2 = 4
```

Az egy argumentumú `(values x)` ugyanaz, mint `x`, a `(values)` pedig argumentum nélkül egyáltalán nem ad vissza értéket.

## Több érték fogadása

Egy több értéket visszaadó eljáráshívás nem használható ott, ahol egyetlen értéket várunk: például egy másik eljárás argumentumaként vagy egy `let`-ben.
Helyette az R6RS-nek vannak olyan formái, amelyek fogadják őket.

### `let-values`

A `let-values` olyan, mint a `let`, de minden kötéshez egy névlista tartozik, minden értékhez egy név:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Figyelj a zárójelekre!
A kötések egy listát alkotnak, akárcsak a `let`-ben; minden kötés egy lista, amely a neveket és a kifejezést tartalmazza; és a nevek is egy listát alkotnak.
Egyetlen kötés tehát három nyitó zárójellel kezdődik.

Több kötés is lehet, és mindegyikhez tetszőleges számú név tartozhat:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Ahogy a `lambda` paramétereinél is, amiről a [Lambda][concept-lambda] fogalom szól, az utolsó név előtti pont a maradék értékeket listába gyűjti, egyetlen zárójel nélküli név pedig mindet összegyűjti:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

A nevek számának meg kell egyeznie az értékek számával, kivéve, ha pont van.
A túl sok vagy túl kevés érték hiba, a Guile-ban és a Chez Scheme-ben egyaránt:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

A `let-values` az összes kifejezést kiértékeli, mielőtt bármelyik nevet hozzákötné, akárcsak a `let`.
A `let*-values` egyenként köti hozzá őket, akárcsak a `let*`, így a későbbi kifejezések használhatják a korábbi neveket:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

A `call-with-values` az alapforma, amelyre a többiek épülnek.
Két eljárást kap: egy *termelőt*, amelyet argumentumok nélkül hív meg, és egy *fogyasztót*, amelyet a termelő által visszaadott értékekkel hív meg argumentumként:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

Ha a `list`-et adod meg fogyasztóként, gyorsan megnézheted, milyen értékeket ad vissza egy eljárás.
A `let-values` általában könnyebben olvasható, mert a nevek az értékek mellett állnak.

## Beépített eljárások, amelyek több értéket adnak vissza

Az R6RS-ben van néhány ilyen.
A `partition` a [Magasabb rendű eljárások][concept-higher-order-procedures] fogalomból származik, a `hashtable-entries` pedig a [Hash-táblák][concept-hash-tables] fogalomból.

| Eljárás              | Visszaadja                                               | Példa                          |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | a `div` és a `mod` eredményét                            | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | a `div0` és a `mod0` eredményét                          | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | az egész négyzetgyököt, és ami megmarad                  | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | azokat az elemeket, amelyek átmennek egy teszten, és azokat, amelyek nem | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | egy hash-tábla kulcsait, és a hozzájuk tartozó értékeket ugyanabban a sorrendben | két vektor                  |

A `div-and-mod` egyetlen hívásban adja vissza a `div` és a `mod` eredményét, amelyekről a [Számok][concept-numbers] fogalom szól.
A kettőt egyszerre kiszámítani olcsóbb, mint a `div`-et és a `mod`-ot külön meghívni.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

Az `exact-integer-sqrt` a legnagyobb olyan egész számot adja vissza, amelynek négyzete nem nagyobb az argumentumánál, valamint a különbséget:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## Értékek vagy lista?

Több érték visszaadása azt üzeni az olvasónak, hogy az eljárás mindig pontosan ennyit ad vissza, mindegyiknek megvan a maga jelentése.
A lista azt jelzi, hogy bármennyi lehet belőlük, de mind ugyanolyan fajtájú.

Az értékekkel az is elkerülhető, hogy egy listát csak azért építsünk fel, hogy aztán újra szétszedjük.

Az értékeket azonban nem lehet eltárolni, listába tenni, vagy egyetlen argumentumként továbbadni.
Amikor az eredményeket együtt kell tartani, például egy eredménytáblázatban, adj vissza listát vagy rekordot, amiről a [Rekordok][concept-records] fogalom szól.

Ha az értékekből listát szeretnél csinálni, a `list`-et add meg a `call-with-values` fogyasztójaként.
Ha listából szeretnél értékeket csinálni, az `apply`-t használd a [Magasabb rendű eljárások][concept-higher-order-procedures] fogalomból, a `values`-szel együtt:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Ahol a Guile és a Chez Scheme eltér

Az R6RS szerint hiba több értéket visszaadni ott, ahol egyet várunk, de a megvalósításokra bízza, hogy azt tegyenek, amit akarnak.

A Guile csendben megtartja az első értéket, a többit pedig eldobja:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

A Chez Scheme hibát jelez:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Így előfordulhat, hogy egy Guile-ban futó kód a Chez Scheme-ben elhasal.
Ne számíts a Guile viselkedésére: a `let-values`-szel vagy a `call-with-values`-szel fogadd az értékeket.

Egy test közepén, ahol az eredményt úgyis eldobjuk, mindkettőben rendben van a több érték:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Az R6RS-en túl

A `define-values` minden értékhez nevet definiál, a legfelső szinten vagy egy test elején:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Működik a Guile-ban és a Chez Scheme-ben is, és része az R7RS-nek, a Scheme-szabvány későbbi változatának, az R6RS-nek viszont nem.

A `receive`, amelyről az [SRFI-8][web-srfi-8] szól, egyetlen kifejezés értékeit köti hozzá:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

A Guile-ban előtte be kell tölteni a `(use-modules (srfi srfi-8))`-at, a Chez Scheme-ben pedig nincs meg.

## További olvasmányok

- [Control features][ref-r6rs-control] az R6RS-ben, a `values` és a `call-with-values` kapcsán, valamint [Binding constructs][ref-r6rs-binding] a `let-values` és a `let*-values` esetében.
- [Multiple Values][web-tspl-values] a The Scheme Programming Language című könyvben.
- [Multiple Values][ref-guile-values] a Guile kézikönyvében.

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
