# 簡介

字串是一串**位元組**。
對一般的英文字母來說，一個位元組就是一個字元。
其他大多數字元，例如`é`、`世`或`🌙`，則要佔用超過一個位元組。

## 位元組與碼位

Unicode 會給每個字元一個數字，稱為它的**碼位**。
`A`是 65，`é`是 233，`世`是 19990。

**UTF-8**是把這些數字存成位元組的慣用方式。
每個碼位會佔用一到四個位元組。

`#`運算子和你已經認識的字串方法都是按位元組運作，而不是按字元：

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse`也有同樣的毛病：它反轉的是位元組，任何多位元組字元都會被攪得面目全非。

## `utf8`函式庫

Lua 內建的`utf8`函式庫是以碼位來運作的。

`utf8.len`會計算碼位的數量：

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

如果字串不是有效的 UTF-8（例如某個字元被切成兩半），`utf8.len`就會回傳`nil`。

## 字元與數字之間的轉換

`utf8.codepoint text`會取得第一個字元的碼位。
想讀取別的字元，就把該字元起始的位元組位置當成第二個引數傳進去。
`utf8.char`則反過來，把一個或多個數字變成字串：

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## 走訪每一個字元

`utf8.codes`會用在`for`迴圈裡。
每繞一圈，它會給出兩個值：字元起始的位元組位置，以及它的碼位：

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

用`utf8.char code`就能把每個數字轉回字元。
如果不需要位置，把它命名為`_`就好。

## 找出字元所佔的位元組

想按字元切分字串，你得知道每個字元佔用了哪些位元組。
`utf8.offset text, n`會回傳兩個數字：第`n`個字元的第一個與最後一個位元組位置。
MoonScript 的函式可以回傳多個值。
要同時保留這兩個值，就在`=`左邊寫上兩個以逗號分隔的變數名稱：

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

`n`是負數時會從尾端算起，所以`-1`代表最後一個字元。

要取出連續幾個字元，就用第一個字元的起點和最後一個字元的終點：

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

如果只寫一個變數，像`start`那樣，你只會拿到第一個數字。

如果`n`比字元總數多一，`utf8.offset`仍然會回傳一個數字：也就是字串結尾之後緊接的位置。
如果`n`比這個還大，它就會回傳`nil`。
想確認第`n`個字元真的存在，就把`n`和`utf8.len text`比一比。
