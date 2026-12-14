# 說明

在這個練習中，你會用 MoonScript 的鍵值表，為一款街機遊戲實作高分榜。

## 1. 建立新的高分榜

定義不帶引數的 `create_score_board` 函式，回傳一個只有一筆項目的新表，把 `"The Best Ever"` 對應到 `1000000`。

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. 將玩家加入高分榜

定義 `add_player(score_board, player, score)`，把 `score_board` 中的 `player` 設為 `score`，並回傳 `score_board`。

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. 從高分榜移除玩家

定義 `remove_player(score_board, player)`，從 `score_board` 移除 `player`，並回傳 `score_board`。
如果 `player` 不在榜上，就讓 `score_board` 保持不變。

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. 增加玩家的分數

定義 `update_score(score_board, player, points)`，把 `points` 加到 `player` 目前的分數上（如果 `player` 還不在榜上，就以 `0` 為預設值），並回傳 `score_board`。

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. 檢查高分榜是否為空

定義 `is_board_empty(score_board)`，如果 `score_board` 沒有任何項目就回傳 `true`，否則回傳 `false`。

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. 建立玩家紀錄

定義 `make_player_record(player, score)`，回傳一個表，其中 `player` 和 `score` 兩個鍵分別設為傳入的引數。

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
