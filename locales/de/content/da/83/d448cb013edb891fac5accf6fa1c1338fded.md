# Anleitung

In dieser Übung implementierst du eine Bestenliste für ein Arcade-Spiel mit Schlüssel-Wert-Tabellen in MoonScript.

## 1. Erstelle eine neue Bestenliste

Definiere `create_score_board` ohne Argumente, das eine neue Tabelle mit genau einem Eintrag zurückgibt, der `"The Best Ever"` auf `1000000` abbildet.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Füge Spieler zu einer Bestenliste hinzu

Definiere `add_player(score_board, player, score)`, das `player` in `score_board` auf `score` setzt und `score_board` zurückgibt.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Entferne Spieler aus einer Bestenliste

Definiere `remove_player(score_board, player)`, das `player` aus `score_board` entfernt und `score_board` zurückgibt.
Wenn `player` nicht auf der Bestenliste steht, lass `score_board` unverändert.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Erhöhe die Punktzahl eines Spielers

Definiere `update_score(score_board, player, points)`, das `points` zur aktuellen Punktzahl von `player` addiert (standardmäßig `0`, wenn `player` noch nicht auf der Bestenliste steht) und `score_board` zurückgibt.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Prüfe, ob eine Bestenliste leer ist

Definiere `is_board_empty(score_board)`, das `true` zurückgibt, wenn `score_board` keine Einträge hat, und andernfalls `false`.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Erstelle einen Spielerdatensatz

Definiere `make_player_record(player, score)`, das eine Tabelle zurückgibt, in der die Schlüssel `player` und `score` auf die übergebenen Argumente gesetzt sind.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
