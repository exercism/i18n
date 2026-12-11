# درباره

بیشتر زبان‌ها از یک تابع فقط یک مقدار برمی‌گردانند. برای برگرداندن چند مقدار، آن‌ها را در یک تاپل، آرایه یا شیء می‌بندند و بعد فراخواننده آن‌ها را باز می‌کند.

Scheme هم می‌تواند این کار را با یک لیست یا یک جفت انجام دهد. اما می‌تواند چند مقدار را هم مستقیم برگرداند، بدون اینکه ساختار داده‌ای برای نگه‌داشتن آن‌ها بسازد. مقادیر به‌صورت مقادیر جداگانه می‌رسند و فراخواننده به هرکدام یک اسم می‌دهد.

## برگرداندن چند مقدار

`values` همه‌ی آرگومان‌هایش را به‌صورت مقادیر جداگانه برمی‌گرداند:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

در REPL، هم Guile و هم Chez Scheme هر مقدار را در خط خودش چاپ می‌کنند. در Guile این‌طور به نظر می‌رسند:

```text
$1 = 1
$2 = 4
```

`(values x)` با یک آرگومان همان `x` است و `(values)` بدون آرگومان اصلاً هیچ مقداری برنمی‌گرداند.

## دریافت چند مقدار

فراخوانی رویه‌ای که چند مقدار برمی‌گرداند را نمی‌توان جایی به کار برد که یک مقدار انتظار می‌رود؛ مثلاً به‌عنوان آرگومان یک رویه‌ی دیگر یا در یک `let`. در عوض، R6RS صورت‌هایی دارد که آن‌ها را دریافت می‌کنند.

### `let-values`

`let-values` مثل `let` است، با این تفاوت که هر اتصال یک لیست از اسم‌ها دارد، یکی برای هر مقدار:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

به پرانتزها دقت کنید. اتصال‌ها یک لیست‌اند، مثل `let`؛ هر اتصال یک لیست از اسم‌ها و عبارت است؛ و اسم‌ها هم یک لیست‌اند. پس یک اتصال تکی با سه پرانتز باز شروع می‌شود.

می‌تواند چندین اتصال باشد و هرکدام هر تعداد اسم که بخواهد داشته باشد:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

همان‌طور که در پارامترهای `lambda` در [مفهوم Lambda][concept-lambda] بود، یک نقطه پیش از آخرین اسم، مقادیر باقی‌مانده را در یک لیست جمع می‌کند و یک اسم تکی بدون پرانتز همه را جمع می‌کند:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

تعداد اسم‌ها باید با تعداد مقادیر بخواند، مگر اینکه نقطه باشد. زیاد یا کم بودن مقادیر در هر دو Guile و Chez Scheme خطاست:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` همه‌ی عبارت‌ها را پیش از اتصال هر اسمی محاسبه می‌کند، مثل `let`. `let*-values` آن‌ها را یکی‌یکی متصل می‌کند، مثل `let*`، بنابراین عبارت‌های بعدی می‌توانند از اسم‌های قبلی استفاده کنند:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` صورت پایه‌ای است که بقیه روی آن ساخته شده‌اند. دو رویه می‌گیرد: یک *تولیدکننده* که آن را بدون آرگومان فراخوانی می‌کند، و یک *مصرف‌کننده* که آن را با مقادیر برگشتی تولیدکننده، به‌عنوان آرگومان فراخوانی می‌کند:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

دادن `list` به‌عنوان مصرف‌کننده راهی سریع برای دیدن همه‌ی مقادیری است که یک رویه برمی‌گرداند. `let-values` معمولاً خواناتر است، چون اسم‌ها کنار مقادیر می‌نشینند.

## رویه‌های توکار که چند مقدار برمی‌گردانند

R6RS چند مورد از آن‌ها را دارد. `partition` از [مفهوم رویه‌های مرتبه‌بالا][concept-higher-order-procedures] می‌آید و `hashtable-entries` از [مفهوم جدول‌های هش][concept-hash-tables].

