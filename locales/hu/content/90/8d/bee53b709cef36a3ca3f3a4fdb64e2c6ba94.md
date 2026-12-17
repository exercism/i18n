# Tippek

## Általános

- Minden eljárás egy eljárást ad vissza, ezért a törzse egy `lambda`.
- A `lambda` használhatja a körülvevő eljárás paramétereit: ettől lesz closure.
- Egy transzformáció listaként adja vissza az új koordinátáit, ezért az elsőt a `car`-ral, a másodikat a `cdr` `car`-jával szedheted ki belőle.
  A [listák fogalma][concept-lists] `about.md` fájlja bemutatja a `cadr`-t, ami erre rövidítés.
- Az [R6RS eljárásokról szóló fejezete][ref-r6rs-lambda] leírja a `lambda`-t.

## 1. A koordináták eltolása

- A `lambda` a pont koordinátáit kapja, a távolságok pedig a `translate2d` saját paramétereiből jönnek.

## 2. A koordináták skálázása

- Ez ugyanolyan felépítésű, mint az 1. részfeladat, csak más a számítás.

## 3. Két transzformáció kombinálása

- Az `f` és a `g` eljárás, ezért a `lambda` meg tudja hívni őket.
- A `g` két számot vár, az `f` viszont két számból álló listát ad vissza.
- Egy `let`-tel nevet adhatsz az `f` eredményének, így ki tudod belőle szedni a koordinátákat.

## 4. Az alakzatok a vásznon tartása

- A `let*`-gal nevet adhatsz az `f` eredményének, majd annak mindkét koordinátájának.
- Egy összehasonlítás, például a `<=`, kettőnél több argumentumot is kaphat, így egy tartományellenőrzés rövid lesz.
- Mindkét koordinátának a vásznon kell lennie, ezért az `and`-del fűzd össze a két ellenőrzést.

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
