# 指示

この演習では、サービスのログ収集パイプラインで使う、診断ログの整形と重大度コードの解析のためのヘルパーを実装します。

## 1. ログ行を桁をそろえて整形する

`format_entry(code, level, message)`を実装します。この関数は、ログの1行を`[<code>] <LEVEL> <message>`の形式に整形します。

- `code`は整数で、先頭をゼロで埋めて少なくとも3桁に整形します（`%03d`）。
- `level`は文字列で、大文字に変換し、8文字の幅の中で左詰めにします。
- `message`は、スペース1つを挟んでそのまま後ろに続けます。

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. 16進数のステータスコードを整形する

`format_hex_code(code)`を実装します。整数`code`を、`"0x"`を先頭に付けた大文字の16進数文字列に、16進数の桁が少なくとも2桁になるように整形します。

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. レイテンシーの計測値を整形する

`format_latency(seconds)`を実装します。数値`seconds`を小数点以下2桁に整形し、末尾に`"s"`を付けます。

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. 指定した基数で重大度コードを解析する

`parse_severity(text, base)`を実装します。整数を表す文字列`text`を基数`base`（`2`から`36`まで）で解析し、解析した数値を返します（無効な場合は`nil`）。

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. ログメッセージを安全に出力できるよう引用符で囲む

`quote_message(message)`を実装します。`message`を、Luaの文字列リテラルとして安全に引用符で囲み、エスケープした形で返します。

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
