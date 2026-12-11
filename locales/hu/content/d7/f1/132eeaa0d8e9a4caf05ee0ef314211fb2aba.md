# Bevezetés

## Hibakezelés

A Tcl-ben a hibák nem különleges kivételobjektumok, hanem **visszatérési kódok**, amelyekhez hibaüzenet és metaadatok tartoznak.
A normál eredménye (a `return` vagy az utolsó parancs által előállított érték) mellett minden parancs előállít egy belső egész státuszkódot is: `0` (`ok`) a normál befejeződéshez, és `1` (`error`), amikor hiba történik.
Általában csak az eredményértéket látod, mert a Tcl a `0` (`ok`) kódot csendben kezeli.
Amikor azonban egy parancs hibakódot (`1`) állít elő, a Tcl leállítja a normál végrehajtást, és visszafejti a hívási vermet, amíg egy `try` vagy `catch` kezelő el nem kapja, vagy a szkript be nem fejeződik.

### Hibák kiváltása (`error`, `throw` és `return -code error`)

A Tcl három fő módot kínál a hiba jelzésére:

- `error message` általános hibát vált ki a megadott üzenettel.
- `throw typeWords message` hibát vált ki strukturált hibakóddal (kapcsos zárójelek közé tett, szóközzel elválasztott szavak, például `{INPUT INVALID_PORT}`) és ember által olvasható `message` üzenettel.
- `return -code error -errorcode typeWords message` közvetlenül egy eljárásból ad vissza hibát, opcionális metaadatokkal.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

Akkor használd a `throw`-ot (vagy a `return -code error -errorcode ...` utasítást), amikor a hívóknak programozottan meg kell különböztetniük az egyes hibakategóriákat.

### Strukturált hibakezelés a `try` utasítással

A `try` parancs kiértékel egy törzset, majd a `trap`, `on` és `finally` ágak valamelyikére irányít:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` azokat a hibákat fogja el, amelyeknek a `-errorcode` értéke `pattern`-nel kezdődik (például a `trap {INPUT}` illeszkedik az `{INPUT INVALID_PORT}` kódra).
  Az ágakat sorrendben vizsgálja meg, ezért a konkrétabb mintákat tedd az általánosabbak elé.
- `on code {msgVar}` visszatérési kód alapján illeszt (`ok`, `error`, `return`, `break`, `continue` vagy egy egész szám).
  Az `on error` minden hibát elkap, függetlenül annak `-errorcode` értékétől.
- `finally body` mindig lefut, miután a `try` (és a hozzá illeszkedő kezelő) befejeződött, akár sikeres volt, akár hibát váltott ki.

A `{msgVar}` változólista lehet `{}` is, ha nincs szükséged az üzenetre, vagy `{msgVar optsVar}`, ha az opciók szótárát is el szeretnéd kapni (a szótárakról a tanulási útvonal más részén esik szó).

### Hibák gyors elnyomása a `catch` utasítással

Egyszerű ellenőrzésekhez a `catch` kiértékel egy szkriptet, és visszaadja annak numerikus visszatérési kódját (`0` az `ok`, `1` az `error` esetén).
A szkript eredményét (vagy hibaüzenetét) egy opcionális változóban is eltárolja:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

Többágú hibakezeléshez vagy garantált takarításhoz inkább a `try`-t válaszd a `catch` helyett.
