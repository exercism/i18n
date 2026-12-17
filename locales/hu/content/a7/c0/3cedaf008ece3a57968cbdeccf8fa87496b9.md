# Utasítások

Egy kutatóintézet észrevette, hogy néhány fiatal kutatója nem éppen optimális módszereket használ az elemzései során.
Az egyik ilyen módszer, hogy a valószínűségeket rögtön lebegőpontos számmá alakítják, még a további számítások előtt.

A tapasztalt kutatók inkább pontos törtekkel számolnak, amelyek soha nem veszítenek a pontosságból.
Szeretnék tudni, hogy a fiatal kutatók szokásai megváltoztatták-e a vizsgálataik eredményét.

Kétféle vizsgálatot végeztek:

- Rengeteg tesztet futtattak, mindegyik egy-egy siker-valószínűséget adott, majd kiszámolták ezeknek a valószínűségeknek az átlagát.
- Sok független eseményt vizsgáltak, és annak a valószínűségét, hogy mindegyikük bekövetkezik, a valószínűségeik összeszorzásával számolták ki.

A tapasztalt kutatók arra kérnek, hogy írj eljárásokat, amelyek megmutatják, okozott-e kerekítési hibát a lebegőpontos számok használata, és ha igen, megadják a pontos eredményt.

## 1. Számold ki a sikerek és a kísérletek arányát

Definiáld a `success-ratios` eljárást, amely két azonos hosszúságú listát vesz át: `successes` és `trials`.
Minden pozícióban a `successes` azt tartalmazza, hogy a `trials`-ban szereplő kísérletek közül hány volt sikeres.

Add vissza a sikerek és a kísérletek pontos törteit tartalmazó listát, ugyanabban a sorrendben.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Keresd meg a valószínűségeket lebegőpontos számként

Definiáld a `probabilities` eljárást, amely ugyanezt a két listát veszi át.
Ugyanazokat az arányokat adja vissza, mint az 1. részfeladat, csak lebegőpontos számként, ahogy a fiatal kutatók tennék.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Ellenőrizd a valószínűségek átlagát

Definiáld a `check-mean` eljárást, amely ugyanezt a két listát veszi át.

Számold ki az 1. részfeladat pontos arányainak az átlagát és a 2. részfeladat lebegőpontos számainak az átlagát.
Mindkettőnél add össze a számokat, majd oszd el annyival, ahány szám van.

Ezután alakítsd a pontos átlagot lebegőpontos számmá, és hasonlítsd össze a lebegőpontos számok átlagával.

- Ha egyenlők, add vissza a `#t` értéket.
- Ha eltérnek, add vissza a pontos átlagot.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Ellenőrizd a független események valószínűségét

Definiáld a `check-probability` eljárást, amely ugyanezt a két listát veszi át.

Szorozd össze az 1. részfeladat pontos arányait, majd külön a 2. részfeladat lebegőpontos számait.
Ezután alakítsd a pontos szorzatot lebegőpontos számmá, és hasonlítsd össze a lebegőpontos számok szorzatával.

- Ha egyenlők, add vissza a `#t` értéket.
- Ha eltérnek, add vissza a pontos szorzatot.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Nyerd vissza az egyszerű törtet

Néhány régi jelentés csak lebegőpontos számként adja meg a valószínűséget, például `0.333`-at, amelyet egy olyan törtből kerekítettek, amely már nincs meg a kutatóknak.
A tapasztalt kutatók szeretnének visszanyerni egy valószínű törtet.

Definiáld a `simplest-ratio` eljárást, amely egy lebegőpontos `probability` és egy pontos `tolerance` argumentumot vesz át.
A legegyszerűbb pontos törtet adja vissza, azt, amelynek a legkisebb a nevezője, és legfeljebb `tolerance` távolságra van a `probability`-tól.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
