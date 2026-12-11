# 简介

字符串就是一串**字节**。
对普通的英文字母来说，一个字节就是一个字符。
其他大多数字符，比如`é`、`世`或`🌙`，都要占用不止一个字节。

## 字节与码点

Unicode 给每个字符分配一个编号，叫做**码点**。
`A`是 65，`é`是 233，`世`是 19990。

**UTF-8**是把这些编号存成字节的常用方式。
每个码点占用一到四个字节。

`#`运算符和你已经学过的字符串方法，处理的都是字节而不是字符：

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse`也有同样的问题：它反转的是字节，会把任何多字节字符弄乱。

## `utf8`库

Lua 内置的`utf8`库是按码点工作的。

`utf8.len`会数出码点的个数：

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

如果字符串不是合法的 UTF-8（比如某个字符被从中间切开了），`utf8.len`会返回`nil`。

## 在字符和数字之间转换

`utf8.codepoint text`给出第一个字符的码点。
要读取别的字符，就把它的起始字节位置作为第二个参数传进去。
`utf8.char`则反过来，把一个或多个数字变成字符串：

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## 遍历每个字符

`utf8.codes`用在`for`循环里。
每轮循环它都会给出两个值：字符起始的字节位置，以及它的码点：

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

用`utf8.char code`把每个数字变回字符。
如果不需要位置，把它命名为`_`就好。

## 找到字符占用的字节

要按字符切分字符串，你得知道每个字符占用了哪些字节。
`utf8.offset text, n`返回两个数字：第`n`个字符的第一个和最后一个字节位置。
MoonScript 的函数可以返回多个值。
要同时接住两个值，就在`=`左边写两个变量名，用逗号隔开：

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

负数`n`表示从末尾往前数，所以`-1`是最后一个字符。

要取出多个字符，就用第一个字符的起点和最后一个字符的终点：

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

像`start`这样只写一个变量的话，你拿到的就只是第一个数字。

如果`n`比字符总数多一，`utf8.offset`仍然会返回一个数字：字符串末尾之后的位置。
如果`n`比这还大，它就返回`nil`。
要确认第`n`个字符确实存在，就把`n`和`utf8.len text`比较一下。
