# Utasítások

A tánccsapat sorokba áll fel, te pedig azt követed nyomon, hogy ki hol áll.

Mind az öt részfeladat a `DANCE_FORMATION` osztályba kerül.

## 1. Hányan vannak a sorban?

```sather
DANCE_FORMATION::dancer_count(|"Mia", "Ana", "Ben"|)
-- => 3
```

## 2. Ki vezet?

A vezető az, aki elöl áll.

```sather
DANCE_FORMATION::leader(|"Mia", "Ana", "Ben"|)
-- => "Mia"
```

## 3. Ki áll hátul?

A hátsó jelölő az, aki a sor végén áll, bármilyen hosszú is a sor.

```sather
DANCE_FORMATION::back_marker(|"Mia", "Ana", "Ben"|)
-- => "Ben"
```

## 4. A nyitó formáció

A társulat mindig ugyanabban a sorrendben nyit: Mia, Ana, Ben.
Add vissza ezt a sort.

```sather
DANCE_FORMATION::opening_row
-- => an array holding "Mia", "Ana" and "Ben", in that order
```

Ez a rutin nem vár argumentumot.

## 5. Számold meg a lépéseket

Minden táncosnak megadott számú lépést kell megtennie.
Add össze őket.

```sather
DANCE_FORMATION::total_steps(|8, 16, 8|)
-- => 32
```

Egy üres sor nulla lépést jelent.
