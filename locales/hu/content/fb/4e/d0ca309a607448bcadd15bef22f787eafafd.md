# Boolean értékek

A Tcl-ben a kanonikus Boolean eredményeket az `1` (igaz) és a `0` (hamis) egész számok képviselik.
A Tcl parancsok és kifejezések emellett a kis- és nagybetűket nem megkülönböztető Boolean stringek széles körét fogadják el.
A Tcl az első ellenőrzés után gyorsítótárazza a natív Boolean belső reprezentációt, hogy az ismételt kiértékelések gyorsak maradjanak.

## Boolean szókincs és igazként értékelés

A Tcl két átfedő értékkategóriát ismer fel Boolean kontextusban, attól függően, melyik parancsot használod:

| Kategória | Igaz értékek | Hamis értékek | Elfogadó parancsok |
| --- | --- | --- | --- |
| Boolean literálok | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| Tetszőleges számok | Bármely nem nulla egész vagy lebegőpontos szám (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (nem `string is boolean`) |

A Boolean szavak **nem tesznek különbséget kis- és nagybetű között** (`True`, `YES`, `oFf`), és a Tcl a Boolean szó bármely **egyértelmű előtagját** is elfogadja (`t`, `tr`, `y`, `f`, `n`, `of`):

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

Az egyetlen `"o"` betűt elutasítja (`expected boolean value but got "o"`), mert kétértelmű az `on` és az `off` között.
Az általad írt kódban az egyértelműség kedvéért részesítsd előnyben a kanonikus `1`/`0` értéket vagy a teljes `true`/`false` szavakat; az előtagokkal való egyeztetés főleg az interaktív vagy konfigurációs bemenetek kezelésére szolgál.

~~~~exercism/note
Miért fogad el a Tcl `yes`/`no`, `on`/`off` és rövidített előtagokat Boolean értékként?
A Tcl 1988-ban interaktív parancsnyelvként indult, amelyet munkaállomások eszközeibe ágyaztak, ezért a `yes`/`no` és az előtag-rövidítések (`y`, `n`, `t`, `f`) beépítve voltak, hogy parancssorban gépelést takarítsanak meg.
Az `on` és az `off` 1992-ben, a korai Tk-fejlesztés során került bele, hogy illeszkedjen az X11 erőforrásfájljaihoz (`.Xdefaults`), valamint a kapcsoló stílusú widget- és csatornabeállításokhoz.
~~~~

### Csupasz szavak az `expr`-ben

Az `expr {...}` belsejében az idézőjel nélküli szavakat általában szintaktikai hibaként elutasítja (`invalid bareword`), két kivétellel: a felismert Boolean szavak (beleértve egyértelmű előtagjaikat) és a lebegőpontos `Inf`/`NaN`.
Ez teszi lehetővé, hogy a `true`, `false`, `yes`, `no`, `on` és `off` közvetlenül literálként jelenjen meg kapcsos zárójeles kifejezésekben:

```tcl
puts [expr {true && !off}]
# => 1
```

## Logikai operátorok és precedencia az `expr`-ben

Az `expr` három logikai operátort biztosít, a legmagasabb precedenciától a legalacsonyabb felé haladva:

| Operátor | Operandusszám | Precedencia | Leírás |
| --- | --- | --- | --- |
| `!` | Egyoperandusú előtag | Legmagasabb | Logikai NOT (`1`, ha az operandus hamis, `0`, ha igaz) |
| `&&` | Kétoperandusú infix | Középső | Rövidzárásos logikai AND |
| `\|\|` | Kétoperandusú infix | Legalacsonyabb | Rövidzárásos logikai OR |

Mindhárom operátor mindig `1`-et vagy `0`-t ad vissza:

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### Rövidzárásos kiértékelés

A `&&` és a `||` először a bal oldali operandusát értékeli ki, és csak szükség esetén értékeli a jobb oldalit:

- Az `a && b` esetén, ha `a` hamis, az `expr` azonnal `0`-t ad vissza anélkül, hogy kiértékelné `b`-t.
- Az `a || b` esetén, ha `a` igaz, az `expr` azonnal `1`-et ad vissza anélkül, hogy kiértékelné `b`-t.

A rövidzárásos kiértékelés lehetővé teszi, hogy megvédj egy kifejezést, amely egyébként érvénytelen bemeneten elbukna:

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

Mivel a `[string is boolean -strict $raw]` `0`-t ad vissza, az `expr` soha nem próbálja meg `$raw`-t Booleanként értelmezni.

### Értékek normalizálása a `bool()` függvénnyel

Az egyoperandusú `expr` átalakítás nélkül adja vissza az operandusát (`expr {"true"}` értéke `"true"`, az `expr {42}` értéke pedig `42`).
Amikor egy eljárásnak kanonikus `1`-et vagy `0`-t kell visszaadnia egy olyan változóból, amely `"yes"`-t, `"false"`-t vagy nem Boolean számot tartalmazhat, csomagold `bool()`-ba (ami a `::tcl::mathfunc::bool` függvényre oldódik fel), vagy negáld kétszer a `!!` operátorral:

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### Logikai és bitenkénti operátorok

Ne keverd össze a logikai `&&` és `||` operátort az egykarakteres, bitenkénti `&` és `|` operátorral:

- A `&&` és a `||` bármely Boolean szót vagy számot elfogad, rövidre zár, és mindig `1`-et vagy `0`-t ad vissza.
- A `&` és a `|` **csak egész számokat** fogad el (`"true"` vagy `1.5` esetén elbukik), **mindkét** oldalt mohón kiértékeli, és bitenkénti eredményt számít (`expr {2 & 1}` értéke `0`, noha a `2` és az `1` is igazként értékelődik!).

## Boolean stringek vizsgálata a `string is` parancsokkal

Megbízhatatlan szöveg érvényesítéséhez anélkül, hogy kivételt váltanál ki, használd a `string is` parancscsaládot:

- `string is boolean ?-strict? string`: `1`-et ad vissza, ha a `string` érvényes Boolean literál, egyébként `0`-t.
- `string is true ?-strict? string`: `1`-et ad vissza, ha a `string` érvényes igaz literál (`1`, `true`, `yes`, `on` vagy egyértelmű előtag).
- `string is false ?-strict? string`: `1`-et ad vissza, ha a `string` érvényes hamis literál (`0`, `false`, `no`, `off` vagy egyértelmű előtag).

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

Fontos viselkedések, amelyeket érdemes megjegyezni:

- **Érvényesítéshez mindig add meg a `-strict` kapcsolót**: Történelmileg a `string is <class> ""` `1`-et ad vissza üres stringre, hogy az interaktív űrlapmezők gépelés közben üresen maradhassanak.
  A `-strict` átadásával az üres stringek `0`-t adnak vissza.
- **Csak a Boolean szókincs**: Az `expr`-től és a `bool()`-tól eltérően a `string is boolean` elutasítja az általános egész és lebegőpontos számokat, például a `2`, `-1`, `0x1` vagy `0.0` értéket.

## Gyakori buktatók

- **Boolean értékek összehasonlítása `==` operátorral**: Soha ne írd, hogy `expr {$flag == true}` vagy `expr {$flag == 1}`.
  A Tcl-ben a `==` csak akkor végez numerikus összehasonlítást, ha mindkét operandus szám; egyébként stringeket hasonlít össze, így az `expr {"true" == 1}` és az `expr {"yes" == "true"}` is `0`-t ad!
  Írd azt, hogy `expr {bool($flag)}` (vagy tagadáshoz `expr {!$flag}`), és két Boolean logikai ekvivalenciáját az `expr {bool($a) == bool($b)}` kifejezéssel hasonlítsd össze.
- **Ha azt várod, hogy az egyargumentumú `expr {$flag}` `1`-et vagy `0`-t adjon vissza**: Az `expr {$flag}` `"true"`-t ad vissza, ha a `$flag` értéke `"true"`.
  Használd az `expr {bool($flag)}` kifejezést, amikor `1` vagy `0` visszatérési értékre van szükség.
- **A `-strict` elfelejtése a `string is boolean` parancsnál**: A `[string is boolean ""]` értéke `1`, míg az `expr {bool("")}` hibát vált ki.
  Mindig írd azt, hogy `string is boolean -strict $val`.
- **A `&` vagy `|` használata `&&` vagy `||` helyett**: Az egykarakteres `&` és `|` egész számokon működő bitenkénti operátorok, amelyek sem nem zárnak rövidre, sem nem fogadnak el olyan szavakat, mint a `"true"`.
