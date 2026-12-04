# 配列の繰り返し

Tclでは、配列の繰り返しを汎用的で組み合わせ可能なパターンとして扱い、`foreach`、`lmap`、`lfilter`で共通に使えます。`lseq`による数値範囲の生成と合わせて、これらのコマンドを使えば、手動のインデックスカウンターや値を蓄積する変数を書き換えることなく、配列の作成・変換・絞り込み・走査ができます。

## 複数変数の`foreach`

一般的な形式では、`foreach`はループ本体の前に、変数名の配列と値の配列のペアを1つ以上受け取ります。

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

配列がまとまったレコードを順番に保持している場合（キーと値のペア、座標、一次元の表など）は、変数名を波括弧で囲んだ配列を`varlist1`として渡します。

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

配列の長さが変数の個数のちょうど倍数でない場合、最後の繰り返しで余った変数には`""`が設定されます。

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## 複数の配列を同時に扱う`foreach`

2つ以上の配列を同期してたどるには、本体の前に変数名の配列と値の配列の引数を交互に並べます。

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

ループは、最も長い配列が必要とする回数だけ繰り返されます。短い配列は、要素を使い切ると`""`を返します。1回の`foreach`呼び出しで、複数変数の展開と複数配列の繰り返しを組み合わせることもできます。

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## `lmap`で配列を変換する

`lmap`は`foreach`と同じ書式を使いますが、各繰り返しの本体の結果を含む新しい配列を返します。

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

`lmap`内で`continue`を使うと、その繰り返しでは要素の追加をスキップし、`break`を使うと、それまでに集めた要素を返しながらループを途中で抜けます。

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

空の配列を初期化して`foreach`内で`lappend`を呼び出すより、`lmap`を使いましょう。`lmap`は値ベースであり、入力の配列を変更しないことに注意してください。

## `lfilter`で配列を絞り込む（Tcl 9.1）

`lfilter`（Tcl 9.1で導入）は、同じループの書式を使います。

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

各繰り返しで`body`を評価し、スクリプトが真偽値の真を返す要素を残します。

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### `lfilter`の主な注意点

- **本体は`expr`式ではなくTclスクリプトです**：`{expr {$n > 3}}`と書きます。`{$n > 3}`ではありません。`{$n > 3}`のような式だけを書くと、置換された数値をコマンド名として実行しようとして失敗します。
- **複数変数・複数配列を使う場合の収集**：`lfilter`で複数の変数や複数の配列を使う場合、結果に集められるのは**最初の変数名の配列の最初の変数**の値だけです。

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue`と`break`**：`lmap`と同様に、`continue`は現在の要素をスキップし（結果には残しません）、`break`は繰り返しを途中で止めて、それまでに集めた要素を返します。

## `lseq`で数列を生成する（Tcl 9.0）

`lseq`（Tcl 9.0で導入）は、`for`ループを必要とせずに数値（整数または浮動小数点値）の配列を生成します。

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

`by`でステップを指定したり、`count`で要素数を固定したりすることもできます。

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### `lseq`のよくある落とし穴

- **方向とステップの符号**：`lseq 5 to 1`は自動的に`-1`ずつ進みますが、終了値から遠ざかる符号の`by`ステップを明示的に指定すると（たとえば`lseq 1 to 5 by -1`）、`lseq`は空の配列`{}`を返します。
- **`from`キーワードはありません**：`lseq`は最初の引数として直接`start`を受け取ります（`lseq 1 to 5`であり、`lseq from 1 to 5`ではありません）。
- **浮動小数点の丸め**：IEEE 754の浮動小数点演算全般と同様に、小数のステップでは小さな丸め誤差が蓄積することがあります。正確な小数値が必要な場合は、整数の`lseq`を`lmap`内でスケーリングするほうがよいでしょう。
