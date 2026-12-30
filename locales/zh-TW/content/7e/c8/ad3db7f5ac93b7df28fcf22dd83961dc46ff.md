# 簡介

## 參數展開

_參數展開_就是 bash 把`$name`替換成某個值時所發生的事。
若寫成帶大括號的形式`${name...}`，它還能在輸出值的過程中改變這個值。

想像你有一個變數，裡面存放著檔名，例如`/home/alice/report.txt`，而你只想要檔名的基底部分`report.txt`。
或者你想把`.txt`換成`.bak`來做備份。
也可能你想在指令碼沒有收到任何引數時使用預設值。
你可以另外找一個程式來修改字串，但 bash 自己就能把這些事都做完，這都是參數展開的一部分。

其中有些你可能在[變數][variables]一節中看過。

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

大多數的參數展開不會動到變數本身。
它們只會影響展開後產生的結果。
如果想保留結果，就把它指定給一個變數。

這些形式大多也能用在位置參數上，例如`${1%.txt}`。

### 長度

`${#name}`是值中的字元數。
這和`$#`不同，後者是引數的數量。

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
什麼算作一個字元，取決於你的_地區設定_，也就是系統的語言設定。
在 UTF-8 地區設定中，`é`是一個字元。
在`C`地區設定中，bash 會計算位元組，而`é`會佔用兩個位元組。

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

有些看起來像單一字元的符號，例如國旗表情符號，其實是由好幾個字元組合而成，而且每一個都會被計算。
子字串展開也是用同樣的方式計算。
~~~~

### 子字串

`${name:offset:length}`會從存放在`name`中的值取出`length`個字元，從位置`offset`開始。
第一個字元的位置是 0。
如果沒有指定長度，就會取得從該位置到結尾的所有內容。

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

負的偏移量會從值的結尾往回計算。
不論偏移量是正還是負，只要超出值的範圍，結果就會是空的。
在減號前加一個空格，因為`:-`代表別的意思，我們會在下面看到。

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### 移除前綴或後綴

這些展開會從值的其中一端移除符合模式的文字。
這些模式就是你在[檔名展開][glob]中見過、並在[條件判斷][conditionals]中使用過的 glob 模式：`*`、`?`和`[...]`。
在這裡，它們符合的是值，而不是檔名。

| 展開形式           | 移除的內容                         |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | 開頭最短的符合內容 |
| `${name##pattern}` | 開頭最長的符合內容  |
| `${name%pattern}`  | 結尾最短的符合內容   |
| `${name%%pattern}` | 結尾最長的符合內容    |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

要記住哪個是哪個：在美國鍵盤上，`#`位於`%`的左邊，而`#`處理的是值的左端。
符號重複兩次會移除更多內容。

模式必須正好符合值的開頭（或正好符合結尾）。
如果不符合，就不會移除任何內容。

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

你可以用這些形式從路徑取得目錄或副檔名。

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

如果值中沒有`/`，或沒有`.`，模式就不會符合，你會拿回整個值。

常見的用法是在分隔符號處將值拆開。

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

在賦值的右邊不需要加引號：bash 不會在那裡把值拆成多個字詞。
如果值中沒有`=`，就不會移除任何內容，而`key`和`value`都會取得整個字串。

### 搜尋與取代

`${name/pattern/replacement}`會取代模式的第一個符合內容。
`${name//pattern/replacement}`會取代每一個符合內容。
搜尋與取代是_貪婪的_：每一個符合的內容都會盡可能地長。

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

如果沒有提供取代內容，符合的內容就會被移除。

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

在模式開頭加上`#`，就只會符合值的開頭；加上`%`，就只會符合值的結尾。

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

要符合`/`，就在它前面加上反斜線。
反斜線也能讓`*`或`?`以字面符合。
在搜尋與取代中，寫`\#`或`\%`來符合模式開頭的字面`#`或`%`。

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
在 bash 5.2 及較新版本中，取代內容裡的`&`代表符合的文字，即使整個展開被包在雙引號裡也一樣。

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

如果想要一般的`&`，就在它前面加上反斜線。
這則說明中的建議和範例適用於 bash 5.2 及較新版本：較舊的版本可能會在結果中保留反斜線或引號。

這也適用於來自變數的`&`。
把該變數加上引號，就能讓它的值原樣使用。

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### 引號與模式

就像處理一般變數一樣，在整個展開的外面加上雙引號。
裡面的模式仍然會以模式運作。

如果模式來自變數，變數值中的`*`、`?`和`[...]`會當作萬用字元。
把該變數加上引號，就能以字面符合它的值。
在這個範例中，沒有加引號的`***`會符合任何文字，所以整行都會被移除。

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### 預設值

這些展開用來處理可能沒有值的變數。
如果變數從未被指定值，它就是_未設定_；如果它的值是空字串，例如`name=""`，它就是_空的_。

| 展開形式           | 如果`name`未設定或為空                         |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | 展開成`word` |
| `${name:=word}`    | 將`word`指定給`name`，然後展開成該值 |
| `${name:?message}` | 將`message`當成錯誤訊息印出，並停止指令碼 |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=`不能指定給位置參數，所以這些情況要使用`:-`。

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

使用`:?`時，缺少值的指令碼會因錯誤而停止。

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

訊息前面那個`1`是參數的名稱。
指令碼名稱和行號會依你的指令碼而異。

還有`${name:+word}`，它的運作方式相反：只有在`name`有值時，才會展開成`word`。

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

這些形式都可以省略冒號：`${name-word}`、`${name=word}`、`${name?message}`和`${name+word}`。
在這種情況下，空的值也算是有值，只有未設定的變數才會被當成缺少值。

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### 改變大小寫

`^^`會把值轉成大寫，而`,,`會把它轉成小寫。
單一個`^`或`,`只會改變第一個字元。

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

改變大小寫需要 bash 4.0 或較新版本。
macOS 內建的 bash 版本較舊。

### 一次一個展開

你不能把其中一種形式套用到另一種形式的結果上：像`${${path##*/}%.*}`這樣的寫法會造成錯誤。
如果要對一個值做兩件事，請分成兩個步驟。

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

bash 手冊在[Shell 參數展開][param-exp]中說明了這些以及其他內容。

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
