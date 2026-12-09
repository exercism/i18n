# 概要

リストは、すべてのLispと同じく、Schemeの中心となるデータ構造です。Lispという名前は「list processing」に由来しています。Schemeのコード自体も、括弧（`()`）が示すとおり、リストとして書かれています。

## ペア

リストは[ペア][ref-r6rs-pairs-lists]から組み立てられます。ペアは2つの値を保持し、`cons`で作ります。`car`はペアの1つ目の値を返し、`cdr`（「クダー」と発音します）は2つ目の値を返します。

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

ペアを単体で表示すると、2つの値のあいだにドットが付きます。`car`と`cdr`という奇妙な名前は、[Lispが最初に書かれたコンピューター][wiki-car-cdr]に由来しています。

## リスト

リストはペアの鎖です。各ペアの`car`が要素を保持し、`cdr`がリストの残りを保持します。鎖は空リストで終わり、これは`'()`と書きます（クォート記号については後ほど説明します）。

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

この構造は[単方向連結リスト][wiki-linked-list]です。`'()`で終わる鎖を*正規のリスト*と呼び、ドットを付けずに表示されます。このコンセプトで扱うのは、すべて正規のリストです。

### リストの作り方

ペアからリストを組み立てるのは面倒なので、もっと短い方法が2つあります。

`list`は任意の数の引数を受け取り、その値からなるリストを返します。

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

リストの前にクォート記号`'`を付けると、そのリストはデータとしてそのまま書かれます。内側の式は評価されません。

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

クォートを付けないと、`(1 2 3)`は数値`1`を手続きとして呼び出そうとするため、エラーになります。

クォート記号は特殊形式[`quote`][ref-r6rs-quote]の省略形で、これについては[シンボルのコンセプト][concept-symbols]で説明します。

このコンセプトに出てくる手続きは、どれもリストを変更しません。すべて新しいリストか、既存のリストの一部を返します。

クォートしたリストは定数であり、[連想リストのコンセプト][concept-association-lists]で扱う`set-car!`のような手続きで、その場で変更してはいけません。

リストには、ほかのリストも含めて、さまざまな値を自由に混ぜて入れられます。

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### 先頭に追加する

`cons`は元のリストを変更せずに、リストの先頭に要素を追加します。

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

リストの長さに関係なく、新しいペアを1つ作るだけなので、これは高速です。新しいリストは、それ以外のペアを古いリストと共有します。

引数の順序に注意してください。新しい要素が先に来ます。1つ目の引数自体がリストの場合、それは結果の1つの要素になります。

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### リストを分解する

リストに対しては、`car`が最初の要素を返し、`cdr`がリストの残りを返します。

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

空リストには最初の要素も残りもないので、`(car '())`と`(cdr '())`はエラーになります。

`car`と`cdr`を組み合わせたものには、右から左に読む独自の名前が付いています。たとえば`cadr`は`cdr`の`car`で、2番目の要素を指します。

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RSでは、`cadddr`のように、`c`と`r`のあいだに最大4文字まで入る名前が定義されています。

### リストを判定する

`null?`は空リストかどうかを判定し、`pair?`はペアかどうかを判定します。空でないリストはすべてペアです。

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?`は、空リストを含む正規のリストかどうかを判定します。

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()`は偽ではありません。Schemeで偽なのは`#f`だけです。リストが空かどうかを判定するには、`null?`を使います。

## リストに対する手続き

ここでは、R6RSでとくに役立つリストの手続きをいくつか紹介します。ほとんどは[基本ライブラリ][ref-r6rs-pairs-lists]にあり、`member`は[リストユーティリティ][ref-r6rs-list-utilities]にあります。

`length`はリストの要素を数えます。リストの中にあるリストは、1つの要素として数えます。

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append`は任意の数のリストを1つにつなげます。

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse`は要素を逆順にしたリストを返します。

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref`は、0から数えた位置にある要素を返します。リストの末尾を超える位置を指定するとエラーになります。

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member`はリストの中から値を探します。見つかると、その値から始まるリストの残りを返し、見つからなければ`#f`を返します。

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

空でないリストは真とみなされるので、`member`の結果はそのまま`if`や`cond`の条件として使えます。厳密に`#t`が必要な場合は、`(if (member x lst) #t #f)`のように変換します。

`member`は`equal?`で値を比較します。`equal?`は数値、文字列、リストに対して使えます。数値の場合は正確さも比較するので、`(= 2 2.0)`が`#t`でも、`(member 2 '(1.0 2.0 3.0))`は`#f`になります。[等価性のコンセプト][concept-equality]では、`equal?`と、より高速な`memv`や`memq`について説明しています。

## 速度

リストは先頭から使うのは速く、後ろから使うのは遅くなります。

- `cons`、`car`、`cdr`、`null?`、`pair?`は、リストの長さに関係なく、同じ短い時間で処理できます。
- `length`、`reverse`、`list-ref`、`member`、`append`はリストをたどるので、リストが長いほど時間がかかります。`append`は最後のリスト以外をすべてコピーします。

そのため、リストは先頭に追加しながら作り、順序が重要なら最後に反転するのが一般的です。

## 参考資料

- [The Scheme Programming Languageのリストとペア][web-tspl-lists]。
- Guileマニュアルの[ペア][ref-guile-pairs]と[リスト][ref-guile-lists]。
- Wikipediaの[Cons][wiki-cons]。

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
