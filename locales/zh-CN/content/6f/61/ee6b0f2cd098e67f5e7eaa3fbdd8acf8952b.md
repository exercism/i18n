# 关于

列表是 Scheme 的核心数据结构，所有 Lisp 都是如此：Lisp 这个名字就来自“list processing”（列表处理）。Scheme 代码本身也是用列表写出来的，从那些括号就能看出来。

## 序对

列表由[序对][ref-r6rs-pairs-lists]构成。一个序对存放两个值，用`cons`构造。`car`返回序对的第一个值，`cdr`（读作“could-er”）返回第二个值。

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

单个序对打印出来时，两个值之间会有一个点。`car`和`cdr`这两个古怪的名字，来自[Lisp 最早编写时所用的那台计算机][wiki-car-cdr]。

## 列表

列表是由序对串成的一条链。每个序对的`car`存放一个元素，`cdr`存放列表的其余部分。这条链以空列表结尾，写作`'()`（引号的含义下面会讲）。

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

这种结构就是[单向链表][wiki-linked-list]。以`'()`结尾的链叫做*真列表*，打印时不会出现点。本概念讲的都是真列表。

### 构造列表

用序对一个一个地搭出列表太麻烦了，所以有两种更简短的办法。

`list`接受任意数量的实参，返回由这些值组成的列表：

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

列表前面的引号`'`会把列表按字面写成数据，里面的任何东西都不会被求值：

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

如果没有引号，`(1 2 3)`就会试图把数字`1`当作过程来调用，那是一个错误。

引号是特殊形式[`quote`][ref-r6rs-quote]的简写，[符号概念][concept-symbols]中会讲到它。

本概念里的过程都不会改动列表：它们要么返回一个新列表，要么返回已有列表的一部分。

带引号的列表是常量，绝不能由`set-car!`之类的过程原地修改（见[关联列表概念][concept-association-lists]）。

列表可以混合存放各种值，包括其他列表：

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### 往前面添加

`cons`把一个元素加到列表的前面，原列表保持不变：

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

这个操作很快，因为不管列表有多长，它都只新建一个序对。新列表与旧列表共用其余的序对。

注意实参的顺序：新元素排在前面。如果第一个实参本身就是一个列表，它会成为结果里的一个元素：

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### 拆开列表

对一个列表，`car`返回第一个元素，`cdr`返回列表的其余部分。

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

空列表既没有第一个元素，也没有其余部分，所以`(car '())`和`(cdr '())`都会出错。

`car`和`cdr`的各种组合有自己的名字，要从右往左读。例如`cadr`就是`cdr`的`car`，也就是第二个元素。

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RS 为这些名字做了定义，`c`和`r`之间最多可以夹四个字母，比如`cadddr`。

### 判断列表

`null?`用来判断是不是空列表，`pair?`用来判断是不是序对，而每个非空列表都是序对。

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?`用来判断是不是真列表，空列表也算。

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()`并不为假：在 Scheme 里只有`#f`为假。要判断一个列表是否为空，请用`null?`。

## 列表相关的过程

下面是 R6RS 中一些最有用的列表过程。它们大多在[基础库][ref-r6rs-pairs-lists]里，`member`则在[列表工具库][ref-r6rs-list-utilities]里。

`length`数出一个列表的元素个数。嵌套在列表里的列表只算一个元素。

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append`把任意多个列表连接成一个。

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse`返回一个元素顺序相反的列表。

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref`返回指定位置上的元素，位置从 0 开始数。位置超出列表末尾就会出错。

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member`在列表里查找一个值。如果找到了，就返回从该值开始的那部分列表；否则返回`#f`。

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

非空列表为真，所以`member`的返回值可以直接当作`if`或`cond`的判断条件。如果你需要确切的`#t`，可以用`(if (member x lst) #t #f)`转换一下。

`member`用`equal?`比较值，这对数字、字符串和列表都适用。对数字来说，`equal?`还会比较精确性：`(member 2 '(1.0 2.0 3.0))`的结果是`#f`，尽管`(= 2 2.0)`是`#t`。[相等性概念][concept-equality]会讲解`equal?`，以及它跑得更快的亲戚`memv`和`memq`。

## 速度

列表从前面用很快，从后面用很慢。

- `cons`、`car`、`cdr`、`null?`和`pair?`无论在多长的列表上，花的时间都一样短。
- `length`、`reverse`、`list-ref`、`member`和`append`要沿着列表一路走过去，所以列表越长，花的时间越多。
  `append`会复制除最后一个以外的每个列表。

所以通常的做法是往前面添加来构造列表，如果顺序很重要，最后再反转一次。

## 延伸阅读

- [《The Scheme Programming Language》中的列表和序对][web-tspl-lists]。
- Guile 手册中的[序对][ref-guile-pairs]和[列表][ref-guile-lists]。
- 维基百科上的 [Cons][wiki-cons]。

[ref-r6rs-pairs-lists]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.9
[ref-r6rs-quote]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.1
[ref-r6rs-list-utilities]: https://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-4.html#node_chap_3
[ref-guile-pairs]: https://www.gnu.org/software/guile/manual/html_node/Pairs.html
[ref-guile-lists]: https://www.gnu.org/software/guile/manual/html_node/Lists.html
[wiki-car-cdr]: https://en.wikipedia.org/wiki/CAR_and_CDR
[wiki-linked-list]: https://en.wikipedia.org/wiki/Linked_list
[wiki-cons]: https://en.wikipedia.org/wiki/Cons
[web-tspl-lists]: https://www.scheme.com/tspl4/objects.html#./objects:h3
[concept-symbols]: https://exercism.org/tracks/scheme/concepts/symbols
[concept-equality]: https://exercism.org/tracks/scheme/concepts/equality
[concept-association-lists]: https://exercism.org/tracks/scheme/concepts/association-lists
