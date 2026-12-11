# 개요

대부분의 언어는 함수에서 값을 하나만 반환해요. 여러 값을 반환하려면 튜플이나 배열, 객체에 담아서 반환하고, 호출하는 쪽에서 그것을 다시 풀어요.

Scheme도 리스트나 페어로 그렇게 할 수 있어요. 하지만 값을 담을 자료 구조를 만들지 않고도 여러 값을 곧바로 반환할 수 있어요. 값들은 각각 별개의 값으로 도착하고, 호출하는 쪽에서 각각에 이름을 붙여요.

## 여러 값 반환하기

`values`는 인자로 받은 값을 모두 별개의 값으로 반환해요:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

REPL에서는 Guile과 Chez Scheme 모두 각 값을 한 줄에 하나씩 출력해요. Guile에서는 이렇게 보여요:

```text
$1 = 1
$2 = 4
```

인자가 하나인 `(values x)`는 `x`와 같고, 인자가 없는 `(values)`는 아무 값도 반환하지 않아요.

## 여러 값 받기

여러 값을 반환하는 프로시저 호출은 값 하나를 기대하는 자리에 쓸 수 없어요. 다른 프로시저의 인자라든지, `let` 안이라든지요. 대신 R6RS에는 그것을 받는 형식들이 있어요.

### `let-values`

`let-values`는 `let`과 비슷하지만, 각 바인딩에 이름 목록이 있고, 그 이름이 값마다 하나씩 대응해요:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

괄호를 잘 봐요. 바인딩은 `let`에서처럼 목록이고, 각 바인딩은 이름들과 식으로 이루어진 목록이며, 이름들도 목록이에요. 그래서 바인딩이 하나뿐이어도 여는 괄호 세 개로 시작해요.

바인딩은 여러 개일 수 있고, 각 바인딩은 이름을 몇 개든 가질 수 있어요:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

[Lambda 개념][concept-lambda]에서 본 `lambda`의 매개변수처럼, 마지막 이름 앞에 점을 찍으면 나머지 값들을 리스트로 모으고, 괄호 없이 이름 하나만 쓰면 모든 값을 모아요:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

점이 없는 한, 이름의 개수는 값의 개수와 같아야 해요. 값이 너무 많거나 적으면 Guile과 Chez Scheme 모두 오류예요:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values`는 `let`처럼 이름을 하나도 바인딩하기 전에 모든 식을 먼저 계산해요. `let*-values`는 `let*`처럼 하나씩 바인딩하므로, 뒤에 오는 식에서 앞의 이름을 쓸 수 있어요:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values`는 다른 형식들이 그 위에 만들어진 기본 형식이에요. 프로시저 두 개를 받아요. 하나는 *생산자*로, 인자 없이 호출하고, 다른 하나는 *소비자*로, 생산자가 반환한 값들을 인자로 해서 호출해요:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

소비자로 `list`를 넘기면 프로시저가 반환하는 모든 값을 빠르게 확인할 수 있어요. 보통은 `let-values`가 읽기 더 쉬운데, 이름이 값 바로 옆에 있기 때문이에요.

## 여러 값을 반환하는 내장 프로시저

R6RS에는 이런 프로시저가 몇 개 있어요. `partition`은 [고차 프로시저 개념][concept-higher-order-procedures]에, `hashtable-entries`는 [해시 테이블 개념][concept-hash-tables]에 나와요.

| 프로시저             | 반환값                                                   | 예시                           |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | `div`와 `mod`의 결과                                     | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | `div0`와 `mod0`의 결과                                   | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | 제곱근의 정수 부분과 남는 값                             | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | 검사를 통과한 원소와 통과하지 못한 원소                  | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | 해시 테이블의 키와, 같은 순서의 값들                     | 두 개의 벡터                   |

`div-and-mod`는 [숫자 개념][concept-numbers]에 나오는 `div`와 `mod`의 결과를 한 번의 호출로 반환해요. 둘을 한꺼번에 계산하는 편이 `div`와 `mod`를 따로 호출하는 것보다 비용이 적어요.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt`는 제곱이 인자보다 크지 않은 가장 큰 정수와 그 차이를 반환해요:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## 값일까요, 리스트일까요?

여러 값을 반환하면 이 프로시저는 항상 정확히 그 개수만큼, 각각 저마다의 의미를 지닌 값을 반환한다는 것을 읽는 사람에게 알려 줘요. 리스트는 개수에 제한이 없고 모두 같은 종류의 값이라는 뜻이에요.

값을 쓰면 리스트를 만들었다가 다시 뜯어내는 일도 없어요.

하지만 값들은 저장할 수도, 리스트에 넣을 수도, 하나의 인자로 넘길 수도 없어요. 결과를 표처럼 함께 묶어 둘 필요가 있다면 [레코드 개념][concept-records]에 나오는 리스트나 레코드를 반환해요.

값들을 리스트로 바꾸려면 `call-with-values`의 소비자로 `list`를 써요. 리스트를 값들로 바꾸려면 [고차 프로시저 개념][concept-higher-order-procedures]에 나오는 `apply`를 `values`와 함께 써요:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Guile과 Chez Scheme이 다른 점

R6RS는 값 하나를 기대하는 자리에서 여러 값을 반환하는 것은 오류라고 정하면서도, 구현체가 각자 원하는 대로 하도록 남겨 두었어요.

Guile은 조용히 첫 번째 값만 남기고 나머지는 버려요:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme은 오류를 보고해요:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

그래서 Guile에서 돌아가는 코드가 Chez Scheme에서는 실패할 수 있어요. Guile의 동작에 기대지 말고, `let-values`나 `call-with-values`로 값을 받아요.

본문 중간에서 결과를 버리는 자리라면, 둘 다 여러 값을 써도 괜찮아요:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## R6RS를 넘어서

`define-values`는 최상위에서든 본문의 시작에서든 값마다 이름을 정의해요:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Guile과 Chez Scheme 모두에서 동작하고, Scheme 표준의 이후 버전인 R7RS에는 들어 있지만 R6RS에는 없어요.

[SRFI-8][web-srfi-8]에 나오는 `receive`는 식 하나의 값들을 바인딩해요:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile에서는 그 전에 `(use-modules (srfi srfi-8))`가 필요하고, Chez Scheme에는 아예 없어요.

## 더 읽어보기

- R6RS의 [제어 기능][ref-r6rs-control]에서 `values`와 `call-with-values`를, [바인딩 구문][ref-r6rs-binding]에서 `let-values`와 `let*-values`를 볼 수 있어요.
- The Scheme Programming Language의 [Multiple Values][web-tspl-values].
- Guile 매뉴얼의 [Multiple Values][ref-guile-values].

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
