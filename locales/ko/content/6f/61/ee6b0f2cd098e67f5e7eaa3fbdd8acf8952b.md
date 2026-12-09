# 개요

리스트는 모든 Lisp에서 그러하듯 Scheme의 핵심 자료 구조예요. Lisp이라는 이름도 "list processing", 즉 리스트 처리에서 나왔어요.
Scheme 코드 자체도 리스트로 작성돼요. 괄호가 많은 것도 그 때문이에요.

## 쌍

리스트는 [쌍][ref-r6rs-pairs-lists]으로 만들어져요.
쌍은 값 두 개를 담고, `cons`로 만들어요.
`car`는 쌍의 첫 번째 값을 반환하고, `cdr`은 두 번째 값을 반환해요. `cdr`은 "쿠더"라고 읽어요.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

쌍 하나만 출력하면 두 값 사이에 점이 찍혀요.
`car`와 `cdr`이라는 낯선 이름은 [Lisp이 처음 작성된 컴퓨터][wiki-car-cdr]에서 유래했어요.

## 리스트

리스트는 쌍이 이어진 사슬이에요.
각 쌍의 `car`에는 원소가, `cdr`에는 리스트의 나머지가 담겨요.
사슬은 빈 리스트 `'()`로 끝나요. 인용 부호에 대해서는 아래에서 설명해요.

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

이 구조는 [단일 연결 리스트][wiki-linked-list]예요.
`'()`로 끝나는 사슬을 *올바른 리스트*라고 하고, 이건 점 없이 출력돼요.
이 개념에서 다루는 내용은 모두 올바른 리스트에 관한 거예요.

### 리스트 만들기

쌍을 하나씩 이어 붙여 리스트를 만드는 건 번거로우니, 더 간단한 방법이 두 가지 있어요.

`list`는 인자를 원하는 만큼 받아서, 그 값들로 이루어진 리스트를 반환해요.

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

리스트 앞에 인용 부호 `'`를 붙이면 그대로 데이터로 써요.
안에 있는 것은 아무것도 평가되지 않아요.

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

인용 부호가 없으면 `(1 2 3)`은 숫자 `1`을 프로시저로 호출하려고 하기 때문에 오류가 나요.

인용 부호는 특수 형식 [`quote`][ref-r6rs-quote]를 줄여 쓴 것이고, 이건 [Symbols 개념][concept-symbols]에서 다뤄요.

이 개념에 나오는 프로시저 중 리스트를 바꾸는 것은 없어요. 모두 새 리스트를 반환하거나, 기존 리스트의 일부를 반환해요.

인용한 리스트는 상수라서 `set-car!` 같은 프로시저로 제자리에서 바꿔서는 안 돼요. `set-car!`은 [Association Lists 개념][concept-association-lists]에서 나와요.

리스트에는 다른 리스트를 포함해 온갖 값을 섞어 담을 수 있어요.

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### 앞에 추가하기

`cons`는 원래 리스트를 바꾸지 않고, 맨 앞에 원소를 추가해요.

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

리스트 길이와 상관없이 새 쌍을 하나만 만들기 때문에 빨라요.
새 리스트는 나머지 쌍들을 원래 리스트와 함께 써요.

인자의 순서에 주의해요. 새 원소가 첫 번째로 와요.
첫 번째 인자 자체가 리스트라면, 결과에서는 원소 하나로 들어가요.

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### 리스트 분해하기

리스트에 대해 `car`는 첫 번째 원소를, `cdr`은 리스트의 나머지를 반환해요.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

빈 리스트에는 첫 원소도 나머지도 없어서 `(car '())`와 `(cdr '())`는 오류가 나요.

`car`와 `cdr`을 조합한 이름도 있는데, 오른쪽에서 왼쪽으로 읽어요.
예를 들어 `cadr`은 `cdr`의 `car`, 즉 두 번째 원소를 뜻해요.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RS는 `c`와 `r` 사이에 글자가 최대 네 개까지 들어가는 이름을 정의해요. `cadddr`이 그 예예요.

### 리스트 검사하기

`null?`은 빈 리스트인지 검사하고, `pair?`는 쌍인지 검사해요. 비어 있지 않은 리스트는 모두 쌍이에요.

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?`는 빈 리스트를 포함해 올바른 리스트인지 검사해요.

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()`는 거짓이 아니에요. Scheme에서 거짓은 `#f`뿐이에요.
리스트가 비었는지 확인하려면 `null?`을 써요.

## 리스트를 다루는 프로시저

R6RS에서 가장 유용한 리스트 프로시저 몇 가지를 소개할게요.
대부분은 [기본 라이브러리][ref-r6rs-pairs-lists]에 있고, `member`는 [리스트 유틸리티][ref-r6rs-list-utilities]에 있어요.

`length`는 리스트의 원소 개수를 세요.
리스트 안의 리스트는 원소 하나로 세요.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append`는 여러 리스트를 하나로 이어 붙여요.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse`는 원소 순서를 뒤집은 리스트를 반환해요.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref`는 위치를 지정해 원소를 반환해요. 위치는 0부터 세요.
리스트 끝을 넘어선 위치를 지정하면 오류가 나요.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member`는 리스트에서 값을 찾아요.
찾으면 그 값부터 시작하는 나머지 리스트를 반환하고, 못 찾으면 `#f`를 반환해요.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

비어 있지 않은 리스트는 참으로 취급되기 때문에, `member`의 결과를 `if`나 `cond`의 조건으로 바로 쓸 수 있어요.
꼭 `#t`가 필요하다면 `(if (member x lst) #t #f)`처럼 변환해요.

`member`는 `equal?`로 값을 비교하는데, `equal?`은 숫자, 문자열, 리스트에 모두 쓸 수 있어요.
숫자의 경우 `equal?`은 정확성까지 비교해요. `(= 2 2.0)`이 `#t`여도 `(member 2 '(1.0 2.0 3.0))`은 `#f`예요.
[Equality 개념][concept-equality]에서 `equal?`과, 더 빠른 친척인 `memv`, `memq`를 설명해요.

## 속도

리스트는 앞쪽에서 쓰는 건 빠르고, 뒤쪽에서 쓰는 건 느려요.

- `cons`, `car`, `cdr`, `null?`, `pair?`는 리스트 길이와 상관없이 짧은 시간이 걸려요.
- `length`, `reverse`, `list-ref`, `member`, `append`는 리스트를 따라가며 처리하기 때문에 리스트가 길수록 오래 걸려요.
  `append`는 마지막 리스트를 빼고 모든 리스트를 복사해요.

그래서 보통은 앞에 원소를 추가하면서 리스트를 만들고, 순서가 중요하다면 마지막에 `reverse`로 뒤집어요.

## 더 읽을거리

- [The Scheme Programming Language의 리스트와 쌍][web-tspl-lists].
- Guile 매뉴얼의 [쌍][ref-guile-pairs]과 [리스트][ref-guile-lists].
- 위키백과의 [Cons][wiki-cons].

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
