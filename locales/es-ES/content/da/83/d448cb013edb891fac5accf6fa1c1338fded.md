# Instrucciones

En este ejercicio vas a implementar una tabla de puntuaciones para un juego de arcade usando tablas de clave-valor de MoonScript.

## 1. Crea una nueva tabla de puntuaciones

Define `create_score_board` sin argumentos, que devuelve una nueva tabla con una única entrada que asigna `"The Best Ever"` a `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Añade jugadores a una tabla de puntuaciones

Define `add_player(score_board, player, score)` que asigna `score` a `player` en `score_board` y devuelve `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Elimina jugadores de una tabla de puntuaciones

Define `remove_player(score_board, player)` que elimina `player` de `score_board` y devuelve `score_board`.
Si `player` no está en la tabla, deja `score_board` sin cambios.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Aumenta la puntuación de un jugador

Define `update_score(score_board, player, points)` que suma `points` a la puntuación actual de `player` (que será `0` por defecto si `player` todavía no está en la tabla) y devuelve `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Comprueba si una tabla de puntuaciones está vacía

Define `is_board_empty(score_board)` que devuelve `true` si `score_board` no tiene entradas, y `false` en caso contrario.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Crea un registro de jugador

Define `make_player_record(player, score)` que devuelve una tabla con las claves `player` y `score` establecidas a los argumentos dados.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
