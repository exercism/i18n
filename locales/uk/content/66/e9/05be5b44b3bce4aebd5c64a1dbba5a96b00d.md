# Докладніше

Більшість мов повертають із функції одне значення.
Щоб повернути кілька, вони складають їх у кортеж, масив або обʼєкт, які потім розпаковує той, хто викликав функцію.

Scheme теж так може, зі списком або парою.
Але вона може й повертати кілька значень напряму, не будуючи структуру даних, щоб їх утримувати.
Значення надходять як окремі значення, і той, хто викликає процедуру, дає кожному з них імʼя.

## Повернення кількох значень

`values` повертає всі свої аргументи як окремі значення:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

У REPL і Guile, і Chez Scheme друкують кожне значення на окремому рядку.
У Guile це має такий вигляд:

```text
$1 = 1
$2 = 4
```

`(values x)` з одним аргументом те саме, що й `x`, а `(values)` без аргументів не повертає жодного значення.

## Отримання кількох значень

Виклик процедури, яка повертає кілька значень, не можна використати там, де потрібне одне значення: скажімо, як аргумент іншої процедури або в `let`.
Натомість R6RS має форми, які їх приймають.

### `let-values`

`let-values` схожа на `let`, але кожне звʼязування містить список імен, по одному на кожне значення:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Звернімо увагу на дужки.
Звʼязування утворюють список, як і в `let`; кожне звʼязування містить список імен і вираз; а самі імена теж записані списком.
Тож одне звʼязування починається з трьох відкритих дужок.

Звʼязувань може бути кілька, і кожне може мати будь-яку кількість імен:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Як і в параметрах `lambda` з [концепції Lambda][concept-lambda], крапка перед останнім іменем збирає решту значень у список, а єдине імʼя без дужок збирає їх усі:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

Кількість імен має збігатися з кількістю значень, якщо тільки немає крапки.
Забагато або замало значень - це помилка і в Guile, і в Chez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` обчислює всі вирази перед тим, як звʼязати будь-які імена, як і `let`.
`let*-values` звʼязує їх по одному, як `let*`, тож пізніші вирази можуть використовувати раніші імена:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` - це базова форма, на якій побудовані всі інші.
Вона приймає дві процедури: *виробника*, який викликає без аргументів, і *споживача*, який викликає зі значеннями, що їх повертає виробник, як аргументами:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

Передати `list` як споживача - швидкий спосіб побачити всі значення, які повертає процедура.
`let-values` зазвичай легше читати, бо імена стоять поряд зі значеннями.

## Вбудовані процедури, що повертають кілька значень

R6RS має кілька таких.
`partition` походить з [концепції Higher-Order Procedures][concept-higher-order-procedures], а `hashtable-entries` - з [концепції Hash Tables][concept-hash-tables].

| Процедура            | Що повертає                                              | Приклад                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | результати `div` і `mod`                                 | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | результати `div0` і `mod0`                               | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | цілий квадратний корінь і те, що залишилося              | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | елементи, що проходять перевірку, і ті, що її не проходять | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | ключі хеш-таблиці та значення в тому самому порядку       | два вектори                  |

`div-and-mod` повертає результати `div` і `mod` з [концепції Numbers][concept-numbers] за один виклик.
Обчислити обидва одразу дешевше, ніж викликати `div` і `mod` окремо.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` повертає найбільше ціле число, квадрат якого не перевищує її аргумент, і різницю:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## Значення чи список?

Коли процедура повертає кілька значень, це підказує читачеві, що вона завжди повертає рівно стільки, і кожне з них має власне призначення.
Список же означає, що їх може бути будь-яка кількість, і всі вони одного типу.

Значення також позбавляють потреби будувати список лише для того, щоб потім його розібрати.

Але значення не можна зберегти, покласти в список чи передати як один аргумент.
Коли результати треба тримати разом, наприклад у таблиці результатів, варто повернути список або запис з [концепції Records][concept-records].

Щоб перетворити значення на список, використаймо `list` як споживача `call-with-values`.
Щоб перетворити список на значення, використаймо `apply` з [концепції Higher-Order Procedures][concept-higher-order-procedures] разом із `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Чим відрізняються Guile і Chez Scheme

R6RS каже, що повертати кілька значень там, де потрібне одне, - помилка, але залишає реалізаціям свободу робити як завгодно.

Guile тихо залишає перше значення, а решту відкидає:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme повідомляє про помилку:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Тож код, який працює в Guile, може не працювати в Chez Scheme.
Не покладаймося на поведінку Guile: приймаймо значення через `let-values` або `call-with-values`.

Посеред тіла, де результат відкидається, кілька значень цілком припустимі в обох реалізаціях:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Поза межами R6RS

`define-values` визначає імʼя для кожного значення на верхньому рівні або на початку тіла:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Вона працює і в Guile, і в Chez Scheme, і входить до R7RS, пізнішої версії стандарту Scheme, але не до R6RS.

`receive` з [SRFI-8][web-srfi-8] звʼязує значення одного виразу:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile потребує перед цим `(use-modules (srfi srfi-8))`, а в Chez Scheme її немає.

## Додаткове читання

- [Control features][ref-r6rs-control] у R6RS, про `values` і `call-with-values`, і [Binding constructs][ref-r6rs-binding] про `let-values` і `let*-values`.
- [Multiple Values][web-tspl-values] у The Scheme Programming Language.
- [Multiple Values][ref-guile-values] у посібнику Guile.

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
