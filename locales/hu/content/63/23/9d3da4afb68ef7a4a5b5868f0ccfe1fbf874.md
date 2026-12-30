# Utasítások

Elyse készen áll, hogy kártyajátékokat játsszon a barátaival.
Néhány segédműveletre van szüksége, amelyekkel formázhatja a kezében lévő kártyákat, szeleteket oszthat a pakliból, előnézetet készíthet bónuszkártyákról, kártyákat húzhat a kezébe, és egy stringet kártyákból álló kézzé bonthat.

Hat részfeladatod van, egy-egy minden művelethez.
Ne írj ki semmit a kért kimeneten kívül.

Ez a program _alparancs-felületet_ használ.
Az első argumentum nevezi meg az elvégzendő műveletet, a többi argumentum pedig annak a műveletnek a saját bemenete.
A `card_games.sh` kiinduló kódja már elintézi neked a `case` szerinti elágazást és az argumentumok kinyerését.

## 1. Egy kéz formázása elválasztott szövegként

Adott egy elválasztó szöveg és egy kártyalista: írd ki az összes kártyát egyetlen sorban, az elválasztó első karakterével összefűzve.
Ha a kéz üres, írj ki egy üres sort.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Kártyaszelet osztása a pakliból

Adott egy `offset` kezdőpozíció (0-tól számolva), egy `count` darabszám és a pakliban lévő kártyák listája: írj ki `count` kártyát az `offset`-től kezdve, szóközökkel elválasztva, egyetlen sorban.
Ha kevesebb mint `count` kártya maradt, írd ki az összes maradékot.
Ha a `count` értéke `0`, írj ki egy üres sort.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. A pakli maradékának elvétele

Adott egy `offset` kezdőpozíció (0-tól számolva) és a pakli kártyáinak listája: írd ki az összes kártyát az `offset`-től a pakli végéig, szóközökkel elválasztva, egyetlen sorban.
Ha az `offset` túlmutat a pakli végén, írj ki egy üres sort.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Bónuszkártya előnézete a kéz módosítása nélkül

Adott egy `bonus` kártya és a `hand` kártyáinak listája: egészítsd ki a `preview_with_bonus` függvényt úgy, hogy érték szerint kapja meg a bónuszkártyát és a `hand` elemeit, fűzze a bónuszkártyát a helyi másolatához, és írja ki az előnézeti kezet egyetlen sorban, szóközökkel elválasztva.
Ezután, visszatérve a `preview_bonus` ághoz, írd ki az eredeti `hand` kártyáit ugyanígy egy második sorban, hogy megerősítsd, nem módosult (ha a `hand` üres volt, a második sor üres).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Kártya húzása a kézbe helyben

Adott egy `new_card` és a `hand` kártyáinak listája: egészítsd ki a `draw_in_place` függvényt.
A `draw_in_place` a `hand` tömb **nevét** és a `new_card` értékét kapja meg.
Egy nameref segítségével fűzi a `new_card`-ot a hívó tömbjéhez.
Ezután a `draw_card` ág írja ki a frissített `hand` kártyáit egyetlen sorban, szóközökkel elválasztva.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Egy string felbontása kártyákból álló kézzé

Elyse barátja egyetlen stringként küldi el a kártyákból álló kezet.
Adott egy elválasztó karakter és az a string: bontsd fel a stringet egy `hand` tömbre, majd írd ki minden kártyát külön sorba.
Ha a string üres, írj ki egy üres sort.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
