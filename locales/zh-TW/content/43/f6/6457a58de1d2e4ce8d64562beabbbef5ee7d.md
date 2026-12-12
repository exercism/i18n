# 關於

MoonScript 的**陣列推導式**（`[...]`）提供一種宣告式語法，讓你用迴圈和篩選條件建立從 1 開始的序列表。

## 語法與形式

每個陣列推導式會針對一個或多個`for`子句的每次疊代，計算一次輸出運算式，並把結果收集到新的序列中：

- **序列疊代**：`[expr for item in *seq]`（包含切片範圍，例如`*seq[2, 4]`）。
- **數字範圍**：`[expr for i = start, stop]` 或 `[expr for i = start, stop, step]`（包含`stop`，`step`預設為`1`）。
- **篩選**：`[expr for item in *seq when condition]` 會略過`condition`為`false`或`nil`的疊代。

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

方括號正是讓它成為推導式的關鍵。
少了方括號，接在敘述後面的`for`子句就只是一行迴圈，不會建立表。

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## 多個`for`推導式與`when`的位置

你可以在單一`[...]`中串接任意數量的`for`子句。
子句會從最外層迴圈到最內層迴圈由左至右執行，而且任何`for`子句都可以帶上自己的`when`防護條件：

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

多個`for`的推導式特別適合用來攤平由序列組成的序列（`[item for inner in *outer for item in *inner]`），或從多個序列建立所有組合。

## 推導式如何編譯成 Lua

MoonScript 會把陣列推導式編譯成區域的`_accum_0`表和`_len_0`計數器，並放進 Lua 的`do ... end`作用域區塊中，避免每次疊代都產生`table.insert`的額外負擔：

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

如果輸出運算式在某次疊代求值為`nil`，而沒有`when`防護條件略過該次疊代，`_len_0`仍會遞增，並在序列中留下`nil`空洞。
記得一律用`when`篩掉不要的元素，而不是回傳`nil`喔。

## 本課程的風格慣例

依照本課程的慣例，只要轉換或篩選能乾淨俐落地放進推導式，就優先使用陣列推導式，而不是對空的`{}`呼叫`table.insert`的命令式`for`迴圈。
多行的`for`迴圈請保留給複雜且有狀態的邏輯，因為在那些情況下，推導式會比較難讀。
