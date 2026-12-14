# Instrucciones

En este ejercicio vas a implementar un tablero de puntajes máximos para un juego de arcade usando tablas de clave-valor de MoonScript.

## 1. Crea un nuevo tablero de puntajes

Define `create_score_board` sin argumentos, que devuelva una tabla nueva con una sola entrada que asigna `"The Best Ever"` a `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Agrega jugadores a un tablero de puntajes

Define `add_player(score_board, player, score)` que asigna `score` a `player` en `score_board` y devuelve `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Quita jugadores de un tablero de puntajes

Define `remove_player(score_board, player)` que quite `player` de `score_board` y devuelva `score_board`.
Si `player` no está en el tablero, deja `score_board` sin cambios.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Aumenta el puntaje de un jugador

Define `update_score(score_board, player, points)` que sume `points` al puntaje actual de `player` (usando `0` por defecto si `player` todavía no está en el tablero) y devuelva `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Verifica si un tablero de puntajes está vacío

Define `is_board_empty(score_board)` que devuelva `true` si `score_board` no tiene entradas, y `false` en caso contrario.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Crea un registro de jugador

Define `make_player_record(player, score)` que devuelva una tabla con las claves `player` y `score` asignadas a los argumentos dados.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
