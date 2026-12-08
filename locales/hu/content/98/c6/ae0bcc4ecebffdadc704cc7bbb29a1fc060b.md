# Idézés és helyettesítés

A Tcl teljes szintaxisát 12 szabályból álló kis halmaz irányítja, amelyet [**Dodekalogue**][dodekalogue] néven ismernek.
A legtöbb nyelvben a kulcsszavakra, az operátorokra és a string-literálokra külön szintaxisszabályok vonatkoznak.
A Tcl ehelyett minden szkriptet szavakból álló parancsokká bont, majd ezekre a szavakra egyetlen balról jobbra haladó menetben alkalmazza az idézési és helyettesítési szabályokat, és a kapott szavakat átadja az egyes parancsoknak.

## Szavak és idézési határok

Alapértelmezés szerint a szóköz jellegű karakterek (szóközök és tabulátorok) választják el a szavakat, a sortörések és a pontosvesszők (`;`) pedig a parancsokat.
Ha egyetlen szón belül szóközt, sortörést vagy pontosvesszőt szeretnél használni, akkor kapcsos zárójelekkel `{}` vagy idézőjelekkel `""` kell közrefognod.

A Tcl egyik fontos szabálya, hogy az idézőjelek és a kapcsos zárójelek csak akkor fejtik ki hatásukat, ha egy szó **első karaktereként** állnak.
Ha a `"` vagy a `{` egy szó közepén jelenik meg, a Tcl egyszerű literál karakterként kezeli:

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Kapcsos zárójelek (`{}`): halasztott és literál csoportosítás

A kapcsos zárójelek mindent egyetlen szóvá fognak össze a hozzá tartozó csukó zárójelig, anélkül hogy változó-, parancs- vagy backslash-helyettesítést végeznének:

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

A `{...}` belsejében lévő egymásba ágyazott kapcsos zárójeleket a Tcl számon tartja, és az érték részeként megőrzi, ezért vannak az eljárástörzsek, az `if` blokkok és az `expr` kifejezések kapcsos zárójelek között.
Mivel a Tcl a zárójelpárokat még a `{...}` belsejében is számolja, a kapcsos zárójelek közé zárt szóban minden pár nélküli literál kapcsos zárójelet backslashsel kell escape-elned (`\{` vagy `\}`).

A „nincs helyettesítés a kapcsos zárójelek között” szabály egyetlen kivétele a **backslash-sortörés** (`\` a sor legvégén): a Tcl a backslasht, a sortörést és a következő sor eleji szóközöket vagy tabulátorokat egyetlen szóközzel helyettesíti, még a kapcsos zárójelek között is.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Idézőjelek (`""`): csoportosítás helyettesítéssel

Az idézőjelek mindent egyetlen szóvá fognak össze a hozzá tartozó csukó idézőjelig, a szóközöket, a sortöréseket és a pontosvesszőket is beleértve.
A kapcsos zárójelekkel ellentétben az idézőjelek engedik a változóhelyettesítést (`$`), a parancshelyettesítést (`[...]`) és a backslash-helyettesítést (`\`) a szón belül:

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

A pontos verziószám a Tcl telepítésétől függően eltérhet.

## Változóhelyettesítés (`$`)

Amikor a Tcl `$` karakterhez ér, beolvassa a változó nevét, és a helyére az értékét teszi.
Két formája van:

- `$name`: Olyan változót olvas be, amely ASCII-betűkből, számjegyekből és aláhúzásjelekből áll.
- `${name}`: Olyan változót olvas be, amelynek nevében a `[A-Za-z0-9_]` halmazon kívüli karakter is szerepel, vagy elválasztja a nevet a mellette álló karakterektől.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Parancshelyettesítés (`[...]`)

A szögletes zárójelek `[...]` egy beágyazott Tcl-szkriptet futtatnak, és a zárójelek közötti kifejezés helyére a szkript utolsó parancsának visszatérési értékét teszik:

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

A parancshelyettesítések egymásba ágyazhatók, és nem hoznak létre új szóhatárokat:

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Az egész szóként használt parancshelyettesítés mindig pontosan egy argumentumnak számít, akkor is, ha az eredménye szóközöket tartalmaz:

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Backslash-helyettesítés (`\`)

A backslash `\` kikapcsolja a következő karakter különleges jelentését, vagy egy vezérlő- illetve Unicode-karaktert állít elő.
A gyakori escape-ek:

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: Literál különleges karakterek.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: Szabványos vezérlőkarakterek.
- `\xHH`: Kétjegyű hexadecimális karakter.
- `\uHHHH` és `\UHHHHHHHH`: Négy- és nyolcjegyű Unicode-kódpontok (a Tcl 9 tisztán kezeli a teljes Unicode escape-eket).
- `\` és utána sortörés: sorfolyatás, amely a backslasht, a sortörést és a következő sor eleji behúzást egyetlen szóközzé vonja össze.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Egymenetes kiértékelés (nincs újraszkennelés)

A Tcl a helyettesítéseket **egyetlen menetben**, balról jobbra végzi.
A változó- vagy parancshelyettesítés eredményét soha nem szkenneli újra további `$`, `[...]` vagy szófelbontó karakterek után kutatva:

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Mivel a Tcl nem bontja fel újra a helyettesített értékeket a szóközök mentén, a szóközt tartalmazó változó egyetlen argumentumként kerül át a parancsnak:

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Gyakori buktatók

- **Idézőjel vagy kapcsos zárójel a szó közepén**: a `set x hello"world"` megtartja az idézőjeleket literál karakterként, ezért tedd az idézőjeleket az egész szó köré (`"helloworld"`).
- **Elfelejtett `\` a literál `$` vagy `[` előtt idézőjelek között**: ha nincs szükség helyettesítésre, használj kapcsos zárójeleket `{...}`, vagy a `"..."` belsejében escape-eld őket `\$` és `\[` formában.
- **Pár nélküli kapcsos zárójelek a `proc` törzsén belüli megjegyzésekben**: mivel a `proc` törzse kapcsos zárójelek közé zárt szó, egy pár nélküli `{` vagy `}` még egy `#` megjegyzésen belül is elrontja a feldolgozást, hacsak nem escape-eled.

  ~~~~exercism/caution
  Ez egy gyakran elkövetett hiba.
  
  A legtöbb nyelvvel ellentétben a Tcl nem ismeri fel a megjegyzéseket, miközben egy kapcsos zárójelek közé zárt szó végét keresi.
  Csak a zárójeleket számolja, így a megjegyzés szövegét ugyanúgy kezeli, mint bármely más szöveget.
  A megjegyzéseket csak később ismeri fel, amikor a törzset szkriptként kiértékeli.
  A megjegyzésben szereplő kiegyensúlyozott zárójelek ártalmatlanok, de egy pár nélküli zárójel felborítja a számlálást:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Egy pár nélküli `}` korán lezárja a törzset, ezért a szándékolt törzs többi része legfelső szintű parancsként fut le helyette.
  A problémát úgy kerülheted el, hogy kiegyensúlyozod a zárójeleket, vagy escape-eled őket (`\{`, `\}`) a megjegyzésben.
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
