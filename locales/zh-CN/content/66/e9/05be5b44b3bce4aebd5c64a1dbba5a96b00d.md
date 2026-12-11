# 关于

大多数语言的函数只返回一个值。要返回多个值，就得把它们打包进一个元组、数组或对象，再由调用方拆开。

Scheme 也能这样做，用列表或序对即可。但它还可以直接返回多个值，不必先构造一个数据结构来存放它们。这些值以彼此独立的值的形式到达，调用方再给每一个都起个名字。

## 返回多个值

`values`会把它的所有实参作为多个独立的值返回：

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

在 REPL 中，Guile 和 Chez Scheme 都会把每个值单独打印在一行。在 Guile 里，它们看起来是这样的：

```text
$1 = 1
$2 = 4
```

带一个实参的`(values x)`与`x`相同，而完全不带实参的`(values)`则不返回任何值。

## 接收多个值

返回多个值的过程调用不能用在需要单个值的地方，比如作为另一个过程的实参，或者放在`let`里。为此，R6RS 提供了一些专门接收多个值的形式。

### `let-values`

`let-values`类似`let`，但每个绑定都带一个名字列表，每个值对应一个名字：

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

注意括号。绑定本身是一个列表，和`let`一样；每个绑定又是一个列表，里面是名字和表达式；而名字同样是一个列表。所以单个绑定开头会有 3 个左括号。

可以有多个绑定，每个绑定也可以有任意多个名字：

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

和 [Lambda 概念][concept-lambda]里`lambda`的形参一样，在最后一个名字前面加一个点，就能把剩下的值收集成一个列表；而只写一个不带括号的名字，则会把所有值都收集起来：

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

名字的数量必须与值的数量一致，除非用了点。值太多或太少都会报错，Guile 和 Chez Scheme 都是如此：

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values`和`let`一样，会先把所有表达式都求值完，再绑定任何名字。`let*-values`则像`let*`一样，一次绑定一个，所以后面的表达式可以用到前面绑定的名字：

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values`是其他形式所基于的基本形式。它接收 2 个过程：一个*生产者*，它以无实参的方式被调用；一个*消费者*，它以生产者返回的那些值作为实参被调用：

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

把`list`作为消费者传进去，是查看一个过程返回的所有值的最快办法。`let-values`通常更好读，因为名字就写在值的旁边。

## 返回多个值的内置过程

R6RS 有几个这样的过程。`partition`来自[高阶过程概念][concept-higher-order-procedures]，`hashtable-entries`来自[哈希表概念][concept-hash-tables]。

| 过程                 | 返回值                                                   | 示例                           |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | `div`和`mod`的结果                                       | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | `div0`和`mod0`的结果                                     | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | 整数平方根，以及剩下的余数                               | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | 通过测试的元素，以及没有通过测试的元素                   | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | 哈希表的键，以及按相同顺序排列的值                       | 2 个向量                       |

`div-and-mod`一次调用就能返回`div`和`mod`的结果，这两个过程见[数字概念][concept-numbers]。一次同时算出两者，比分别调用`div`和`mod`更省。

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt`返回平方不超过其实参的最大整数，以及两者的差：

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## 返回值还是列表？

返回多个值告诉读者：这个过程永远正好返回这么多个值，而且每一个都有自己的含义。列表则说明数量可以是任意多个，而且所有元素都同属一类。

返回值还免去了“先造一个列表、再把它拆开”的麻烦。

但多个值不能保存，不能放进列表，也不能当成一个实参传递。当结果需要放在一起时，比如做成一张结果表，就返回列表或记录，见[记录概念][concept-records]。

要把多个值变成列表，可以把`list`作为`call-with-values`的消费者。要把列表变成多个值，可以把[高阶过程概念][concept-higher-order-procedures]里的`apply`和`values`一起用：

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Guile 和 Chez Scheme 的不同之处

R6RS 规定，在期望得到单个值的地方返回多个值是一种错误，但把具体怎么做留给各个实现自行决定。

Guile 会悄悄保留第一个值，把其余的丢掉：

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme 则会报错：

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

所以能在 Guile 里运行的代码，到了 Chez Scheme 里可能会出错。不要依赖 Guile 的这种行为：请用`let-values`或`call-with-values`来接收这些值。

在函数体中间、结果会被丢弃的位置，多个值在两者里都没有问题：

```scheme
(begin (values 1 2) 'done)  ; => done
```

## R6RS 之外

`define-values`为每个值定义一个名字，可以写在顶层，也可以写在函数体开头：

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

它在 Guile 和 Chez Scheme 里都能用，并且属于 R7RS（Scheme 标准的一个更晚的版本），但不属于 R6RS。

来自 [SRFI-8][web-srfi-8]的`receive`可以绑定单个表达式返回的多个值：

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

在 Guile 里使用它之前需要先`(use-modules (srfi srfi-8))`，而 Chez Scheme 则没有它。

## 延伸阅读

- R6RS 中的[控制特性][ref-r6rs-control]，讲解`values`和`call-with-values`；以及[绑定构造][ref-r6rs-binding]，讲解`let-values`和`let*-values`。
- 《The Scheme Programming Language》中的 [Multiple Values][web-tspl-values]。
- Guile 手册中的 [Multiple Values][ref-guile-values]。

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
