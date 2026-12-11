# 關於

大多數的程式語言，函式只能回傳一個值。要回傳多個值時，它們會把這些值打包成元組、陣列或物件，再由呼叫端拆解開來。

Scheme 也能這麼做，用列表或配對就行。不過，它也可以直接回傳多個值，不需要先建立一個資料結構來裝這些值。這些值會各自獨立地出現，由呼叫端為每一個值命名。

## 回傳多個值

`values`會把它所有的引數當成各自獨立的值回傳：

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

在 REPL 裡，Guile 和 Chez Scheme 都會把每個值印在獨立的一行。以 Guile 來說，看起來像這樣：

```text
$1 = 1
$2 = 4
```

只有一個引數的`(values x)`就等同於`x`；不帶引數的`(values)`則完全不回傳任何值。

## 接收多個值

回傳多個值的程序呼叫，不能用在只期待單一值的地方，例如當成另一個程序的引數，或是放進`let`裡。R6RS 另外提供了接收這些值的形式。

### `let-values`

`let-values`就像`let`，但每個綁定都有一份名稱列表，每個名稱對應一個值：

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

括號要特別留意。綁定是一份列表，跟`let`一樣；每個綁定是一份列表，內容是那些名稱和運算式；而名稱本身也是一份列表。所以單一綁定會以三個左括號開頭。

綁定可以有好幾個，每一個都能有任意數量的名稱：

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

和`lambda`的參數一樣（參見 [Lambda 概念][concept-lambda]），在最後一個名稱前加一個點，會把剩下的值收集成一個列表；只寫一個不帶括號的名稱，則會把它們全部收集起來：

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

名稱的數量必須和值的數量相符，除非有那個點。值太多或太少都會是錯誤，Guile 和 Chez Scheme 都一樣：

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values`會先算出所有運算式，再綁定任何名稱，跟`let`一樣。`let*-values`則一次綁定一個，跟`let*`一樣，所以後面的運算式可以使用前面已綁定的名稱：

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values`是其他形式的基礎。它接受兩個程序：一個是*生產者*，它會在不帶引數的情況下被呼叫；另一個是*消費者*，它會被呼叫，並把生產者回傳的值當成引數傳進去：

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

把`list`當成消費者傳進去，是快速查看一個程序回傳了哪些值的方法。`let-values`通常比較好讀，因為名稱就寫在值的旁邊。

## 會回傳多個值的內建程序

R6RS 有幾個這樣的程序。`partition`來自[高階程序概念][concept-higher-order-procedures]，`hashtable-entries`則來自[雜湊表概念][concept-hash-tables]。

| Procedure            | Returns                                                  | Example                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | `div`和`mod`的結果                                       | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | `div0`和`mod0`的結果                                     | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | 整數平方根，以及剩下來的部分                             | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | 通過測試的元素，以及沒通過測試的元素                     | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | 雜湊表的鍵，以及依相同順序排列的值                       | 兩個向量                       |

`div-and-mod`一次就能回傳`div`和`mod`的結果（見 [數字概念][concept-numbers]）。一次算好兩個，比分別呼叫`div`和`mod`更省。

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt`會回傳平方不超過其引數的最大整數，以及兩者相減的差：

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## 要用值還是列表？

回傳多個值，等於告訴讀者這個程序永遠回傳剛好這麼多個值，而且每個值都有自己的意義。用列表則表示數量可能不限，而且全部都是同一類。

用值也不必先建一個列表、之後再把它拆開。

不過，值沒辦法被儲存、放進列表，或當成單一引數傳出去。
當結果需要放在一起時，例如一張結果表，就回傳列表，或回傳記錄（參見 [記錄概念][concept-records]）。

要把值變成列表，可以把`list`當成`call-with-values`的消費者。
要把列表變成值，就用`apply`搭配`values`（參見 [高階程序概念][concept-higher-order-procedures]）：

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Guile 和 Chez Scheme 的差異

R6RS 說，在期待單一值的地方回傳多個值是一種錯誤，但實作要怎麼做，就留給各家自由決定。

Guile 會默默保留第一個值，把其餘的丟掉：

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme 則會回報錯誤：

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

所以，在 Guile 能跑的程式，到了 Chez Scheme 可能會失敗。
不要依賴 Guile 的行為：請用`let-values`或`call-with-values`來接收這些值。

在程式主體中間、結果會被丟掉的地方，兩邊都能接受多個值：

```scheme
(begin (values 1 2) 'done)  ; => done
```

## R6RS 之外

`define-values`會為每個值定義一個名稱，可以寫在頂層，也可以寫在主體的開頭：

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

它在 Guile 和 Chez Scheme 都能用，也屬於之後的 Scheme 標準版本 R7RS，但不屬於 R6RS。

出自 [SRFI-8][web-srfi-8] 的`receive`，可以綁定單一運算式的值：

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile 需要先寫`(use-modules (srfi srfi-8))`，而 Chez Scheme 沒有這個形式。

## 延伸閱讀

- R6RS 的 [控制功能][ref-r6rs-control]，介紹`values`和`call-with-values`；以及 [綁定形式][ref-r6rs-binding]，介紹`let-values`和`let*-values`。
- 《The Scheme Programming Language》中的 [多重值][web-tspl-values]。
- Guile 手冊中的 [多重值][ref-guile-values]。

[ref-r6rs-control]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.15
[ref-r6rs-binding]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.6
[ref-guile-values]: https://www.gnu.org/software/guile/manual/html_node/Multiple-Values.html
[web-tspl-values]: https://www.scheme.com/tspl4/control.html#./control:h8
[web-srfi-8]: https://srfi.schemers.org/srfi-8/srfi-8.html
[concept-lambda]: https://exercism.org/tracks/scheme/concepts/lambda
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
[concept-hash-tables]: https://exercism.org/tracks/scheme/concepts/hash-tables
[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
[concept-records]: https://exercism.org/tracks/scheme/concepts/records
