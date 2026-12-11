# 説明

この演習では、正規表現を使って、やや乱れたログファイルを解析して整理します。

タスクは5つあり、それぞれをプロシージャとして実装します。

## 1. ログ行が有効かどうかを確認する

`isValidLine`プロシージャを実装して、ログ行が次のいずれかの接頭辞で始まるかどうかを確認します。

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

文字列`line`を受け取り、その行が有効なら`1`を、そうでなければ`0`を返します。

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. ログ行を独自の区切り文字で分割する

`splitLogLine`プロシージャを実装して、ログ行を部分のリストに分割します。
区切り文字は`<`で始まり`>`で終わり、その間に`*`、`=`、`-`、`~`のいずれかの文字が0個以上入ります。

文字列`line`を受け取り、部分文字列のリストを返します。

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. 引用符で囲まれたパスワードを含む行を数える

`countQuotedPasswords`プロシージャを実装して、二重引用符の中に`password`という単語（大文字と小文字は区別しません）を含むログ行がいくつあるかを数えます。
引用符の中では、`password`の前後にほかのテキストが入っていてもかまいません。

文字列のリスト`lines`を受け取り、該当する行の数を整数で返します。

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. 行末マーカーを取り除く

`removeEndOfLineText`プロシージャを実装して、直後に1桁以上の数字が続く`end-of-line`をすべて取り除きます。

文字列`line`を受け取り、整形した文字列を返します。

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. ユーザー名を含む行にタグを付ける

`tagWithUserName`プロシージャを実装して、ユーザーに言及している行を検出し、その行の先頭に`[USR] <username> `を付けます。
ユーザーへの言及とは、`User`という単語のあとに1つ以上の空白文字とユーザー名（1つ以上の空白以外の文字）が続くものを指します。

`line`にユーザーへの言及が含まれていない場合は、`line`をそのまま返します。

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
