# 簡介

## 關聯式陣列

關聯式陣列使用字串作為索引，而不是數字。
[陣列][arrays]概念中所描述的一切都適用於關聯式陣列，只是有幾個小差異。
一般來說，我們用「鍵」而不是「索引」這個說法：關聯式陣列將鍵對應到值。

### 宣告關聯式陣列

和陣列不同，關聯式陣列**必須**先宣告。
使用`-A`選項搭配`declare`（或在函式內使用`local`）：

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### 初始化關聯式陣列

鍵值對寫在括號裡：

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

輸出結果為：

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
請注意，關聯式陣列是**無序**的。
~~~~

宣告和初始化可以寫在同一行。

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

在較新的 Bash 版本中，初始化也可以使用`(key value key value ...)`這種寫法。

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
這種`(key value ...)`語法要求複合指定中的每個詞各自獨立，所以在 Bash 5.3+ 中直接展開另一個陣列**不會**如預期運作：

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Bash 不會把`"${kv[@]}"`拆成交替的鍵與值，而是把整個展開結果當成單一個鍵，其值為空（如果`kv`是空的，還會以`bad array subscript`失敗）。
如果想從索引式陣列填入關聯式陣列，就一次處理兩個索引，並逐一明確指定每一對鍵值。
~~~~

### 存取值

存取元素的方式和以數字索引的陣列相同：`${mymap[$key]}`。

關聯式陣列的鍵不會在算術環境中求值。
必須使用一般的參數展開語法（也就是`$`）。

### 檢查鍵是否存在

使用`-v`測試，做法類似[以數字索引的陣列][arrays]：

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

這樣就能區分「鍵不存在」和「鍵存在但值為空字串」這兩種情況。

### 指定關聯式陣列的值

指定值的語法和以數字索引的陣列相同：

```bash
mymap[$key]="$value"
```

### 移除鍵

使用`unset`指令，就像你在[陣列][arrays]概念中看過的一樣。

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
單引號會阻止 _shell_ 展開`$key`，所以`unset`收到的是字面上的文字`mymap[$key]`。
接著`unset`指令自己在判斷要移除哪個元素時，才會展開`$key`。
這樣一來，含有空格或 glob 字元的鍵也能保持完整。
~~~~

### 計算鍵的數量

鍵值對的數量可以用和取得陣列長度相同的語法取得：

```bash
echo "${#mymap[@]}"
```

### 疊代

你可以用`for value in "${mymap[@]}"`迴圈來疊代。
不過，通常你還會想同時取得鍵和值。

使用我們在[陣列][arrays]概念中看過的`"${!mymap[@]}"`語法。

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

輸出結果為

```
second -> bar
first -> foo
third -> baz
```

請記得，這些鍵沒有固定的順序。

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
