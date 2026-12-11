# نبذة

تُرجع معظم اللغات قيمة واحدة من الدالة.
ولإرجاع عدة قيم، تحزمها في `tuple` أو مصفوفة أو كائن، ثم يفكّها المستدعي.

تستطيع Scheme فعل ذلك أيضًا، بقائمة أو زوج.
لكنها تستطيع أيضًا إرجاع عدة قيم مباشرة، دون بناء بنية بيانات لحملها.
تصل القيم كقيم منفصلة، ويعطي المستدعي كل واحدة منها اسمًا.

## إرجاع عدة قيم

تُرجع `values` جميع وسائطها، كقيم منفصلة:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

في REPL، تطبع كل من Guile وChez Scheme كل قيمة في سطر مستقل.
في Guile، تبدو هكذا:

```text
$1 = 1
$2 = 4
```

`(values x)` بوسيط واحد مثل `x`، و`(values)` بلا وسائط لا تُرجع أي قيم على الإطلاق.

## استقبال عدة قيم

لا يمكن استخدام استدعاء إجراء يُرجع عدة قيم حيث تُتوقع قيمة واحدة، كوسيط لإجراء آخر مثلًا، أو داخل `let`.
بدلًا من ذلك، توفّر R6RS صيغًا تستقبلها.

### `let-values`

`let-values` مثل `let`، لكن لكل ارتباط قائمة من الأسماء، اسم لكل قيمة:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

انتبه إلى الأقواس الهلالية.
الارتباطات قائمة، كما في `let`؛ وكل ارتباط قائمة من الأسماء والتعبير؛ والأسماء أيضًا قائمة.
لذا يبدأ الارتباط الواحد بثلاثة أقواس هلالية فتح.

يمكن أن يكون هناك عدة ارتباطات، ولكل منها أي عدد من الأسماء:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

كما في معاملات `lambda`، من [مفهوم Lambda][concept-lambda]، تجمع نقطة قبل الاسم الأخير القيم المتبقية في قائمة، ويجمع اسم واحد بلا أقواس هلالية كل القيم:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

يجب أن يطابق عدد الأسماء عدد القيم، إلا إذا وُجدت نقطة.
كثرة القيم أو قلّتها خطأ، في كل من Guile وChez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

يحسب `let-values` جميع التعبيرات قبل ارتباط أي أسماء، مثل `let`.
أما `let*-values` فيربطها واحدًا تلو الآخر، مثل `let*`، فيمكن للتعبيرات اللاحقة استخدام الأسماء السابقة:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` هي الصيغة الأساسية التي تُبنى عليها الأخريات.
تأخذ إجراءين: *منتجًا* تستدعيه بلا وسائط، و*مستهلكًا* تستدعيه بالقيم التي يُرجعها المنتج، كوسائط:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

تمرير `list` كمستهلك أسلوب سريع لرؤية كل قيمة يُرجعها إجراء.
وعادةً ما تكون `let-values` أسهل للقراءة، لأن الأسماء تجاور القيم.

## إجراءات مدمجة تُرجع عدة قيم

لدى R6RS عدد قليل منها.
يأتي `partition` من [مفهوم الإجراءات عالية الرتبة][concept-higher-order-procedures]، ويأتي `hashtable-entries` من [مفهوم جداول التجزئة][concept-hash-tables].

| الإجراء              | ما تُرجعه                                                 | المثال                         |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | نتائج `div` و`mod`                                        | `(div-and-mod 17 5)` → 3، 2    |
| `div0-and-mod0`      | نتائج `div0` و`mod0`                                      | `(div0-and-mod0 17 5)` → 3، 2  |
| `exact-integer-sqrt` | الجذر التربيعي الصحيح، وما يتبقى                          | `(exact-integer-sqrt 17)` → 4، 1 |
| `partition`          | العناصر التي تجتاز اختبارًا، وتلك التي تفشل فيه            | `(partition even? '(1 2 3))` → `(2)`، `(1 3)` |
| `hashtable-entries`  | مفاتيح جدول تجزئة، والقيم بالترتيب نفسه                    | متجهان                         |

تُرجع `div-and-mod` نتائج `div` و`mod`، من [مفهوم الأعداد][concept-numbers]، في استدعاء واحد.
وحساب كليهما دفعة واحدة أقل كلفة من استدعاء `div` و`mod` منفصلين.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

تُرجع `exact-integer-sqrt` أكبر عدد صحيح مربعه لا يتجاوز وسيطها، والفرق:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## قيم أم قائمة؟

إرجاع عدة قيم يخبر القارئ بأن الإجراء يُرجع دائمًا هذا العدد بالضبط، ولكل قيمة معناها الخاص.
أما القائمة فتدل على أن العدد قد يكون أي عدد، وأن جميع العناصر من النوع نفسه.

كذلك تتجنب القيم بناء قائمة فقط لتفكيكها مرة أخرى.

لكن القيم لا يمكن تخزينها، ولا وضعها في قائمة، ولا تمريرها كوسيط واحد.
وعندما تحتاج النتائج إلى البقاء معًا، كما في جدول نتائج، فأرجع قائمة أو سجلًا، من [مفهوم السجلات][concept-records].

لتحويل القيم إلى قائمة، استخدم `list` كمستهلك لـ `call-with-values`.
ولتحويل قائمة إلى قيم، استخدم `apply`، من [مفهوم الإجراءات عالية الرتبة][concept-higher-order-procedures]، مع `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## أين تختلف Guile وChez Scheme

تقول R6RS إن إرجاع عدة قيم حيث تُتوقع قيمة واحدة خطأ، لكنها تترك للتطبيقات الحرية في فعل ما تشاء.

تحتفظ Guile بهدوء بالقيمة الأولى، وتتجاهل الباقي:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

وتُبلّغ Chez Scheme عن خطأ:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

لذا قد يفشل الكود الذي يعمل في Guile في Chez Scheme.
لا تعتمد على سلوك Guile: استقبل القيم بـ `let-values` أو `call-with-values`.

وفي منتصف جسم الإجراء، حيث تُهمل النتيجة، تكون عدة قيم مقبولة في كليهما:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## ما بعد R6RS

يعرّف `define-values` اسمًا لكل قيمة، على المستوى الأعلى أو في بداية جسم الإجراء:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

يعمل في كل من Guile وChez Scheme، وهو جزء من R7RS، نسخة لاحقة من معيار Scheme، لكنه ليس جزءًا من R6RS.

أما `receive`، من [SRFI-8][web-srfi-8]، فيربط قيم تعبير واحد:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

تحتاج Guile إلى `(use-modules (srfi srfi-8))` قبله، ولا تملكه Chez Scheme.

## قراءات إضافية

- [ميزات التحكم][ref-r6rs-control] في R6RS، من أجل `values` و`call-with-values`، و[صيغ الارتباط][ref-r6rs-binding] من أجل `let-values` و`let*-values`.
- [قيم متعددة][web-tspl-values] في The Scheme Programming Language.
- [قيم متعددة][ref-guile-values] في دليل Guile.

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
