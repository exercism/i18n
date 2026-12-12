# Részletek

A `re` modul a szövegként megírt **elemző kifejezésnyelvtanokat** (PEG-eket) illeszti.
Az LPeg könyvtárra épül, és a `require 're'` utasítással töltődik be.
A PEG-ek olyasmire is képesek, amire a Lua-minták nem: választhatnak alternatívák közül, ismételhetnek csoportokat, előretekinthetnek és illeszthetnek egymásba ágyazott szerkezeteket.

## Függvények

| Függvény | Eredmény |
| --- | --- |
| `re.match subject, pattern, init` | az `init`-től induló egyezésnél (alapértelmezés: 1): a rögzítések, illetve ha nincsenek rögzítések, az egyezés utáni pozíció |
| `re.find subject, pattern, init` | az `init`-től induló első egyezés kezdő- és végpozíciója bárhol; a rögzítéseket nem adja vissza |
| `re.gsub subject, pattern, repl` | a vizsgált szöveg, minden egyezést lecserélve |
| `re.compile pattern, defs` | egy újrahasznosítható mintaobjektum |

A `match` és a `find` hiba esetén `nil`-t ad vissza.
A `match` **horgonyzott**: csak a kezdőpozíción próbálkozik.
A mintának nem kell elfogyasztania a teljes vizsgált szöveget, ezért amikor kell, fejezd be a `!.` jellel.

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

A `re.gsub` `repl` argumentuma lehet string, tábla vagy függvény.
Egy stringben a `%1` az első rögzítést jelöli, a `%0` pedig a teljes egyezést; használd a `%0`-t, ha a mintának nincsenek rögzítései.
A táblában az első rögzítéssel vagy a teljes egyezéssel keres, és ha az eredmény `nil`, az egyezés változatlan marad.
A `string.gsub`-tól eltérően egy függvény nem adhat vissza `nil`-t vagy `false`-t, egy tábla pedig nem tartalmazhat `false`-t, különben a `re.gsub` hibát dob.
Magát az egyezést add vissza, hogy változatlan maradjon.

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## Szintaxis

A minta részei közötti szóközöket figyelmen kívül hagyja, a `--` pedig megjegyzést indít.

| Minta | Illeszkedik |
| --- | --- |
| `'text'`, `"text"` | szó szerinti szöveg; az idézőjelek között nincsenek escape-szekvenciák |
| `[abc]`, `[a-z]`, `[^a-z]` | egy halmazba tartozó, illetve nem tartozó karakter |
| `.` | bármely karakter |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | betű, számjegy, betű vagy számjegy, szóköz, kisbetű, nagybetű, írásjel, hexadecimális számjegy, vezérlőkarakter; a nagybetűs változat tagadást jelent |
| `%nl` | sortörés |
| `p q` | sorozat |
| `p / q` | sorrendi választás |
| `p?`, `p*`, `p+` | opcionális, nulla vagy több, egy vagy több |
| `p^n`, `p^+n`, `p^-n` | pontosan, legalább, legfeljebb `n` |
| `&p`, `!p` | és-predikátum, tagadó predikátum |
| `(p)` | csoportosítás |
| `name`, `<name>` | egy szabály a nyelvtanban; a két forma ugyanazt jelenti |

Egy idézőjel karakter illesztéséhez tedd a másik fajta idézőjel közé.

A Lua-minták néhány szokása nem öröklődik:

- A zárójelek csak csoportosítanak; a rögzítéshez `{ }` kell.
- A `%` nem tud írásjelet escape-elni, még egy halmazon belül sem.
- Nincs `$` vagy `-` ismétlés; a vizsgált szöveg végéhez használd a `!.` jelet.
- A `^` az ismétlésszámokhoz, halmazon belül pedig a tagadáshoz használható.

Egy halmazban a karakterosztály után álló betűt, számjegyet vagy `_`-t hosszabb névként olvassa, ezért a `[%d_]` hibát ad.
Tedd ezeket a karaktereket a karakterosztály elé: `[_%d]`.

## A PEG szemantikája

A Lua-minta visszaadhat karaktereket, és újrapróbálkozhat, amikor a minta többi része meghiúsul.
A PEG nem léphet vissza egy már sikeres választásba vagy ismétlésbe.

A `p / q` mintában, ha a `p` egyszer sikerült, a `q` soha nem kerül kipróbálásra, még akkor sem, ha valami később meghiúsul:

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

