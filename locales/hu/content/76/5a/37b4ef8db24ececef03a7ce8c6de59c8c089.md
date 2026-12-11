# Bevezetés

## Névterek

Alapértelmezés szerint a Tcl eljárásai és a legfelső szintű változói a globális névtérben (`::`) élnek.
Ahogy a programok növekednek, egyre nagyobb a nevek ütközésének kockázata, ha mindent a `::`-ban tartasz.
A névterek az összetartozó parancsokat és változókat külön scope-okba csoportosítják, nagyon hasonlóan más nyelvek moduljaihoz vagy csomagjaihoz.

### Névtér létrehozása (`namespace eval`)

A `namespace eval name script` használatával névteret hozhatsz létre (ha még nem létezik), és kiértékelheted benne a `script`-et:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

A `namespace eval`-en belül a `proc` az adott névtérben definiál parancsokat, nem a `::`-ban.
A névtéren kívül úgy hívod meg a parancsot, hogy a nevet a `::`-tal minősíted, például `math::double` vagy `::math::double`.
Ha ugyanazzal a névvel újra meghívod a `namespace eval`-t, a Tcl újra megnyitja a meglévő névteret, és abban értékeli ki az új szkriptet.

### Névtérváltozók (`variable`)

A `variable` parancsot a `namespace eval`-en belül használd egy névtérhez tartozó változó deklarálásához, a `proc`-on belül pedig arra, hogy erre a névtérváltozóra hivatkozz:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

Egy `proc`-on belül a `variable value` összekapcsolja a helyi `value` nevet a `counter::value` változóval, vagyis azzal a változóval, amely abban a névtérben van, ahol az eljárás definiálva van, nem pedig a hívó névterében.

### Parancsok és ensemble-ök exportálása

Ahelyett hogy a hívóknak `math::double`-t vagy `counter::next`-et kellene begépelniük, a `namespace export` és a `namespace ensemble create` segítségével egyetlen parancsként is közzéteheted a névteret, alparancsokkal (pontosan úgy, mint a `string` vagy a `dict`):

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

Csak az exportált parancsok válnak a `math` ensemble alparancsaivá, a `helper` a névtérre korlátozódó privát parancs marad (`math::helper`).
A `namespace export`-ban több parancsot is felsorolhatsz, vagy átadhatsz `*`-ot, hogy a névtér összes parancsát exportáld.

### Importálás és az aktuális névtér

A `namespace import` segítségével egy másik névtér exportált parancsait közvetlenül az aktuális scope-ba is behozhatod:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

Egy névtéren vagy eljáráson belül a `namespace current` az aktuális névtér teljesen minősített nevét adja vissza (például `::math` vagy `::`).
