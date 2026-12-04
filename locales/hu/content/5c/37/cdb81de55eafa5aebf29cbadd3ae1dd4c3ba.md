# Listaiteráció

A Tcl a listák fölötti iterációt általános, összeépíthető mintának tekinti, amelyet a `foreach`, az `lmap` és az `lfilter` közösen használ. A numerikus tartományokat előállító `lseq` paranccsal együtt ezekkel kézi indexszámlálók és módosítható gyűjtőváltozók nélkül építhetsz, alakíthatsz át, szűrhetsz és járhatsz be listákat.

## Többváltozós `foreach`

Általános formájában a `foreach` a ciklustörzs előtt egy vagy több változólista és értéklista párt fogad:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Ha egy lista csoportosított rekordokat tárol egymás után (például kulcs-érték párokat, koordinátákat vagy lapos táblázatokat), akkor a `varlist1` helyére kapcsos zárójelek közé zárt változónévlistát adj meg:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Ha a lista hossza nem pontosan a változók számának többszöröse, akkor az utolsó iterációban megmaradó változók értéke `""` lesz:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## Többlistás `foreach`

Ha két vagy több listát szeretnél lépésre pontosan, egyszerre bejárni, akkor a törzs előtt váltakozva add meg a változólista és az értéklista argumentumokat:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

A ciklus annyiszor fut le, ahányszor a leghosszabb lista megköveteli. A rövidebb listák `""` értéket adnak, amint elfogynak az elemeik. A többváltozós szétpakolást és a többlistás iterációt egyetlen `foreach` hívásban is kombinálhatod:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Listák átalakítása az `lmap` segítségével

Az `lmap` ugyanazt a szinopszist használja, mint a `foreach`, de egy új listát ad vissza, amely az egyes iterációkban a törzs eredményét tartalmazza:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

Ha a `continue` utasítást használod az `lmap`-on belül, abban az iterációban kimarad az elem hozzáfűzése, a `break` pedig idő előtt kilép a ciklusból, és visszaadja az addig összegyűjtött elemeket:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

A `lmap`-ot részesítsd előnyben azzal szemben, hogy egy üres listát inicializálsz, és a `foreach` belsejében `lappend`-et hívsz. Vedd figyelembe, hogy a `lmap` értékalapú, és nem módosítja a bemeneti listát.

## Listák szűrése az `lfilter` segítségével (Tcl 9.1)

Az `lfilter` (a Tcl 9.1-ben jelent meg) ugyanazt a ciklusszinopszist használja:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Minden iterációban kiértékeli a `body`-t, és megtartja azokat az elemeket, amelyeknél a szkript logikai igaz értéket ad vissza:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Az `lfilter` használatának fontos részletei

- **A törzs Tcl-szkript, nem `expr`-kifejezés**: írd így: `{expr {$n > 3}}`, és ne így: `{$n > 3}`. Egy csupasz kifejezés, például a `{$n > 3}`, a behelyettesített számot próbálja parancsnévként meghívni, és emiatt hibára fut.
- **Többváltozós és többlistás gyűjtés**: ha az `lfilter` több változót vagy több listát használ, csak az **első változólista első változójának** értéke kerül be az eredménybe:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` és `break`**: akárcsak a `lmap`-ban, a `continue` kihagyja az aktuális elemet (anélkül, hogy megtartaná), a `break` pedig idő előtt leállítja az iterációt, és visszaadja az addig összegyűjtött elemeket.

## Sorozatok előállítása az `lseq` segítségével (Tcl 9.0)

Az `lseq` (a Tcl 9.0-ban jelent meg) számokból (egész vagy lebegőpontos értékekből) álló listát állít elő anélkül, hogy `for` ciklusra lenne szükség:

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

Megadhatsz lépésközt a `by`, illetve rögzített elemszámot a `count` kulcsszóval is:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### Az `lseq` gyakori buktatói

- **Irány és a lépésköz előjele**: az `lseq 5 to 1` automatikusan `-1`-es lépésközzel halad, de ha olyan explicit `by` lépésközt adsz meg, amelynek előjele a végértéktől elfelé mutat (például `lseq 1 to 5 by -1`), akkor az `lseq` üres listát ad vissza (`{}`).
- **Nincs `from` kulcsszó**: az `lseq` első argumentumaként közvetlenül a `start` áll (`lseq 1 to 5`, nem pedig `lseq from 1 to 5`).
- **Lebegőpontos kerekítés**: mint minden IEEE 754-es lebegőpontos aritmetikánál, a tört lépésközök apró kerekítési eltéréseket halmozhatnak fel; ha pontos tizedesértékekre van szükség, inkább egész értékekkel dolgozó `lseq`-et használj, és a skálázást az `lmap`-on belül végezd el.
