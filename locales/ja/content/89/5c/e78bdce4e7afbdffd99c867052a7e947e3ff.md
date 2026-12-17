# はじめに

## 連想配列

連想配列では、インデックスに数値ではなく文字列を使います。
[配列][arrays]の概念で説明したことはすべて連想配列にも当てはまりますが、いくつか小さな違いがあります。
一般に、用語としては「インデックス」ではなく「キー」を使います。連想配列はキーを値に対応付けるものだからです。

### 連想配列の宣言

配列とは違い、連想配列は**必ず**宣言する必要があります。
`declare`の`-A`オプションを使います（関数の中では`local`）。

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### 連想配列の初期化

キーと値のペアは、括弧で囲んだリストの中に指定します。

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

次のように出力されます。

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
連想配列には**順序がない**ことに注意してください。
~~~~

宣言と初期化は1行で行うこともできます。

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

最近のBashでは、初期化に`(key value key value ...)`のリストを使えます。

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
この`(key value ...)`の構文は、複合代入の中で語を区切る必要があるため、別の配列を直接展開するやり方はBash 5.3以降で**期待どおりに動きません**。

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Bashは`"${kv[@]}"`をキーと値が交互に並ぶものとして分割するのではなく、展開全体を値が空の1つのキーとして扱います（`kv`が空の場合は`bad array subscript`で失敗します）。
インデックス付き配列から連想配列に値を入れるには、そのインデックスを2つずつたどるループを書き、ペアごとに明示的に代入します。
~~~~

### 値へのアクセス

要素へのアクセスには、数値インデックスの配列と同じく`${mymap[$key]}`という構文を使います。

連想配列のキーは、算術式の文脈では評価されません。
通常のパラメータ展開の構文（`$`）が必要です。

### キーの存在を確認する

[数値インデックスの配列][arrays]と同様に、`-v`のテストを使います。

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

これで、キーが存在しない場合と、値が空文字列のキーとを区別できます。

### 連想配列への代入

代入には、数値インデックスの配列と同じ構文を使います。

```bash
mymap[$key]="$value"
```

### キーの削除

[配列][arrays]の概念で見たように、`unset`コマンドを使います。

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
シングルクォートを使うと、_シェル_が`$key`を展開するのを防げるので、`unset`は文字どおりの`mymap[$key]`を受け取ります。
`unset`コマンド自体は、削除する要素を判断するときに`$key`を展開します。
そのおかげで、空白やグロブ文字を含むキーも壊れずに済みます。
~~~~

### キーの数を数える

キーと値のペアの数は、配列の長さと同じ構文で得られます。

```bash
echo "${#mymap[@]}"
```

### 繰り返し

`for value in "${mymap[@]}"`のループで繰り返し処理ができます。
ただ、ふつうは値と一緒にキーもほしいところです。

[配列][arrays]の概念で見た`"${!mymap[@]}"`の構文を使います。

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

次のように出力されます。

```
second -> bar
first -> foo
third -> baz
```

キーに順序はないことを覚えておいてください。

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
