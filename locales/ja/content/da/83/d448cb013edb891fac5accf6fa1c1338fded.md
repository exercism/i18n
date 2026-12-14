# 説明

この演習では、MoonScriptのキーと値のテーブルを使って、アーケードゲームのハイスコアボードを実装します。

## 1. 新しいハイスコアボードを作成する

引数を取らず、`"The Best Ever"`を`1000000`に対応づけるエントリーを1つだけ持つ新しいテーブルを返す`create_score_board`を定義します。

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. ハイスコアボードにプレイヤーを追加する

`score_board`の中で`player`を`score`に設定し、`score_board`を返す`add_player(score_board, player, score)`を定義します。

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. スコアボードからプレイヤーを削除する

`score_board`から`player`を削除し、`score_board`を返す`remove_player(score_board, player)`を定義します。
`player`がボードにいない場合は、`score_board`を変更せずにそのままにします。

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. プレイヤーのスコアを増やす

`player`の現在のスコア（`player`がまだボードにいない場合は`0`とみなします）に`points`を加算し、`score_board`を返す`update_score(score_board, player, points)`を定義します。

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. スコアボードが空かどうかを確認する

`score_board`にエントリーがなければ`true`を、そうでなければ`false`を返す`is_board_empty(score_board)`を定義します。

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. プレイヤーの記録を作成する

`player`と`score`というキーに、与えられた引数を設定したテーブルを返す`make_player_record(player, score)`を定義します。

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
