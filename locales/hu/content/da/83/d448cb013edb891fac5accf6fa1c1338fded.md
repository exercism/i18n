# Utasítások

Ebben a feladatban egy árkádjáték csúcseredmény-tábláját készíted el MoonScript kulcs-érték táblák segítségével.

## 1. Hozz létre egy új csúcseredmény-táblát

Definiáld a `create_score_board` függvényt, amely nem vár argumentumot, és egy új táblát ad vissza egyetlen bejegyzéssel, amely a `"The Best Ever"` kulcshoz `1000000`-t rendel.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Adj játékosokat egy csúcseredmény-táblához

Definiáld az `add_player(score_board, player, score)` függvényt, amely a `score_board`-ban a `player` kulcshoz hozzárendeli a `score`-t, majd visszaadja a `score_board`-ot.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Távolíts el játékosokat egy csúcseredmény-tábláról

Definiáld a `remove_player(score_board, player)` függvényt, amely eltávolítja a `player`-t a `score_board`-ból, és visszaadja a `score_board`-ot.
Ha a `player` nincs a táblán, hagyd a `score_board`-ot változatlanul.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Növeld egy játékos pontszámát

Definiáld az `update_score(score_board, player, points)` függvényt, amely hozzáadja a `points`-ot a `player` aktuális pontszámához (ha a `player` még nincs a táblán, akkor `0`-hoz), és visszaadja a `score_board`-ot.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Ellenőrizd, hogy üres-e egy csúcseredmény-tábla

Definiáld az `is_board_empty(score_board)` függvényt, amely `true`-t ad vissza, ha a `score_board`-nak nincs bejegyzése, egyébként pedig `false`-t.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Készíts egy játékosrekordot

Definiáld a `make_player_record(player, score)` függvényt, amely egy olyan táblát ad vissza, amelyben a `player` és a `score` kulcsok a megadott argumentumokra vannak állítva.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
