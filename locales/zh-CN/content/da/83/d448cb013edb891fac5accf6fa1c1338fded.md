# 说明

在本练习中，你要用 MoonScript 的键值表来实现一个街机游戏的最高分排行榜。

## 1. 创建新的最高分排行榜

定义 `create_score_board`，它不接受任何参数，返回一个新表，表中只有一个条目，把 `"The Best Ever"` 映射到 `1000000`。

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. 向最高分排行榜添加玩家

定义 `add_player(score_board, player, score)`，它在 `score_board` 中把 `player` 设为 `score`，并返回 `score_board`。

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. 从排行榜中移除玩家

定义 `remove_player(score_board, player)`，它从 `score_board` 中移除 `player`，并返回 `score_board`。
如果 `player` 不在榜上，就让 `score_board` 保持不变。

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. 增加玩家的分数

定义 `update_score(score_board, player, points)`，它把 `points` 加到 `player` 当前的分数上（如果 `player` 还不在榜上，当前分数默认为 `0`），并返回 `score_board`。

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. 检查排行榜是否为空

定义 `is_board_empty(score_board)`，如果 `score_board` 中没有任何条目就返回 `true`，否则返回 `false`。

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. 创建玩家记录

定义 `make_player_record(player, score)`，它返回一个表，表中的 `player` 和 `score` 两个键分别设为传入的对应参数。

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
