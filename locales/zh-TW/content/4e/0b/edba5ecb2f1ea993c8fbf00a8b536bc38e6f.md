# 疊代器

用計數器逐一走過陣列，在真正開始做事之前，得先寫四行記錄性質的程式碼：

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

計數器、結束條件和遞增步驟，都和播種這件事無關。**疊代器**把這三件事全都包辦了。

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!`每繞一圈就交出一個元素，沒有元素時就結束迴圈。不用計數器，也不可能跑出陣列的範圍。

## 先向疊代器要值

當疊代器用盡時，迴圈會立刻在呼叫它的那一行中間結束。那一行在呼叫前已經完成的事，仍然會保留。Sather 會從左到右執行同一行，所以在

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

當`elt!`找不到值時，`"Sow "`已經被印出來了，輸出最後會多出一個`Sow `。把值先存進變數，讓它單獨一行，就像上面那樣，然後再使用。當那一行結束迴圈時，什麼都還沒發生。

## 驚嘆號

`!`是疊代器的標記。你已經見過三個了：`until!`、`while!`和`break!`，它們都遵守同一條規則：**疊代器只能在迴圈裡呼叫。** 在迴圈外寫`crops.elt!`會造成錯誤。

在迴圈裡呼叫疊代器時，每繞一圈它就會被要求給出一個值。當它沒有值可給時，迴圈會立刻結束，不管這個呼叫出現在迴圈主體的哪個位置。

## 先從四個開始

`elt!`會依序給出陣列或字串的元素。

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

字串的元素就是它的字元，所以在字串上，`elt!`每繞一圈會給出一個`CHAR`：

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!`負責計數。`1.upto!(3)`會給出 1、2、3，然後結束迴圈。

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

當只在意要繞幾圈時，`times!`更簡單。`3.times!`會讓迴圈執行三次，而且不給出任何值，所以沒有變數需要命名，它本身就是一個敘述：

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!`會立刻結束迴圈，所以迴圈主體完全不會執行。

從`0`數到`.size - 1`會給出陣列的位置，適合在除了值之外、位置也很重要的時候使用：

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!`會往反方向數。`3.downto!(1)`會給出 3、2、1。從`.size - 1`倒數到`0`，會從最後一個位置開始往回走，這是找出某種東西的*最後*一個的最快方法：從後面找，遇到第一個就停下來。

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

括號很重要。少了括號，`crops.size - 1.downto!(0)`會從`1`開始倒數，而不是從最後一個位置，因為呼叫會比減法先發生。

`stepto!`可以依任意大小的步距來數。`1.stepto!(9, 2)`會給出 1、3、5、7、9：從`1`到`9`，每次加 2。它會在超過終點前停下來，所以`1.stepto!(10, 4)`會給出 1、5、9。負的步距會倒著數：`10.stepto!(0, -5)`會給出 10、5、0。

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

這四個都是剛好以`!`結尾的普通常式，所以全都用點號來呼叫，作用在陣列或數字上。

## 保留結果

迴圈會自己結束，所以在裡面算出的任何結果，都必須存放在**迴圈外**宣告的變數裡，否則迴圈一結束，它就會消失。

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## 分割字串

`(s + c).split!(c)`會給出字串`s`以字元`c`分隔的各個片段，而且每個片段都會以`c`結尾：

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

去掉每個片段的最後一個字元，就能得到一個一個的詞：

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
