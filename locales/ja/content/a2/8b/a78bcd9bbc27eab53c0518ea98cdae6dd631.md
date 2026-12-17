# 説明

この演習では、ログファイルの行を処理します。

ログの各行は、次の形式の文字列です：

```text
[<LEVEL>]: <MESSAGE>
```

ログレベルは3つあります：

- `INFO`
- `WARNING`
- `ERROR`

この演習の文字列はすべてASCII文字のみで構成され、空白文字はスペースのみです。

`log_levels.f90`には3つの関数がすでに宣言されていますが、どれも空の文字列を返します。
それぞれのプレースホルダーを、自分のコードに置き換えてください。
各関数は、ログ行を表す引数`line`を`character(len=*)`として1つ受け取り、必要な長さちょうどの文字列を返します。

## 1. ログ行からメッセージを取り出す

ログ行からメッセージを返す`message`関数を完成させてください：

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

メッセージの先頭と末尾にある空白は取り除きます：

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

メッセージ自体にコロンが含まれることもあります。

## 2. ログ行からログレベルを取得する

ログ行から、角括弧（`[]`）を除いたログレベルを返す`log_level`関数を完成させてください：

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. ログ行を整形する

メッセージのあとに空白と丸括弧で囲んだログレベルを続けて返す`reformat`関数を完成させてください：

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
