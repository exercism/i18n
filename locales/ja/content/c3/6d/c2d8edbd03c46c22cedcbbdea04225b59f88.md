# ラムダと`apply`

Tclでは、短い変換や比較の処理のために、名前付きの`proc`を必ず定義する必要はありません。無名関数（**ラムダ**）をリストとして表し、`apply`で呼び出すことができます。

## ラムダの定義と呼び出し（`apply`）

ラムダは2要素のリスト`{argList body}`で、`apply lambda ?arg ...?`を使うと、与えた引数でそれを実行します。

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

`proc`と同じように、`argList`では複数の仮引数、デフォルト値（`{x {step 1}}`）、可変長の`args`を扱えます。

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## `lmap`・`lfilter`・`lsort -command`でラムダを使う

ラムダは単なるリストの値なので、変数に保存したり、プロシージャに渡したり、`lmap`や`lfilter`の中で適用したりできます。

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

リストを独自の順序で並べ替えるには、`lsort`に`-command cmdPrefix`オプションを渡します。**コマンドプレフィックス**とは、コマンド（およびその前に付く引数）のことで、`lsort`は比較する2つの要素を追加の引数としてこれに付け加えます。比較用のコマンドは、1つ目の要素が2つ目より前に来るなら負の整数、等しければ`0`、後に来るなら正の整数を返す必要があります。

ラムダで並べ替えるには、コマンドプレフィックスとして`[list apply $cmp]`を渡します。

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

`[list apply $byScoreDesc]`が、文字列の展開を使わずに2要素のコマンドプレフィックスを安全に組み立てている点に注目してください。
