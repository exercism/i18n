# Instruções

Neste exercício vais implementar um quadro de melhores pontuações para um jogo de arcada, usando tabelas de chave-valor do MoonScript.

## 1. Cria um novo quadro de melhores pontuações

Define `create_score_board` sem argumentos, que devolve uma nova tabela com uma única entrada que associa `"The Best Ever"` a `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Adiciona jogadores a um quadro de melhores pontuações

Define `add_player(score_board, player, score)` que define `player` com `score` em `score_board` e devolve `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Remove jogadores de um quadro de pontuações

Define `remove_player(score_board, player)` que remove `player` de `score_board` e devolve `score_board`.
Se `player` não estiver no quadro, deixa `score_board` inalterado.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Aumenta a pontuação de um jogador

Define `update_score(score_board, player, points)` que soma `points` à pontuação atual de `player` (por omissão, `0`, se `player` ainda não estiver no quadro) e devolve `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Verifica se um quadro de pontuações está vazio

Define `is_board_empty(score_board)` que devolve `true` se `score_board` não tiver entradas e `false` caso contrário.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Cria um registo de jogador

Define `make_player_record(player, score)` que devolve uma tabela com as chaves `player` e `score` definidas com os argumentos indicados.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