Az ismétlés is **birtokló**: mindent elvesz, amit csak tud, és semmit sem ad vissza.

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

A predikátumokkal megadhatod, hol álljon meg egy ismétlés, például `(!'end' .)*`.

A predikátum előretekint, és nem fogyaszt semmit: a `&p` csak akkor sikeres, ha a `p` itt illeszkedik, a `!p` pedig csak akkor, ha a `p` nem.

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

A kis- és nagybetű megkülönböztetését nem lehet kikapcsolni.
Írd ki mindkét változatot, például `[Oo][Kk]`, vagy előbb alakítsd a vizsgált szöveget kisbetűssé.

## Nyelvtanok

A nyelvtan `name <- pattern` alakú szabályok listája.
Az illesztés az első szabállyal kezdődik.
A szabályok rekurzívak lehetnek, így az egymásba ágyazott szerkezetek leírása egyszerű:

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

A szabálynak fogyasztania kell valamit, mielőtt önmagát hívja.
Az olyan szabály, mint a `sum <- sum '+' %d+`, **balrekurzív**, és a `re` elutasítja.
Írd meg inkább ismétléssel: `sum <- %d+ ('+' %d+)*`.

A `[[...]]` string az első `]]`-nél ér véget, ezért ha a minta `]]`-t tartalmaz, használd a `[=[...]=]` formát.

## Rögzítések

| Minta | Eredmény |
| --- | --- |
| `{p}` | a `p` által illesztett szöveg, utána a benne lévő rögzítések |
| `{}` | az aktuális pozíció |
| `{\| p \|}` | a `p`-ben lévő rögzítésekből álló tábla |
| `{:name: p :}` | a `p` rögzítése (vagy az illesztett szöveg, ha nincs rögzítése), a `name` kulcs alatt tárolva a befoglaló táblában |
| `{~ p ~}` | a `p` által illesztett szöveg, a benne lévő minden rögzítés helyére annak értékét téve |
| `=name` | ugyanazt a szöveget illeszti, amelyet a `name` csoport rögzített |
| `p -> 'text'` | a string, a `%1`, `%2`, ... helyére a rögzítéseket téve |
| `p -> number` | csak az adott számú rögzítés |
| `p -> {}` | a rögzítésekből álló tábla, mint a `{\| p \|}` |
| `p -> name` | a `name` függvény eredménye, vagy ha a `name` tábla, akkor egy táblakeresés |

### Nevesített rögzítések

A nevesített csoportok kulcsokkal rendelkező táblákat építenek:

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### Behelyettesítés

A `{~ ~}` lemásolja az illesztett szöveget, és a rögzített részeket lecseréli:

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### Visszahivatkozások

A `=name` ugyanazt a szöveget követeli meg újra.
Lent a `! =quote .` jelentése: „bármely karakter, amely nem a nyitó idézőjel”:

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## Definíciók

A `re.compile` második argumentuma egy tábla azokkal az értékekkel, amelyeket a nyelvtan megnevezhet.
A `re.match` nem fogad ilyet, ezért előbb fordítsd le a mintát.

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

A `%` utáni név is ebből a táblából jön, így újra felhasználhatsz egy lefordított mintát:

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### Illesztés idejű rögzítések

A `p => name` **illesztés közben** hívja meg a függvényt, `name(subject, position, ...)` alakban.
A `position` éppen a `p` által illesztett szöveg után van, a `...` pedig a rögzítései, vagy ha nincsenek, a teljes egyezés.
Ha `true`-t ad vissza, elfogadja az egyezést; ha `false`-t vagy `nil`-t, elutasítja.
A `match` nem adja vissza a `p` rögzítéseit:

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### Halmozás

A `p >> name` balról jobbra egyesíti a rögzítéseket.
Egy korábbi rögzítés után következik, amely a kezdőérték.
A függvényt az eddigi értékkel és a `p` rögzítéseivel hívja meg, az eredménye pedig az új érték lesz:

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## Mikor melyiket használd

A Lua-minták elegendőek egyszerű alakzatok megkereséséhez vagy lecseréléséhez, és nem igényelnek könyvtárat.
Akkor nyúlj a `re`-hez, ha alternatívákra, ismétlődő csoportokra, előretekintésre vagy egymásba ágyazásra van szükséged.
Ha a mintákat szöveg helyett MoonScript-értékekből akarod felépíteni, használd az alapul szolgáló LPeg könyvtárat.
