# はじめに

## エラーハンドリング

Tclでは、エラーは特別な例外オブジェクトではありません。エラーは**リターンコード**であり、エラーメッセージとメタデータを伴います。
通常の結果（`return`または最後のコマンドが生成する値）に加えて、すべてのコマンドは内部的な整数のステータスコードも生成します。正常終了なら`0`（`ok`）、エラーが発生したときは`1`（`error`）です。
通常は結果の値だけが見えます。Tclが`0`（`ok`）を表に出さずに処理するからです。
ただし、コマンドがエラーコード（`1`）を生成すると、Tclは通常の実行を止め、`try`や`catch`のハンドラーがそれを捕捉するか、スクリプトが終了するまでコールスタックを巻き戻します。

### エラーを発生させる（`error`、`throw`、`return -code error`）

Tclでエラーを伝える主な方法は3つあります。

- `error message`は、指定したメッセージで一般的なエラーを発生させます。
- `throw typeWords message`は、構造化されたエラーコード（波括弧で囲んだ空白区切りの単語で、たとえば`{INPUT INVALID_PORT}`）と、人間が読める`message`を伴うエラーを発生させます。
- `return -code error -errorcode typeWords message`は、任意のメタデータを付けて、プロシージャから直接エラーを返します。

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

呼び出し元が特定のエラーカテゴリをプログラムで区別する必要があるときは、`throw`（または`return -code error -errorcode ...`）を使います。

### `try`による構造化されたエラーハンドリング

`try`コマンドは本体を評価し、`trap`、`on`、`finally`の各節に処理を振り分けます。

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}`は、`-errorcode`が`pattern`で始まるエラーに一致します（たとえば、`trap {INPUT}`は`{INPUT INVALID_PORT}`に一致します）。節は順番に確認されるため、より具体的なパターンを一般的なパターンより前に置きます。
- `on code {msgVar}`はリターンコード（`ok`、`error`、`return`、`break`、`continue`、または整数）で照合します。`on error`は、`-errorcode`に関係なくあらゆるエラーを捕捉します。
- `finally body`は、`try`（および一致したハンドラー）が終了したあとに、成功したかエラーを発生させたかに関係なく、必ず実行されます。

変数リスト`{msgVar}`は、メッセージが不要なら`{}`にできます。オプションの辞書も取得したい場合は`{msgVar optsVar}`にします（辞書については、学習パスの別の場所で説明します）。

### `catch`による手軽なエラー抑制

簡単なチェックでは、`catch`がスクリプトを評価し、数値のリターンコード（`ok`なら`0`、`error`なら`1`）を返します。また、スクリプトの結果（またはエラーメッセージ）を省略可能な変数に格納します。

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

複数分岐のエラーハンドリングや、確実な後片付けが必要な場合は、`catch`より`try`を優先します。
