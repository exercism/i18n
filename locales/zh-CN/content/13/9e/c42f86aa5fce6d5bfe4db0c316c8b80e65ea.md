# 自定义迭代器

从`bird-survey`开始，你就一直在用迭代器。现在轮到你来写一个。

## yield

迭代器看起来像例程，但有两处不同：它的名字以`!`结尾，而且它用`yield`而不是`return`交出值。

```sather
   rising!(start : INT) : INT is
      size ::= start;
      loop
         yield size;
         size := size * 2;
      end;
   end;
```

`yield`把一个值交给调用这个迭代器的循环，然后**等待**。当那个循环再次轮到它时，迭代器从`yield`之后接着往下走，一切保持原样：它的变量、它自己的循环、它所在的位置。

这就是迭代器：一个能在中途暂停、之后再继续的例程。一块每小时体积翻倍的面团，大小依次是 50、100、200，而`size`记着它已经进行到了哪里：

```sather
   loop
      3.times!;
      #OUT + BAKERY::rising!(50) + " ";
   end;
   -- 50 100 200
```

`rising!`自己永远不会结束；这里的循环在`times!`结束时停下。

## 结束

迭代器有两种结束方式。

**耗尽。**当迭代器自己的循环跑完，或者例程走到末尾时，它就结束了，而调用它的那个循环也立刻结束。

**quit。** `quit`就在当下把它结束掉，不经过`yield`。

```sather
   fits!(trays : ARRAY{INT}, room : INT) : INT is
      used ::= 0;
      loop
         tray ::= trays.elt!;
         used := used + tray;
         if used > room then quit; end;
         yield tray;
      end;
   end;
```

它会一直交出放进烤箱的烤盘的大小，直到下一个烤盘放不下为止，然后停下。烤盘先耗尽也会让它结束。`quit`之于迭代器，就像`return`之于例程，区别在于它不带值：已经没有东西可以交出去了。

## once

标了`once`的实参只会在循环开始时计算一次，而不是每一轮都算：

```sather
   rising!(once start : INT) : INT is
```

凡是每一轮之间都不会变的东西，都用它标注，大多数实参都是这样。库自己的迭代器也是这么做的：`upto!(once i : SAME)`。

## 没有值的迭代器

迭代器不必交出任何值。`times!`就是一个，你自己写的迭代器也可以是另一个：

```sather
   batches!(once count : INT) is
      loop
         count.times!;
         yield;
      end;
   end;
```

单独的`yield`不交出任何东西，只是让循环进入下一轮。

## 位置在哪里

程序中每个调用迭代器的*位置*都保有自己的进度，这就是为什么在同一个循环体里两次调用同一个迭代器，就会把它走两遍。现在你就能明白原因了：这两次调用是两个各自暂停的例程。
