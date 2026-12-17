# Bevezetés

## Stringek

### A `character` típus

A Fortran stringtípusának neve `character`.
A stringliterálokat dupla vagy szimpla idézőjelek közé írjuk:

```fortran
"Hello"
'Hello'
```

Minden `character` értéknek van egy *hossza*, ami magának a típusnak a része.
Egy `character(len=n)`-ként deklarált változó mindig pontosan `n` karaktert tárol.
A rövidebb értéket a végén szóközökkel egészíti ki, a hosszabbat pedig levágja:

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

Hossz megadása nélkül, ahogy a `character :: initial` esetében, a hossz 1.

Egy konstans a `len=*` segítségével az értékéből veheti át a hosszát:

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

Ebben a tantervben a string típusú eredményeket dupla idézőjelek között mutatjuk, hogy a végeken lévő szóközök is láthatók legyenek.

### Stringek argumentumként és eredményként

A stringet átvevő függvény `len=*`-gal deklarálja a paramétert, így bármilyen hosszúságú stringet elfogad.

A `character(len=:), allocatable`-ként deklarált változónak *késleltetett hossza* van: azt a hosszt veszi fel, amekkora az érték, amelyet kap.
A stringet visszaadó függvény általában így deklarálja az eredményét, hogy az eredmény pontosan olyan hosszú legyen, amilyennek lennie kell.
Egy ilyen függvényhez `result` záradék kell, amely saját nevet ad az eredménynek, hogy az úgy legyen deklarálható, mint bármely más változó.
Ebben a példában az eredmény neve `greeting`, és a függvény úgy állítja be, hogy a `greeting`-nek ad értéket, nem a `greet`-nek:

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### Hossz és szóközök

| Függvény      | Eredmény                                           |
| ------------- | -------------------------------------------------- |
| `len(s)`      | az `s` hossza, a végén lévő szóközökkel együtt      |
| `trim(s)`     | `s` a végén lévő szóközök nélkül                    |
| `adjustl(s)`  | `s`, az elején lévő szóközök a végére mozgatva      |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

Az `adjustl` megtartja a string hosszát, így a `trim(adjustl(s))` mindkét végéről eltávolítja a szóközöket.

### Stringek összefűzése

A `//` operátor két stringet fűz össze.
Az eredmény hossza a két string hosszának összege, így az első string végén lévő szóközök a közepén maradnak:

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### Részstringek

Az `s(i:j)` az `s` azon része, amely az `i` pozíciótól a `j` pozícióig tart, mindkét végponttal együtt.
A pozíciók 1-től indulnak, és bármelyik végpont elhagyható:

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

Ha `j` kisebb, mint `i`, a részstring üres.
Ellenkező esetben mindkét pozíciónak a stringen belül kell lennie: a fordító ezt általában nem tudja ellenőrizni, és egy rossz pozíció rossz eredményt vagy összeomlást okoz.

### Keresés

Az `index(s, sub)` megadja azt a pozíciót, ahol a `sub` először megjelenik az `s`-ben, vagy `0`-t ad, ha nem szerepel benne:

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### Stringek összehasonlítása

A `==` és a `/=` stringeket hasonlít össze.
Két különböző hosszúságú string összehasonlítása előtt a Fortran a rövidebbet szóközökkel tölti fel, így a végén lévő szóközök nem számítanak:

```fortran
"abc" == "abc   "   ! => .true.
```
