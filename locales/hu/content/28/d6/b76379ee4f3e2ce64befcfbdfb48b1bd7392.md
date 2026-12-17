# Tippek

## Általános

- A pozíciók 0-tól számozódnak, így egy `n` hosszúságú pakli legfelső lapja az `n - 1` pozícióban van.
- Az az eljárás, amelynek a neve `!`-ra végződik, módosítja a kapott paklit, és a visszatérési értéke nem számít.
- Az R6RS [vektorokkal foglalkozó fejezete][ref-r6rs-vectors] minden vektoros eljárást leír.

## 1. Egy lap lekérése a pakliból

- Az egyik eljárás visszaadja az adott indexű elemet.

## 2. Egy lap kicserélése a pakliban

- Az egyik eljárás helyben módosítja az adott indexű elemet.

## 3. Pakli elővarázsolása

- A vektort létrehozó eljárások egyike egy hosszúságot és egy feltöltésre használt értéket vár.
  Figyelj az argumentumok sorrendjére.

## 4. A pakli elvarázsolása

- Melyik eljárás hoz létre új vektort úgy, hogy egy másik vektor minden elemén meghív egy eljárást?

## 5. A felső és az alsó lap felcserélése

- Amint beállítod az egyik pozíciót, az ott lévő lap elvész, ezért előbb mentsd el.
- A `let` vagy a `let*` segítségével nevet adhatsz a felső pozíciónak és az elmentett lapnak.

## 6. Egy lap megkeresése

- Egy nevesített `let` végigmehet a pozíciókon, 0-tól indulva.
- A ciklusnak kétféleképpen kell megállnia: amikor megtalálja a lapot, és amikor elfogynak a pozíciók.
  Előbb azt ellenőrizd, hogy elfogytak-e, hogy a `vector-ref` soha ne kapjon a végen túli pozíciót.

## 7. A pakli összeadása

- Egy vektor listává alakítható, a [magasabb rendű eljárások fogalma][concept-higher-order-procedures] pedig megmutatta, hogyan lehet egy listát összeadni.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
