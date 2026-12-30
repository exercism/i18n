# はじめに

## パラメータ展開

_パラメータ展開_とは、bashが`$name`を値に置き換えるときに起こることです。
波括弧を使って`${name...}`と書くと、値を取り出すときにその値を変更することもできます。

ファイル名を保持する変数があるとします。たとえば`/home/alice/report.txt`で、必要なのはベース名の`report.txt`だけです。
`.txt`を`.bak`に置き換えてバックアップを作りたいかもしれません。
スクリプトに引数が渡されなかったときにデフォルト値を使いたいこともあるでしょう。
文字列を変更するために別のプログラムを使うこともできますが、bashはパラメータ展開の一部としてこれらをすべて自分で行えます。

これらのいくつかは、[変数][variables]のセクションで見たことがあるかもしれません。

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

ほとんどのパラメータ展開は、変数自体を変更しません。
展開が返す結果にだけ影響します。
結果を保持するには、変数に代入します。

これらの形式のほとんどは、`${1%.txt}`のような位置パラメータにも使えます。

### 長さ

`${#name}`は値の文字数です。
これは引数の数である`$#`とは異なります。

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
何を1文字と数えるかは、システムの言語設定である_ロケール_によって異なります。
UTF-8のロケールでは、`é`は1文字です。
`C`ロケールでは、bashはバイト数を数え、`é`は2バイトになります。

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

国旗の絵文字のように1文字に見える記号でも、実際には複数の文字が結合したものであり、それぞれが数えられます。
部分文字列展開も同じように数えます。
~~~~

### 部分文字列

`${name:offset:length}`は、`name`に格納された値から、位置`offset`を起点として`length`文字を取り出します。
最初の文字の位置は0です。
長さを省略すると、末尾までのすべてを取得できます。

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

負のオフセットは値の末尾から数えます。
オフセットが正でも負でも、値の範囲を超えると結果は空になります。
マイナス記号の前にスペースを入れてください。`:-`は別の意味を持つからです。これについては後ほど説明します。

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### 接頭辞や接尾辞を取り除く

これらの展開は、値の一端からパターンに一致するテキストを取り除きます。
パターンには、[ファイル名展開][glob]で見たものや[条件分岐][conditionals]で使ったものと同じグロブパターン（`*`、`?`、`[...]`）を使います。
ここではファイル名ではなく、値に対して一致を調べます。

| 展開               | 取り除くもの                   |
| ------------------ | ------------------------------ |
| `${name#pattern}`  | 先頭の最短一致                 |
| `${name##pattern}` | 先頭の最長一致                 |
| `${name%pattern}`  | 末尾の最短一致                 |
| `${name%%pattern}` | 末尾の最長一致                 |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

覚え方としては、米国配列のキーボードでは`#`が`%`の左側にあり、`#`は値の左端に働きます。
記号を2つ重ねると、より多くを取り除きます。

パターンは値の先頭（または末尾）にぴったり一致する必要があります。
一致しなければ、何も取り除かれません。

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

これらを使うと、パスからディレクトリや拡張子を取り出せます。

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

値に`/`がない場合や`.`がない場合、パターンは一致せず、値全体がそのまま返ります。

よくある使い方は、区切り文字で値を分割することです。

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

代入の右側では引用符は必要ありません。bashはそこで値を単語に分割しないからです。
値に`=`がなければ何も取り除かれず、`key`と`value`の両方に文字列全体が入ります。

### 検索と置換

`${name/pattern/replacement}`はパターンの最初の一致を置き換えます。
`${name//pattern/replacement}`はすべての一致を置き換えます。
検索と置換は_貪欲_で、各一致は可能な限り長くなります。

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

置換文字列を省略すると、一致した部分は取り除かれます。

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

パターンの先頭に`#`を付けると値の先頭だけに一致し、`%`を付けると末尾だけに一致します。

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

`/`に一致させるには、その前にバックスラッシュを付けます。
バックスラッシュを付けると、`*`や`?`も文字どおりに一致します。
検索と置換では、パターンの先頭にある文字どおりの`#`や`%`に一致させるために`\#`や`\%`と書きます。

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
bash 5.2以降では、展開全体が二重引用符で囲まれていても、置換部分の`&`は一致したテキストを表します。

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

文字どおりの`&`を得るには、その前にバックスラッシュを付けます。
この注のアドバイスと例はbash 5.2以降向けです。古いバージョンでは、結果にバックスラッシュや引用符が残ることがあります。

これは変数から来る`&`にも当てはまります。
その変数の値をそのまま使うには、変数を引用符で囲みます。

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### 引用符とパターン

通常の変数と同じように、展開全体を二重引用符で囲みます。
内側のパターンは引き続きパターンとして機能します。

パターンが変数から来る場合、その変数の値にある`*`、`?`、`[...]`はワイルドカードとして働きます。
その値を文字どおりに一致させるには、変数を引用符で囲みます。
この例では、引用符なしの`***`があらゆるテキストに一致するため、行全体が取り除かれます。

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### デフォルト値

これらの展開は、値を持っていない可能性がある変数を扱います。
変数に一度も値が与えられていなければ_未設定_、値が空文字列であれば_空_です。後者は`name=""`のように書きます。

| 展開               | `name`が未設定または空の場合                   |
| ------------------ | ---------------------------------------------- |
| `${name:-word}`    | `word`に展開される                             |
| `${name:=word}`    | `name`に`word`を代入し、その値に展開される     |
| `${name:?message}` | `message`をエラーとして出力し、スクリプトを停止する |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=`は位置パラメータに代入できないので、位置パラメータには`:-`を使います。

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

`:?`を使うと、値が欠けているスクリプトはエラーで停止します。

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

メッセージの直前にある`1`はパラメータ名です。
スクリプト名と行番号は、使用するスクリプトによって変わります。

`${name:+word}`という形もあり、こちらは逆に働きます。`name`に値がある場合にだけ`word`に展開されます。

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

これらはコロンを付けずに、`${name-word}`、`${name=word}`、`${name?message}`、`${name+word}`と書くこともできます。
その場合、空の値も値として扱われ、未設定の変数だけが値なしとして扱われます。

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### 大文字・小文字の変換

`^^`は値を大文字に変換し、`,,`は小文字に変換します。
`^`や`,`を1つだけ使うと、最初の文字だけが変わります。

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

大文字・小文字の変換にはbash 4.0以降が必要です。
macOSに付属するbashはそれより古いです。

### 一度に1つの展開

ある形式の結果に別の形式を適用することはできません。`${${path##*/}%.*}`のような書き方はエラーになります。
値に2つの処理を行うには、2つの手順に分けます。

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

bashのマニュアルでは、これらやその他の展開について[シェルのパラメータ展開][param-exp]で説明しています。

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
