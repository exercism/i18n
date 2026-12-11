# Tippek

## Általános

- A `for` és `while` feltételkifejezéseit mindig tedd kapcsos zárójelbe (`for {set i 0} {$i < $len} {incr i}` és `while {$days < $len}`), a feltételeken belüli részkifejezéseket pedig ne tedd `[expr {...}]`-be.
- Ha egy lista minden elemét sorrendben járod be, részesítsd előnyben a `foreach`-et, ha pedig konkrét indexhatárokkal vagy egyedi léptetéssel dolgozol, a `for`-t.
- A Tcl ciklusparancsai `""`-t adnak vissza, ezért a ciklus előtt hozz létre egy gyűjtőváltozót, és utána azt add vissza.
- Nézd meg a [ciklusok fogalmát][loops], a [listák fogalmát][lists], valamint a hivatalos Tcl 9.0 kézikönyv [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break] és [`continue`][tcl-continue] oldalát.

## 1. Számold ki a látogató madarak összes számát

- A `foreach`-csel iterálj végig `$birdsPerDay` minden egyes napi értékén (az első argumentumként egy `$` nélküli változónevet adj át).
- Az `incr` paranccsal add hozzá az egyes napok értékét a futó összeghez.

## 2. Számold ki a látogató madarak számát egy adott héten

- Az `expr {($week - 1) * 7}` segítségével számold ki a `$week` kezdőindexét, a záró index pedig `7` nappal később van (ez az index már nem tartozik bele).
- Használj `for` ciklust a kezdő indextől a záró indexig, és az egyes elemeket a `lindex`-csel indexeld.

## 3. Javíts ki egy számolási hibát

- Ne feledd, hogy az `incr` elfogad egy léptetési argumentumot (`incr i 2`), amit közvetlenül beírhatsz a `for` ciklus `next` szkriptjébe.
- Olvasd ki az aktuális elemet a `lindex`-csel, adj hozzá `1`-et, majd a `lset`-tel frissítsd a helyi `birdsPerDay` változót a `$i` indexen.

## 4. Találd meg, hány nap kellett a cél madárszám eléréséhez

- A `$target <= 0` esetet rögtön az elején kezeld úgy, hogy `0`-t adsz vissza.
- Használj `while` ciklust, ami addig fut, amíg van még nap a `$birdsPerDay` listában, és a gyűjtött összeg még nem éri el a `$target` értékét (vagy lépj ki korábban `break`-kel, amint `$total >= $target`).
- A ciklus befejezése után nézd meg, hogy a `$total` elérte-e a `$target` értékét, és ez alapján döntsd el, hogy a napok számát vagy `-1`-et adsz vissza.

## 5. Add össze a madárszámokat a forgalmas napokon a kamera kiesése előtt

- Iterálj végig a `$birdsPerDay` elemein `foreach`-csel, hogy megvizsgáld az egyes napok értékét.
- Ha az érték `-1`, azonnal lépj ki a ciklusból `break`-kel.
- Ha az érték kevesebb, mint `5`, a `continue`-nal hagyd ki az iteráció hátralévő részét, mielőtt még hozzáadnád a forgalmas napok összegéhez.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
