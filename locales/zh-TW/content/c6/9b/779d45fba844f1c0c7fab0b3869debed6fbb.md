# 關於

`re`模組可以比對寫成文字的**剖析表達式文法**（PEGs）。它建立在 LPeg 函式庫之上，用`require 're'`載入。PEG 做得到 Lua 模式做不到的事：在多個選項之間擇一、重複群組、前瞻，以及比對巢狀結構。

## 函式

| 函式 | 結果 |
| --- | --- |
| `re.match subject, pattern, init` | 從`init`（預設為 1）開始比對的結果：擷取內容；若沒有擷取，則是比對結束後的位置 |
| `re.find subject, pattern, init` | 從`init`往後任何位置的第一個比對的起始與結束位置；不會回傳擷取 |
| `re.gsub subject, pattern, repl` | 每個比對都被取代後的目標字串 |
| `re.compile pattern, defs` | 可重複使用的模式物件 |

比對失敗時，`match`和`find`會回傳`nil`。
`match`是**錨定**的：它只會在起始位置嘗試比對。
模式不必消耗完整個目標字串，所以需要時請在結尾加上`!.`。

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

`re.gsub`的`repl`引數可以是字串、表或函式。
在字串中，`%1`代表第一個擷取，`%0`代表整個比對；模式沒有任何擷取時就用`%0`。
表會用第一個擷取（或整個比對）去查表，查到的結果是`nil`時就保持原樣。
和`string.gsub`不同，函式不能回傳`nil`或`false`，表裡也不能存`false`，否則`re.gsub`會拋出錯誤。
想保持原樣，就回傳比對到的內容本身。

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## 語法

模式各部分之間的空白會被忽略，`--`則開始一則註解。

| 模式 | 比對 |
| --- | --- |
| `'text'`, `"text"` | 字面文字；引號內沒有跳脫序列 |
| `[abc]`, `[a-z]`, `[^a-z]` | 集合內（或不在集合內）的字元 |
| `.` | 任何字元 |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | 字母、數字、字母或數字、空白、小寫、大寫、標點、十六進位數字、控制字元；大寫字母代表否定 |
| `%nl` | 換行 |
| `p q` | 序列 |
| `p / q` | 依序選擇 |
| `p?`, `p*`, `p+` | 可有可無、零次以上、一次以上 |
| `p^n`, `p^+n`, `p^-n` | 恰好`n`次、至少`n`次、至多`n`次 |
| `&p`, `!p` | 肯定述詞、否定述詞 |
| `(p)` | 分組 |
| `name`, `<name>` | 文法中的一條規則；兩種寫法意思相同 |

要比對引號字元，就用另一種引號把它包起來。

Lua 模式的一些習慣在這裡不管用：

- 括號只負責分組；要擷取請用`{ }`。
- `%`無法跳脫標點字元，即使在集合內也一樣。
- 沒有`$`或`-`這種重複語法；要表示目標字串的結尾，請用`!.`。
- `^`用來表示次數，在集合內則代表否定。

在集合裡，類別後面接字母、數字或`_`時會被讀成更長的名稱，所以`[%d_]`是錯誤的。
請把這些字元放在類別前面：`[_%d]`。

## PEG 的語意

Lua 模式在後面部分失敗時，可以吐回字元重新嘗試。
PEG 則無法回到已經成功的選擇或重複。

在`p / q`中，`p`一旦成功，就永遠不會再試`q`，即使後面失敗也一樣：

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

重複也是**佔有式**的：能拿多少就拿多少，一個字也不還。

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

用述詞來指定重複該在哪裡停下來，例如`(!'end' .)*`。

述詞只往前看，不消耗任何字元：`&p`只有在這裡比對得到`p`時才成功，`!p`則只有在比對不到`p`時才成功。

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

沒有忽略大小寫的選項。
請把兩種大小寫都寫出來，例如`[Oo][Kk]`，或者先把目標字串轉成小寫。

## 文法

文法就是一串規則`name <- pattern`。
比對從第一條規則開始。
規則可以遞迴，所以巢狀結構很容易描述：

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

規則在呼叫自己之前，必須先消耗掉一些東西。
像`sum <- sum '+' %d+`這樣的規則是**左遞迴**，`re`會拒絕它。
改用重複來寫：`sum <- %d+ ('+' %d+)*`。

`[[...]]`字串在第一個`]]`就結束，所以模式本身含有`]]`時，請改用`[=[...]=]`。

## 擷取

| 模式 | 產生 |
| --- | --- |
| `{p}` | `p`比對到的文字，後面接著它內部的擷取 |
| `{}` | 目前位置 |
| `{\| p \|}` | `p`中所有擷取組成的表 |
| `{:name: p :}` | `p`的擷取（若沒有擷取就是比對到的文字），以`name`為鍵存進外層的表 |
| `{~ p ~}` | `p`比對到的文字，其中每個擷取都換成它的值 |
| `=name` | 比對和`name`群組先前擷取到的相同文字 |
| `p -> 'text'` | 字串，其中的`%1`、`%2`……換成擷取 |
| `p -> number` | 只取編號為該數字的擷取 |
| `p -> {}` | 由擷取組成的表，等同`{\| p \|}` |
| `p -> name` | 函式`name`的回傳結果；`name`是表時則查表 |

### 具名擷取

具名群組會建立帶有鍵的表：

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### 取代

`{~ ~}`會複製比對到的文字，並取代其中被擷取的部分：

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### 反向參照

`=name`要求再出現同樣的文字。
下面例子中的`! =quote .`意思是「任何不是開頭引號的字元」：

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## 定義

`re.compile`的第二個引數是一張表，裡面放文法可以引用的值。
`re.match`不接受這個引數，所以要先用`compile`編譯。

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

`%`後面的名稱也是從這張表來的，所以你可以重複使用編譯好的模式：

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### 比對時擷取

`p => name`會在**比對過程中**呼叫函式，形式是`name(subject, position, ...)`。
`position`是緊接在`p`比對到的文字之後的位置，`...`則是它的擷取，沒有擷取時就是整個比對。
回傳`true`就接受這個比對，回傳`false`或`nil`則拒絕。
`p`的擷取不會被`match`回傳：

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### 累加

`p >> name`會由左而右合併擷取。
它必須接在一個先前的擷取後面，那個擷取就是起始值。
函式會收到目前累積的值和`p`的擷取，回傳的結果就成為新的值：

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## 什麼時候該用哪一個

要尋找或取代簡單的樣式，Lua 模式就夠了，而且不需要任何函式庫。
需要選擇、重複群組、前瞻或巢狀結構時，就用`re`。
想用 MoonScript 的值（而不是文字）來組出模式，請使用底層的 LPeg 函式庫。
