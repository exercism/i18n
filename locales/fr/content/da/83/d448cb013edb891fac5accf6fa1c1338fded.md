# Instructions

Dans cet exercice, on implémente un tableau des meilleurs scores pour un jeu d'arcade, à l'aide des tables clé-valeur de MoonScript.

## 1. Créer un nouveau tableau des meilleurs scores

Définis `create_score_board`, qui ne prend aucun argument et renvoie une nouvelle table contenant une seule entrée, associant `"The Best Ever"` à `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Ajouter des joueurs à un tableau des meilleurs scores

Définis `add_player(score_board, player, score)`, qui affecte `score` à `player` dans `score_board` et renvoie `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Retirer des joueurs d'un tableau des scores

Définis `remove_player(score_board, player)`, qui retire `player` de `score_board` et renvoie `score_board`.
Si `player` n'est pas dans le tableau, laisse `score_board` inchangé.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Augmenter le score d'un joueur

Définis `update_score(score_board, player, points)`, qui ajoute `points` au score actuel de `player` (en partant de `0` si `player` n'est pas encore dans le tableau) et renvoie `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Vérifier si un tableau des scores est vide

Définis `is_board_empty(score_board)`, qui renvoie `true` si `score_board` ne contient aucune entrée, et `false` sinon.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Créer un enregistrement de joueur

Définis `make_player_record(player, score)`, qui renvoie une table dont les clés `player` et `score` prennent la valeur des arguments fournis.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
