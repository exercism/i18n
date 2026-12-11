# はじめに

文字列は**バイト**の並びです。
ふつうの英字なら、1バイトが1文字にあたります。
それ以外の多くの文字、たとえば`é`や`世`、`🌙`は、2バイト以上を使います。

## バイトとコードポイント

Unicodeは、すべての文字に番号を割り当てています。この番号を**コードポイント**と呼びます。
`A`は65、`é`は233、`世`は19990です。

こうした番号をバイトとして保存するときによく使われるのが**UTF-8**です。
コードポイントはそれぞれ1バイトから4バイトになります。

`#`演算子や、すでに知っている文字列のメソッドは、文字ではなくバイトを単位に動きます。

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse`にも同じ問題があります。バイトを逆順にするので、複数バイトの文字は崩れてしまいます。

## `utf8`ライブラリ

Luaに標準で用意されている`utf8`ライブラリは、コードポイントを単位に扱います。

`utf8.len`はコードポイントの数を数えます。

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

文字列が正しいUTF-8でない場合（たとえば文字が途中で切れている場合）は、`utf8.len`は`nil`を返します。

## 文字と数値の変換

`utf8.codepoint text`は、最初の文字のコードポイントを返します。
別の文字を調べたいときは、その文字が始まるバイト位置を2番目の引数として渡します。
`utf8.char`はその逆で、1つ以上の数値を文字列に変えます。

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## すべての文字をたどる

`utf8.codes`は`for`ループの中で使います。
繰り返すたびに、文字が始まるバイト位置とそのコードポイントの2つの値を返します。

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

それぞれの数値を文字に戻すには、`utf8.char code`を使います。
位置が必要ないときは、`_`という名前にしておきます。

## 文字のバイト位置を調べる

文字列を文字単位で切り出すには、各文字がどのバイトを占めているかを知る必要があります。
`utf8.offset text, n`は、`n`番目の文字の最初と最後のバイト位置という2つの数値を返します。
MoonScriptの関数は、複数の値を返すことができます。
両方を受け取るには、`=`の左側にカンマで区切って変数名を2つ書きます。

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

`n`が負の数のときは後ろから数えるので、`-1`は最後の文字になります。

複数の文字を取り出すには、最初の文字の開始位置と、最後の文字の終了位置を使います。

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

`start`のように変数を1つだけ書くと、最初の数値だけが入ります。

`n`が文字数より1大きい場合でも、`utf8.offset`は数値を返します。文字列の終わりのすぐ次の位置です。
それより大きいと、`nil`を返します。
`n`番目の文字が本当にあるかどうかを確かめるには、`n`と`utf8.len text`を比べます。
