# Utasítások

Elyse leendő varázslóként néhány alapvető dolgot szeretne gyakorolni.
Van egy kártyakötege, amivel trükköket szeretne végrehajtani.

Hogy egy kicsit könnyebb legyen a dolga, csak az 1-től 10-ig terjedő kártyákat használja, így a kártyakötege számokból álló vektorként ábrázolható.
A kártya pozíciója a vektorban elfoglalt indexe: a 0. pozíció a köteg *alja*, az utolsó pozíció pedig a *teteje*.

## 1. Kártya lekérése a kötegből

Egy kártya kiválasztásához definiáld a `get-card` eljárást, amely egy köteget és egy pozíciót vesz át.
Az adott pozíción lévő kártyát adja vissza.

```scheme
(get-card '#(1 2 4 1) 2)
; => 4
```

## 2. Kártya cseréje a kötegben

Egy kis kézügyességi trükk: definiáld a `set-card!` eljárást, amely egy köteget, egy pozíciót és egy új kártyát vesz át.
Megváltoztatja a köteget, az adott pozícióra teszi a cserekártyát.
A visszatérési értéke nem számít.

```scheme
(define stack (vector 1 2 4 1))
(set-card! stack 2 6)
stack
; => #(1 2 6 1)
```

## 3. Kártyaköteg elővarázslása

Varázsolj elő kártyákat a semmiből: definiáld a `make-stack` eljárást, amely egy kártyát és egy darabszámot vesz át.
Egy új köteget ad vissza, amelyben annyi példány van a kártyából.

```scheme
(make-stack 7 3)
; => #(7 7 7)
```

## 4. A köteg elvarázsolása

Elyse kedvenc varázslata minden kártya értékét megduplázza.
Definiáld az `enchant` eljárást, amely egy köteget vesz át.
Egy új köteget ad vissza, minden kártya kétszeresével, az eredeti köteget pedig változatlanul hagyja.

```scheme
(enchant '#(1 2 4 1))
; => #(2 4 8 2)
```

## 5. A felső és az alsó kártya felcserélése

Definiáld a `swap-top-and-bottom!` eljárást, amely egy legalább egy kártyát tartalmazó köteget vesz át.
Megváltoztatja a köteget: felcseréli a felső és az alsó kártyáját, a többit pedig a helyén hagyja.
A visszatérési értéke nem számít.

```scheme
(define stack (vector 5 9 7 1))
(swap-top-and-bottom! stack)
stack
; => #(1 9 7 5)
```

## 6. Kártya megkeresése

Definiáld a `find-card` eljárást, amely egy köteget és egy kártyát vesz át.
A kártya pozícióját adja vissza, vagy `#f`-et, ha a kártya nincs a kötegben.
Ha a kártya többször is szerepel, a legkisebb pozíciót adja vissza.

```scheme
(find-card '#(5 9 7 1) 7)
; => 2

(find-card '#(5 9 7 1) 10)
; => #f
```

## 7. A köteg összegzése

Definiáld a `stack-total` eljárást, amely egy köteget vesz át.
A kötegben lévő összes kártya összegét adja vissza, üres köteg esetén pedig 0-t.

```scheme
(stack-total '#(1 2 4 1))
; => 8
```
