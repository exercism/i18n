# 布林值

在 Tcl 中，標準的布林結果會以整數`1`（真）和`0`（假）表示。
同時，Tcl 的指令與運算式接受一組豐富、不分大小寫的布林字串。
Tcl 會在第一次檢查後快取原生的布林內部表示法，讓後續重複求值保持快速。

## 布林詞彙與真假判斷

Tcl 在布林脈絡下會依所使用的指令，辨識兩類互相重疊的值：

| 類別 | 代表真的值 | 代表假的值 | 接受的指令 |
| --- | --- | --- | --- |
| 布林字面值 | `1`、`true`、`yes`、`on` | `0`、`false`、`no`、`off` | `expr`、`if`、`while`、`string is boolean` |
| 任意數字 | 任何非零的整數或浮點數（`42`、`-1`、`3.14`、`Inf`） | `0`、`0.0`、`-0.0` | `expr`、`if`、`while`（不含`string is boolean`） |

布林詞**不分大小寫**（`True`、`YES`、`oFf`），而且 Tcl 也接受布林詞的任何**無歧義前綴**（`t`、`tr`、`y`、`f`、`n`、`of`）：

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

單一字母`"o"`會被拒絕（`expected boolean value but got "o"`），因為它在`on`和`off`之間有歧義。
在你撰寫的程式碼中，為了清楚起見，請優先使用標準的`1`/`0`或完整的單字`true`/`false`；前綴比對主要是為了處理互動式輸入或設定檔輸入而存在。

~~~~exercism/note
為什麼 Tcl 會接受`yes`/`no`、`on`/`off`以及縮寫前綴作為布林值呢？
Tcl 在 1988 年誕生時，是一種嵌入工作站工具中的互動式指令語言，所以內建了`yes`/`no`和前綴捷徑（`y`、`n`、`t`、`f`），以節省在命令提示字元輸入的時間。
`on`和`off`則是在 1992 年早期 Tk 開發期間加入，用來對應 X11 資源檔（`.Xdefaults`）以及開關式的 widget 與通道選項。
~~~~

### `expr` 中的裸字

在`expr {...}`內，未加引號的單字通常會被當成語法錯誤拒絕（`invalid bareword`），只有兩種例外：可辨識的布林詞（包含其無歧義前綴）以及浮點數`Inf`/`NaN`。
因此`true`、`false`、`yes`、`no`、`on`和`off`可以直接以大括號運算式中的字面值出現：

```tcl
puts [expr {true && !off}]
# => 1
```

## `expr` 中的邏輯運算子與優先順序

`expr`提供三個邏輯運算子，以下依優先順序由高到低排列：

| 運算子 | 元數 | 優先順序 | 說明 |
| --- | --- | --- | --- |
| `!` | 一元前綴 | 最高 | 邏輯 NOT（運算元為假時得到`1`，為真時得到`0`） |
| `&&` | 二元中綴 | 中等 | 短路邏輯 AND |
| `\|\|` | 二元中綴 | 最低 | 短路邏輯 OR |

這三個運算子一律回傳`1`或`0`：

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### 短路求值

`&&`和`||`會先求值左運算元，只在需要時才求值右運算元：

- 在`a && b`中，如果`a`為假，`expr`會立刻回傳`0`，而不求值`b`。
- 在`a || b`中，如果`a`為真，`expr`會立刻回傳`1`，而不求值`b`。

短路讓你可以先擋住一個原本會因無效輸入而失敗的運算式：

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

因為`[string is boolean -strict $raw]`回傳`0`，`expr`就永遠不會嘗試把`$raw`解析成布林值。

### 用 `bool()` 將值正規化

單一運算元的`expr`會直接回傳它的運算元，不做轉換（`expr {"true"}`的求值結果是`"true"`，而`expr {42}`的求值結果是`42`）。
當一個程序需要從可能存放`"yes"`、`"false"`或非布林數字的變數回傳標準的`1`或`0`時，可以把它包進`bool()`（會解析為`::tcl::mathfunc::bool`），或用`!!`做兩次否定：

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### 邏輯運算子與位元運算子

別把邏輯運算子`&&`和`||`跟單一字元的位元運算子`&`和`|`搞混了：

- `&&`和`||`接受任何布林詞或數字、會短路，而且一律回傳`1`或`0`。
- `&`和`|`**只接受整數**（遇到`"true"`或`1.5`就會失敗），會**兩邊都**求值，並計算位元結果（即使`2`和`1`都是真值，`expr {2 & 1}`的結果仍是`0`！）。

## 用 `string is` 檢查布林字串

若要在不觸發例外的情況下驗證來路不明的文字，可以使用`string is`這一系列指令：

- `string is boolean ?-strict? string`：若`string`是有效的布林字面值就回傳`1`，否則回傳`0`。
- `string is true ?-strict? string`：若`string`是有效的真字面值（`1`、`true`、`yes`、`on`或無歧義前綴）就回傳`1`。
- `string is false ?-strict? string`：若`string`是有效的假字面值（`0`、`false`、`no`、`off`或無歧義前綴）就回傳`1`。

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

幾個要記住的重點行為：

- **驗證時一定要加上`-strict`**：以往`string is <class> ""`對空字串會回傳`1`，好讓互動式表單欄位在輸入過程中可以保持空白。
  加上`-strict`之後，空字串就會回傳`0`。
- **只認布林詞彙**：和`expr`與`bool()`不同，`string is boolean`會拒絕一般的整數和浮點數，例如`2`、`-1`、`0x1`或`0.0`。

## 常見陷阱

- **用`==`比較布林值**：絕對不要寫`expr {$flag == true}`或`expr {$flag == 1}`。
  在 Tcl 中，`==`只有在兩個運算元都是數字時才會做數值比較，否則會比較字串，所以`expr {"true" == 1}`和`expr {"yes" == "true"}`的求值結果都是`0`！
  請改用`expr {bool($flag)}`（取否定時用`expr {!$flag}`），並用`expr {bool($a) == bool($b)}`來比較兩個布林值在邏輯上是否等價。
- **以為單一引數的`expr {$flag}`會回傳`1`或`0`**：如果`$flag`是`"true"`，`expr {$flag}`就會回傳`"true"`。
  當需要`1`或`0`的回傳值時，請使用`expr {bool($flag)}`。
- **忘了在`string is boolean`加上`-strict`**：`[string is boolean ""]`的求值結果是`1`，而`expr {bool("")}`會引發錯誤。
  請一律寫成`string is boolean -strict $val`。
- **用`&`或`|`取代`&&`或`||`**：單一的`&`和`|`是整數位元運算子，既不短路，也不接受`"true"`這類詞。
