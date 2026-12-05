# Tömbök

A Tcl tömbjei asszociatív hashtáblák (string kulcstól értékig), amelyek a változók szintjén valósulnak meg.
Minden `arr(key)` elem úgy viselkedik, mint egy különálló változó: közvetlenül használhatod rajta a `set`, `append`, `lappend`, `incr` és `unset` parancsot.

## A tömb szintaxisa és a kulcsok helyettesítése

A `$arr(key)` vagy a `set arr(key) value` esetén a Tcl a `key` helyén végrehajtja a változó- és parancshelyettesítést, szófelbontást viszont nem végez:

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

Ne tedd idézőjelbe a kulcsot a zárójelek között (a `$qty("red apple")` olyan kulcsot keres, amelynek a nevében szó szerint benne van az idézőjel karakter!).
Ha egy tömbelem értékét közvetlenül betűk vagy számjegyek elé szeretnéd beilleszteni, tedd kapcsos zárójelbe az egész hivatkozást: `${qty(red apple)}kg`.

## Az `array` alapvető alparancsai

- `array set arrName list` -- páros hosszúságú kulcs-érték listából tölti fel az `arrName` tömböt. Az `array set arrName {}` hívás üres tömböt hoz létre, ha az `arrName` még nem létezik.
- `array get arrName ?pattern?` -- az illeszkedő bejegyzéseket lapos kulcs-érték listaként adja vissza (a sorrend nem meghatározott).
- `array names arrName ?mode? ?pattern?` -- az illeszkedő kulcsokat adja vissza (`-exact`, `-glob` vagy `-regexp`; alapértelmezés szerint `-glob`).
- `array size arrName` -- az elemek számát adja vissza (`0`, ha az `arrName` nem létezik).
- `array exists arrName` -- `1`-et ad vissza, ha az `arrName` tömb, és `0`-t, ha skalár, vagy ha nem létezik.
- `array unset arrName ?pattern?` -- törli az illeszkedő elemeket, vagy ha a `pattern` hiányzik, magát az egész tömbváltozót törli.
- `array default set arrName value` (Tcl 9 / 8.7) -- beállít egy alapértelmezett értéket, amelyet a hiányzó kulcs `$arrName(missing)` olvasásakor ad vissza.

## Hibakeresés a `parray` segítségével és a globális `env` tömb

A `parray arrName ?pattern?` az `arrName` minden illeszkedő elemét kulcs szerint rendezve a standard kimenetre írja -- hasznos az interaktív hibakeresés során a `tclsh`-ban.

A Tcl a beépített globális `env` tömbön keresztül teszi elérhetővé a folyamat környezeti változóit:

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

Az `env(VAR)` módosítása frissíti azt a környezetet, amelyet a Tcl-ből indított gyermekfolyamatok örökölnek.

## Tömbök átadása, és hogy mikor válaszd az `array`, illetve a `dict` parancsot

Mivel a tömbök nem értékek, nem írhatod le, hogy `return $myArray`, és nem is adhatod át a `$myArray` tömböt egy eljárás argumentumaként.
Helyette két lehetőséged van:

1. az `array get` és az `array set` segítségével oda-vissza alakítasz a tömb, illetve a lista vagy a `dict` között, vagy
2. átadod a tömb **nevét**, és a hívott eljárásban az `upvar` segítségével összekapcsolod a hívó változójával.

A modern Tcl-ben (8.5+ és 9.x) az olyan strukturált adatokhoz, amelyek érték szerint áramlanak át az eljárásokon, vagy egymásba ágyazást igényelnek, a `dict` parancsot válaszd; az `array` parancsot pedig helyi, módosítható táblákhoz, az `env` tömbhöz vagy változóhoz kötött kötésekhez (például `-textvariable` vagy `vwait`) használd.