| رویه                 | خروجی                                                     | مثال                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | نتایج `div` و `mod`                                       | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | نتایج `div0` و `mod0`                                     | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | ریشه‌ی دوم صحیح، و آنچه باقی می‌ماند                        | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | عنصرهایی که در یک آزمون قبول می‌شوند و آن‌هایی که رد می‌شوند  | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | کلیدهای یک جدول هش و مقادیر به همان ترتیب                  | دو بردار                  |

`div-and-mod` نتایج `div` و `mod` را از [مفهوم اعداد][concept-numbers] در یک فراخوانی برمی‌گرداند. محاسبه‌ی هر دو با هم از فراخوانی جداگانه‌ی `div` و `mod` کم‌هزینه‌تر است.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` بزرگ‌ترین عدد صحیحی را برمی‌گرداند که مربعش از آرگومانش بیشتر نباشد، به‌همراه تفاضل:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## مقدار یا لیست؟

برگرداندن چند مقدار به خواننده می‌گوید که رویه همیشه دقیقاً همان تعداد را برمی‌گرداند، هرکدام با معنای خودش. یک لیست می‌گوید که ممکن است هر تعدادی باشند، همه از یک نوع.

مقادیر همچنین از ساختن لیستی که فقط دوباره باز شود جلوگیری می‌کنند.

اما مقادیر را نمی‌توان ذخیره کرد، در یک لیست گذاشت یا به‌عنوان یک آرگومان منتقل کرد. وقتی نتایج باید کنار هم نگه داشته شوند، مثلاً در یک جدول نتایج، یک لیست یا یک رکورد برگردانید، از [مفهوم رکوردها][concept-records].

برای تبدیل مقادیر به یک لیست، از `list` به‌عنوان مصرف‌کننده‌ی `call-with-values` استفاده کنید. برای تبدیل یک لیست به مقادیر، از `apply` از [مفهوم رویه‌های مرتبه‌بالا][concept-higher-order-procedures] همراه با `values` استفاده کنید:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## تفاوت Guile و Chez Scheme

R6RS می‌گوید برگرداندن چند مقدار جایی که یک مقدار انتظار می‌رود خطاست، اما پیاده‌سازی‌ها را آزاد می‌گذارد که هر کاری خواستند بکنند.

Guile بی‌سروصدا اولین مقدار را نگه می‌دارد و بقیه را دور می‌ریزد:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme خطا گزارش می‌کند:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

پس کدی که در Guile اجرا می‌شود ممکن است در Chez Scheme شکست بخورد. به رفتار Guile تکیه نکنید: مقادیر را با `let-values` یا `call-with-values` دریافت کنید.

در میانه‌ی یک بدنه، جایی که نتیجه دور ریخته می‌شود، چند مقدار در هر دو اشکالی ندارد:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## فراتر از R6RS

`define-values` برای هر مقدار یک اسم تعریف می‌کند، در سطح بالا یا در ابتدای یک بدنه:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

در هر دو Guile و Chez Scheme کار می‌کند و بخشی از R7RS است، نسخه‌ی بعدی استاندارد Scheme، اما نه بخشی از R6RS.

`receive` از [SRFI-8][web-srfi-8] مقادیر یک عبارت تکی را متصل می‌کند:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile پیش از آن به `(use-modules (srfi srfi-8))` نیاز دارد و Chez Scheme آن را ندارد.

## مطالعه‌ی بیشتر

- [ویژگی‌های کنترل][ref-r6rs-control] در R6RS، برای `values` و `call-with-values`، و [ساختارهای اتصال][ref-r6rs-binding] برای `let-values` و `let*-values`.
- [Multiple Values][web-tspl-values] در The Scheme Programming Language.
- [Multiple Values][ref-guile-values] در دفترچه‌ی راهنمای Guile.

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
