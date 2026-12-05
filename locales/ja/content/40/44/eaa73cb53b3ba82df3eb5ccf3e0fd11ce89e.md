# 配列

Tclの配列は、変数のレベルで実装された連想ハッシュテーブル（文字列のキーから値への対応）です。各要素`arr(key)`は独立した変数のように振る舞うので、`set`、`append`、`lappend`、`incr`、`unset`を直接使えます。

## 配列の構文とキーの置換

`$arr(key)`や`set arr(key) value`の中では、Tclは`key`に対して変数置換とコマンド置換を行いますが、単語分割は行いません。

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

括弧の中でキーをクォートするのは避けましょう（`$qty("red apple")`は、名前に二重引用符そのものが含まれるキーを探してしまいます！）。配列の要素のすぐ後ろに文字や数字を続けて展開したい場合は、参照全体を波括弧で囲みます：`${qty(red apple)}kg`。

## `array`の主なサブコマンド

- `array set arrName list`：偶数個の要素からなるキーと値のリストで`arrName`を埋めます。`array set arrName {}`を呼ぶと、`arrName`がまだ存在しない場合は空の配列が作成されます。
- `array get arrName ?pattern?`：一致する要素を、平坦なキーと値のリストとして取り出します（順序は不定です）。
- `array names arrName ?mode? ?pattern?`：一致するキーを返します（`-exact`、`-glob`、`-regexp`のいずれかで、デフォルトは`-glob`です）。
- `array size arrName`：要素の数を返します（`arrName`が存在しない場合は`0`です）。
- `array exists arrName`：`arrName`が配列なら`1`、スカラーであるか存在しなければ`0`を返します。
- `array unset arrName ?pattern?`：一致する要素を削除します。`pattern`を省略すると、配列変数全体を削除します。
- `array default set arrName value`（Tcl 9 / 8.7）：存在しないキーを`$arrName(missing)`で読んだときに返されるデフォルト値を設定します。

## `parray`とグローバル配列`env`を使ったデバッグ

`parray arrName ?pattern?`は、`arrName`の一致する要素をキーでソートして標準出力に表示します。`tclsh`での対話的なデバッグ中に便利です。

Tclでは、組み込みのグローバル配列`env`を通じてプロセスの環境変数にアクセスできます。

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

`env(VAR)`を変更すると、Tclから起動される子プロセスが引き継ぐ環境が更新されます。

## 配列の受け渡しと、`array`と`dict`の使い分け

配列は値ではないので、`return $myArray`と書いたり、`$myArray`をプロシージャの引数として渡したりすることはできません。代わりに、次のいずれかを行います。

1. `array get`と`array set`を使って、配列とリストや`dict`の間で変換する
2. 配列の**名前**を渡し、呼び出し先で`upvar`を使ってリンクする

現代のTcl（8.5以降と9.x）では、プロシージャ間を値で受け渡される構造化データや、入れ子が必要なデータには`dict`を優先し、ローカルで変更可能なテーブル、`env`、変数に裏打ちされたバインディング（`-textvariable`や`vwait`など）には`array`を使います。
