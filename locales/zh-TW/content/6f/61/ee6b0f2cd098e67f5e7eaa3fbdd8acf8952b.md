# 關於

串列是 Scheme 的核心資料結構，每個 Lisp 方言都如此：Lisp 這個名字來自「list processing」。Scheme 程式碼本身就是用串列寫成的，從那些括號就能看出來。

## 配對

串列是由[配對][ref-r6rs-pairs-lists]組成的。一個配對存放兩個值，用`cons`建立。`car`回傳配對的第一個值，`cdr`（唸作「could-er」）回傳第二個。

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

單獨印出一個配對時，兩個值之間會有一個點。`car`和`cdr`這兩個奇怪的名字，來自[最初用來撰寫 Lisp 的那部電腦][wiki-car-cdr]。

## 串列

串列是一串彼此相連的配對。每個配對的`car`存放一個元素，`cdr`則存放串列其餘的部分。這條鏈的最後是空串列，寫成`'()`（引號會在下面說明）。

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

這種結構就是[單向鏈結串列][wiki-linked-list]。以`'()`結尾的鏈稱為*正規串列*，印出時不會有點。這個概念裡談的都是正規串列。

### 建立串列

用配對一個一個拼出串列很麻煩，所以有兩種更簡短的寫法。

`list`接受任意數量的引數，回傳由這些引數的值組成的串列：

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

在串列前面加上引號`'`，就會把它原封不動地當成資料寫出來。裡面的內容都不會被求值：

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

少了引號，`(1 2 3)`會試著把數字`1`當成程序來呼叫，這會造成錯誤。

引號是特殊形式[`quote`][ref-r6rs-quote]的簡寫，之後會在[符號概念][concept-symbols]中討論。

這個概念裡的程序都不會改變原有的串列：它們全都回傳新的串列，或既有串列的一部分。

加引號的串列是常數，絕對不可以被`set-car!`之類的程序就地修改（`set-car!`來自[關聯串列概念][concept-association-lists]）。

串列可以存放任意混合的值，也包括其他串列：

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### 加到最前面

`cons`會把元素加到串列的最前面，而不改變原本的串列：

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

這個操作很快，因為不論串列多長，它只建立一個新的配對。新串列其餘的配對則與舊串列共用。

注意引數的順序：新的元素放在最前面。如果第一個引數本身就是串列，它會成為結果裡的單一元素：

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### 拆解串列

對串列使用時，`car`回傳第一個元素，`cdr`回傳串列其餘的部分。

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

空串列沒有第一個元素，也沒有其餘的部分，所以`(car '())`和`(cdr '())`都會造成錯誤。

`car`與`cdr`的組合各有自己的名字，要從右往左讀。例如`cadr`就是`cdr`的`car`，也就是第二個元素。

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RS 定義的這類名稱，在`c`和`r`之間最多可以有四個字母，例如`cadddr`。

### 測試串列

`null?`用來測試是否為空串列，`pair?`用來測試是否為配對，而每個非空的串列都是配對。

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?`用來測試是否為正規串列，包括空串列在內。

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()`不是假值：在 Scheme 裡，只有`#f`是假。想測試串列是不是空的，請用`null?`。

## 串列相關的程序

以下是 R6RS 裡一些最實用的串列程序。大部分都在[基礎程式庫][ref-r6rs-pairs-lists]裡，而`member`則在[串列工具][ref-r6rs-list-utilities]裡。

`length`會計算串列裡的元素個數。串列裡面的串列只算一個元素。

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append`會把任意數量的串列串接成一個。

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse`回傳元素順序顛倒的串列。

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref`回傳指定位置的元素，位置從 0 開始算。位置超出串列尾端會造成錯誤。

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member`會在串列裡尋找某個值。找到的話，就回傳從該值開始的串列其餘部分；找不到則回傳`#f`。

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

非空串列算作真，所以`member`的結果可以直接用在`if`或`cond`裡當測試。如果你需要的是確切的`#t`，可以用`(if (member x lst) #t #f)`轉換。

`member`用`equal?`比較值，`equal?`適用於數字、字串和串列。對數字來說，`equal?`還會比較精確度：`(member 2 '(1.0 2.0 3.0))`的結果是`#f`，即使`(= 2 2.0)`是`#t`。[相等性概念][concept-equality]會說明`equal?`，以及它更快的親戚`memv`和`memq`。

## 速度

串列從前端操作很快，從後端操作則很慢。

- 不論串列多長，`cons`、`car`、`cdr`、`null?`和`pair?`都只花同樣短的時間。
- `length`、`reverse`、`list-ref`、`member`和`append`會沿著串列走訪，所以串列越長，花的時間越久。`append`會複製除了最後一個以外的每個串列。

所以一般的做法是：從前端逐一加入來建立串列，最後如果需要顧及順序，再把它反轉。

## 延伸閱讀

- [《The Scheme Programming Language》中的串列與配對][web-tspl-lists]。
- Guile 手冊中的[配對][ref-guile-pairs]與[串列][ref-guile-lists]。
- 維基百科上的[Cons][wiki-cons]。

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
