# 迭代器

用计数器遍历数组，还没开始干活，光记账就得写上四行：

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

计数器、结束判断和步进，跟播种这件事毫无关系。**迭代器**把这三件事一并包办。

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!`每轮交出一个元素，元素用完了就结束循环。没有计数器，也不可能越过数组末尾。

## 先问迭代器

迭代器一旦用完，循环就会立刻结束，而且就停在调用它的那一行中间。那一行已经做完的事不会撤销。Sather 在一行中从左到右依次执行，所以在

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

`"Sow "`已经打印出来了，`elt!`才发现没有元素可给，输出末尾会留下一个多余的`Sow `。像上面那样，先用单独一行把值存进变量，然后再用它。当这一行结束循环时，还什么都没发生。

## 感叹号

`!`是迭代器的标记。你已经见过三个了：`until!`、`while!`和`break!`，它们都遵循同一条规则：**迭代器只能在循环里调用。** 在循环外写`crops.elt!`就是错误。

在循环里调用的迭代器，每轮都会被要一个值。当它没有值可给时，循环立刻结束，不管这次调用出现在循环体的哪个位置。

## 先从四个入手

`elt!`按顺序给出数组或字符串的元素。

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

字符串的元素就是它的字符，所以在字符串上`elt!`每轮给出一个`CHAR`：

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!`会数数。`1.upto!(3)`给出 1、2、3，然后结束循环。

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

当只关心循环次数时，`times!`更简单。`3.times!`让循环运行三次，却什么都不给出，所以没有变量需要命名，它本身就是一条语句：

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!`会立刻结束循环，所以循环体根本不会运行。

从`0`数到`.size - 1`可以得到数组的各个位置，适合既关心值、也关心位置的时候：

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!`则向另一个方向数。`3.downto!(1)`给出 3、2、1。从`.size - 1`倒数到`0`会从后往前访问各个位置，这是找到某个东西里*最后*一个的快捷方法：从后往前找，遇到的第一个就停下。

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

括号很重要。没有它们，`crops.size - 1.downto!(0)`会从`1`开始倒数，而不是从最后一个位置开始，因为调用发生在减法之前。

`stepto!`可以按任意大小的步长计数。`1.stepto!(9, 2)`给出 1、3、5、7、9：从`1`到`9`，每次加 2。它会在越过终点前停下，所以`1.stepto!(10, 4)`给出 1、5、9。负步长则倒数：`10.stepto!(0, -5)`给出 10、5、0。

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

这四个都是普通的例程，只是碰巧以`!`结尾，所以都用点号来调用，作用在数组或数字上。

## 保存结果

循环会自行结束，所以在里面算出的结果必须存进一个声明在**外面**的变量，否则循环一结束，它也就消失了。

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## 拆分字符串

`(s + c).split!(c)`会把字符串`s`按字符`c`拆成若干片段，每个片段都以`c`结尾：

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

去掉每个片段的最后一个字符，就能得到单独的单词：

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
