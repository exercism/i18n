# Istruzioni

In questo esercizio implementerai un tabellone dei punteggi per un gioco arcade usando le tabelle chiave-valore di MoonScript.

## 1. Crea un nuovo tabellone dei punteggi

Definisci `create_score_board` che non prende argomenti e restituisce una nuova tabella con una sola voce che associa `"The Best Ever"` a `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Aggiungi giocatori a un tabellone dei punteggi

Definisci `add_player(score_board, player, score)` che imposta `player` a `score` in `score_board` e restituisce `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Rimuovi giocatori da un tabellone dei punteggi

Definisci `remove_player(score_board, player)` che rimuove `player` da `score_board` e restituisce `score_board`.
Se `player` non è presente nel tabellone, lascia `score_board` invariato.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Aumenta il punteggio di un giocatore

Definisci `update_score(score_board, player, points)` che aggiunge `points` al punteggio attuale di `player` (che vale `0` se `player` non è ancora nel tabellone) e restituisce `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Controlla se un tabellone dei punteggi è vuoto

Definisci `is_board_empty(score_board)` che restituisce `true` se `score_board` non ha voci, e `false` altrimenti.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Crea il record di un giocatore

Definisci `make_player_record(player, score)` che restituisce una tabella con le chiavi `player` e `score` impostate sui valori passati come argomenti.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
