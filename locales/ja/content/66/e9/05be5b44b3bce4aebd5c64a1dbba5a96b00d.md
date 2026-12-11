# 概要

多くの言語では、関数から値を1つだけ返します。複数の値を返したいときは、それらをタプルや配列、オブジェクトにまとめてから返し、呼び出し側がそれを分解します。

Schemeでも、リストやペアを使えば同じことができます。しかし、値を受け取るためのデータ構造を作らずに、複数の値をそのまま返すこともできます。値はそれぞれ別々の値として渡され、呼び出し側が1つずつ名前を付けます。

## 複数の値を返す

`values`は、受け取った引数をすべて、それぞれ別々の値として返します。

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

REPLでは、GuileもChez Schemeも、それぞれの値を1行ずつ表示します。Guileでは次のように表示されます。

```text
$1 = 1
$2 = 4
```

引数が1つの`(values x)`は`x`と同じで、引数のない`(values)`は値を1つも返しません。

## 複数の値を受け取る

複数の値を返す手続き呼び出しは、1つの値が期待される場所、たとえばほかの手続きの引数や`let`の中では使えません。その代わりに、R6RSにはそれらを受け取るフォームがあります。

### `let-values`

`let-values`は`let`に似ていますが、各束縛が名前のリストを持ち、値ごとに1つの名前が対応します。

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

括弧の付け方に注意してください。束縛は`let`と同じくリストで、各束縛は名前のリストと式からなるリストです。名前もまたリストです。そのため、束縛が1つだけでも、開き括弧が3つ続きます。

束縛はいくつでも並べられ、それぞれに好きなだけ名前を置けます。

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

[Lambdaの概念][concept-lambda]で説明した`lambda`の仮引数と同じように、最後の名前の前にドットを置くと残りの値がリストにまとめられ、括弧なしの名前1つだけならすべての値がまとめられます。

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

ドットを使わない場合、名前の数と値の数は一致していなければなりません。値が多すぎても少なすぎても、GuileとChez Schemeのどちらでもエラーになります。

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values`は`let`と同じく、どの名前も束縛する前にすべての式を評価します。`let*-values`は`let*`と同じく1つずつ束縛するので、後ろの式から前の名前を使えます。

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values`は、ほかのフォームの土台になっている基本的なフォームです。2つの手続きを受け取ります。1つは*プロデューサー*で、引数なしで呼び出されます。もう1つは*コンシューマー*で、プロデューサーが返した値を引数として呼び出されます。

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

コンシューマーに`list`を渡すと、手続きが返す値をすべて手早く確認できます。`let-values`のほうが、名前が値のすぐそばに並ぶので、ふつうは読みやすいです。

## 複数の値を返す組み込み手続き

R6RSにはいくつかあります。`partition`は[高階手続きの概念][concept-higher-order-procedures]で、`hashtable-entries`は[ハッシュテーブルの概念][concept-hash-tables]で扱います。

| 手続き               | 返す値                                                   | 例                             |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | `div`と`mod`の結果                                       | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | `div0`と`mod0`の結果                                     | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | 平方根の整数部分と、その余り                             | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | テストを満たす要素と、満たさない要素                     | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | ハッシュテーブルのキーと、同じ順序で並んだ値             | 2つのベクター                  |

`div-and-mod`は、[数値の概念][concept-numbers]で説明した`div`と`mod`の結果を、1回の呼び出しで返します。両方を一度に計算したほうが、`div`と`mod`を別々に呼ぶより効率的です。

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt`は、2乗しても引数を超えない最大の整数と、その差を返します。

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## 複数の値か、リストか

複数の値を返すと、その手続きは常にちょうどその個数の値を返し、それぞれに意味があることが読み手に伝わります。リストなら、同じ種類の値がいくつあってもよいという意味になります。

また、複数の値なら、リストを作ってすぐに分解するような無駄もありません。

しかし、複数の値は保存できず、リストに入れることも、1つの引数として渡すこともできません。結果をまとめておきたいとき、たとえば結果の表を作るときは、[レコードの概念][concept-records]で説明したリストやレコードを返してください。

複数の値をリストにするには、`call-with-values`のコンシューマーに`list`を渡します。リストを複数の値にするには、[高階手続きの概念][concept-higher-order-procedures]で説明した`apply`を`values`と組み合わせます。

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## GuileとChez Schemeの違い

R6RSでは、1つの値が期待される場所で複数の値を返すのはエラーとされていますが、実装がどう振る舞うかは自由に任されています。

Guileは何も言わずに最初の値だけを残し、残りは捨てます。

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Schemeはエラーを報告します。

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

そのため、Guileで動くコードがChez Schemeでは失敗することがあります。Guileの振る舞いに頼らず、`let-values`や`call-with-values`で値を受け取ってください。

本体の途中で結果を捨てる場合なら、どちらの実装でも複数の値で問題ありません。

```scheme
(begin (values 1 2) 'done)  ; => done
```

## R6RSの先へ

`define-values`は、トップレベルまたは本体の先頭で、値ごとに名前を定義します。

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

GuileとChez Schemeのどちらでも動きます。また、Scheme標準の新しい版であるR7RSには含まれていますが、R6RSには含まれていません。

[SRFI-8][web-srfi-8]の`receive`は、1つの式の値を束縛します。

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guileでは前に`(use-modules (srfi srfi-8))`が必要で、Chez Schemeには用意されていません。

## さらに学ぶには

- R6RSの[制御機能][ref-r6rs-control]（`values`と`call-with-values`）と、[束縛構文][ref-r6rs-binding]（`let-values`と`let*-values`）。
- 『The Scheme Programming Language』の[複数の値][web-tspl-values]。
- Guileマニュアルの[複数の値][ref-guile-values]。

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
