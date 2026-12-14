# Instruções

Neste exercício, você vai implementar um placar de recordes para um jogo de fliperama usando tabelas de chave-valor do MoonScript.

## 1. Criar um novo placar de recordes

Defina `create_score_board` sem argumentos, que retorna uma nova tabela com uma única entrada mapeando `"The Best Ever"` para `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Adicionar jogadores a um placar de recordes

Defina `add_player(score_board, player, score)`, que atribui `score` a `player` em `score_board` e retorna `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Remover jogadores de um placar de recordes

Defina `remove_player(score_board, player)`, que remove `player` de `score_board` e retorna `score_board`.
Se `player` não estiver no placar, deixe `score_board` inalterado.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Aumentar a pontuação de um jogador

Defina `update_score(score_board, player, points)`, que soma `points` à pontuação atual de `player` (usando `0` como padrão se `player` ainda não estiver no placar) e retorna `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Verificar se um placar de recordes está vazio

Defina `is_board_empty(score_board)`, que retorna `true` se `score_board` não tiver entradas, e `false` caso contrário.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Criar um registro de jogador

Defina `make_player_record(player, score)`, que retorna uma tabela com as chaves `player` e `score` definidas com os argumentos fornecidos.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
