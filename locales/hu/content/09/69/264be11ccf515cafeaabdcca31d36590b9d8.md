# Bevezetés

A string **bájtok** sorozata.
A hétköznapi angol betűknél egy bájt egy karakter.
A legtöbb más karakter, például az `é`, a `世` vagy a `🌙`, egynél több bájtot foglal el.

## Bájtok és kódpontok

A Unicode minden karakterhez hozzárendel egy számot, amit **kódpontnak** nevezünk.
Az `A` 65, az `é` 233, a `世` pedig 19990.

A **UTF-8** a szokásos módja annak, hogy ezeket a számokat bájtokként tároljuk.
Egy-egy kódpont egy és négy bájt közötti helyet foglal el.

A `#` operátor és az általad már ismert string-metódusok bájtokon dolgoznak, nem karaktereken:

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

A `reverse` esetében ugyanez a probléma: a bájtokat fordítja meg, amivel szétzilál minden többbájtos karaktert.

## A `utf8` könyvtár

A Lua beépített `utf8` könyvtára kódpontokkal dolgozik.

A `utf8.len` megszámolja őket:

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

Ha a string nem érvényes UTF-8 (például félbevágtak egy karaktert), a `utf8.len` `nil`-t ad vissza.

## Átváltás karakterek és számok között

A `utf8.codepoint text` az első karakter kódpontját adja.
Ha másik karaktert szeretnél olvasni, add meg második argumentumként annak a bájtnak a pozícióját, ahol a karakter kezdődik.
A `utf8.char` ennek az ellenkezőjét csinálja: egy vagy több számból stringet készít:

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## Minden karakter bejárása

A `utf8.codes` egy `for` ciklusban használható.
Minden körben két értéket ad: annak a bájtnak a pozícióját, ahol a karakter kezdődik, és a karakter kódpontját:

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

A `utf8.char code` segítségével minden számot visszaalakíthatsz karakterré.
Ha nincs szükséged a pozícióra, nevezd el `_` néven.

## Egy karakter bájtjainak megkeresése

Ha karakterek szerint szeretnél szeletelni egy stringet, tudnod kell, mely bájtokat foglalja el az egyes karakterek.
A `utf8.offset text, n` két számot ad vissza: az `n`-edik karakter első és utolsó bájtjának pozícióját.
Egy MoonScript-függvény több értéket is visszaadhat.
Ha mindkettőt meg akarod tartani, írj két változónevet vesszővel elválasztva az `=` bal oldalára:

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

A negatív `n` a végétől számol, így a `-1` az utolsó karaktert jelenti.

Több karakter kivételéhez használd az első karakter kezdetét és az utolsó karakter végét:

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

Ha csak egy változót sorolsz fel, mint a `start` esetében, csak az első számot kapod meg.

Ha az `n` eggyel nagyobb a karakterek számánál, a `utf8.offset` még mindig számot ad vissza: a string végét követő pozíciót.
Ha az `n` ennél is nagyobb, `nil`-t ad vissza.
Ha ellenőrizni szeretnéd, hogy az `n`-edik karakter valóban létezik-e, hasonlítsd össze az `n`-t a `utf8.len text` értékével.
