# 概要

MoonScriptの**リスト内包表記**（`[...]`）は、ループとフィルタから1始まりの配列を作るための宣言的な構文です。

## 構文と形式

リスト内包表記はどれも、1つ以上の`for`節の繰り返しごとに出力式を評価し、その結果を新しい配列にまとめます。

- **配列の繰り返し**: `[expr for item in *seq]`（`*seq[2, 4]`のようなスライスした範囲も含みます）。
- **数値の範囲**: `[expr for i = start, stop]`、または`[expr for i = start, stop, step]`（`stop`も含み、`step`の既定値は`1`です）。
- **フィルタリング**: `[expr for item in *seq when condition]`は、`condition`が`false`または`nil`になる繰り返しを飛ばします。

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

角括弧（`[]`）があるからこそ、リスト内包表記になります。
角括弧がないと、文のあとに続く`for`節は1行のループになり、テーブルは作りません。

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## 複数の`for`を使った内包表記と`when`の位置

1つの`[...]`の中に、`for`節をいくつでもつなげられます。
節は外側のループから内側のループへと左から右の順に実行され、どの`for`節にも独自の`when`ガードを付けられます。

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

複数の`for`を使った内包表記は、配列の配列を平坦化したり（`[item for inner in *outer for item in *inner]`）、複数の配列からすべての組み合わせを作ったりするときにとても便利です。

## 内包表記はLuaにどうコンパイルされるか

MoonScriptは、リスト内包表記を、Luaの`do ... end`スコープブロックの中にあるローカルの`_accum_0`テーブルと`_len_0`カウンターにコンパイルします。これにより、繰り返しごとに`table.insert`を呼ぶオーバーヘッドを避けられます。

```lua
-- doubled = [n * 2 for n in *nums]
local doubled
do
  local _accum_0 = { }
  local _len_0 = 1
  for _index_0 = 1, #nums do
    local n = nums[_index_0]
    _accum_0[_len_0] = n * 2
    _len_0 = _len_0 + 1
  end
  doubled = _accum_0
end
```

`when`ガードで飛ばされない繰り返しで出力式が`nil`と評価されると、`_len_0`はそれでも増え、配列に`nil`の穴ができてしまいます。
不要な要素は`nil`を返すのではなく、必ず`when`で除外しましょう。

## トラックのスタイル規約

トラックの規約では、変換やフィルタが内包表記にきれいに収まる場合は、空の`{}`に`table.insert`を呼ぶ命令的な`for`ループよりも、リスト内包表記を優先します。
複数行の`for`ループは、内包表記にするとかえって読みにくくなるような、状態を扱う複雑な処理に取っておきましょう。
