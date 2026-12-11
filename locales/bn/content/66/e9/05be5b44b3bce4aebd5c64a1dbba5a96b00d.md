# পরিচিতি

বেশিরভাগ ভাষায় একটি ফাংশন একটি মান রিটার্ন করে।
একাধিক মান রিটার্ন করতে তারা সেগুলো একটি টিউপল, একটি অ্যারে বা একটি অবজেক্টে ভরে দেয়, তারপর কলকারী সেগুলো আনপ্যাক করে।

স্কিমও তা করতে পারে, লিস্ট বা পেয়ার দিয়ে।
কিন্তু এটি সরাসরি একাধিক মানও রিটার্ন করতে পারে, সেগুলো ধরে রাখার জন্য কোনো ডেটা স্ট্রাকচার বানানো ছাড়াই।
মানগুলো আলাদা আলাদা মান হিসেবে আসে, আর কলকারী প্রতিটিকে একটি নাম দেয়।

## একাধিক মান রিটার্ন করা

`values` তার সব আর্গুমেন্টকে আলাদা আলাদা মান হিসেবে রিটার্ন করে:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

REPL-এ Guile আর Chez Scheme দুটোই প্রতিটি মান আলাদা লাইনে প্রিন্ট করে।
Guile-এ সেগুলো দেখতে এমন:

```text
$1 = 1
$2 = 4
```

একটি আর্গুমেন্ট নিয়ে `(values x)` হলো `x`-এর সমান, আর কোনো আর্গুমেন্ট ছাড়া `(values)` একেবারেই কোনো মান রিটার্ন করে না।

## একাধিক মান গ্রহণ করা

যে প্রসিডিউর কল একাধিক মান রিটার্ন করে, তাকে সেখানে ব্যবহার করা যায় না যেখানে একটি মান প্রত্যাশিত, যেমন অন্য কোনো প্রসিডিউরের আর্গুমেন্ট হিসেবে, বা `let`-এ।
তার বদলে R6RS-এ এমন ফর্ম আছে যেগুলো সেগুলো গ্রহণ করে।

### `let-values`

`let-values` হলো `let`-এর মতো, তবে প্রতিটি বাইন্ডিংয়ে নামের একটি লিস্ট থাকে, প্রতিটি মানের জন্য একটি করে:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

বন্ধনীগুলো খেয়াল করুন।
বাইন্ডিংগুলো একটি লিস্ট, `let`-এর মতোই; প্রতিটি বাইন্ডিং হলো নামগুলো ও এক্সপ্রেশন নিয়ে একটি লিস্ট; আর নামগুলোও একটি লিস্ট।
তাই একটি মাত্র বাইন্ডিংও তিনটি খোলা বন্ধনী দিয়ে শুরু হয়।

একাধিক বাইন্ডিং থাকতে পারে, আর প্রতিটিতে যেকোনো সংখ্যক নাম থাকতে পারে:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

[Lambda ধারণা][concept-lambda] থেকে জানা `lambda`-এর প্যারামিটারগুলোর মতোই, শেষ নামের আগে একটি ডট বাকি মানগুলোকে একটি লিস্টে জড়ো করে, আর বন্ধনী ছাড়া একটি একক নাম সেগুলো সবগুলোকে জড়ো করে:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

ডট না থাকলে নামের সংখ্যা অবশ্যই মানের সংখ্যার সাথে মিলতে হবে।
Guile আর Chez Scheme, দুটোতেই বেশি বা কম মান হলে সেটি একটি এরর:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` কোনো নাম বাইন্ড করার আগেই সব এক্সপ্রেশন হিসাব করে নেয়, `let`-এর মতোই।
`let*-values` সেগুলো একে একে বাইন্ড করে, `let*`-এর মতোই, তাই পরের এক্সপ্রেশনগুলো আগের নামগুলো ব্যবহার করতে পারে:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` হলো সেই মৌলিক ফর্ম যার ওপর বাকিগুলো তৈরি।
এটি দুটি প্রসিডিউর নেয়: একটি *প্রোডিউসার*, যাকে এটি কোনো আর্গুমেন্ট ছাড়াই কল করে, আর একটি *কনজিউমার*, যাকে এটি প্রোডিউসার যে মানগুলো রিটার্ন করে সেগুলো আর্গুমেন্ট হিসেবে দিয়ে কল করে:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

কনজিউমার হিসেবে `list` পাস করা হলো একটি প্রসিডিউর যে সব মান রিটার্ন করে সেগুলো দেখার একটি দ্রুত উপায়।
সাধারণত `let-values` পড়তে সহজ, কারণ নামগুলো মানের পাশেই বসে থাকে।

## একাধিক মান রিটার্ন করে এমন বিল্ট-ইন প্রসিডিউর

R6RS-এ এমন কয়েকটি আছে।
`partition` এসেছে [Higher-Order Procedures ধারণা][concept-higher-order-procedures] থেকে, আর `hashtable-entries` এসেছে [Hash Tables ধারণা][concept-hash-tables] থেকে।

| প্রসিডিউর            | যা রিটার্ন করে                                          | উদাহরণ                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | `div` ও `mod`-এর ফলাফল                                   | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | `div0` ও `mod0`-এর ফলাফল                                 | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | পূর্ণ বর্গমূল, আর যা অবশিষ্ট থাকে                          | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | একটি পরীক্ষায় উত্তীর্ণ এলিমেন্টগুলো, আর যেগুলো উত্তীর্ণ হয় না | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | একটি হ্যাশ টেবিলের কী (key)গুলো, আর একই ক্রমে মানগুলো       | দুটি ভেক্টর                  |

`div-and-mod` এক কলেই [Numbers ধারণা][concept-numbers] থেকে জানা `div` ও `mod`-এর ফলাফল রিটার্ন করে।
দুটো একসাথে হিসাব করা আলাদা করে `div` ও `mod` কল করার চেয়ে সস্তা।

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` এমন বৃহত্তম পূর্ণসংখ্যা রিটার্ন করে যার বর্গ তার আর্গুমেন্টের চেয়ে বেশি নয়, আর সাথে পার্থক্যটিও:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## মান, নাকি লিস্ট?

একাধিক মান রিটার্ন করা পাঠককে জানায় যে প্রসিডিউরটি সবসময় ঠিক ততগুলোই মান রিটার্ন করে, প্রতিটির আলাদা আলাদা অর্থ আছে।
লিস্ট বলে যে সংখ্যাটি যেকোনো হতে পারে, সবগুলো একই ধরনের।

মান ব্যবহার করলে শুধু ভেঙে ফেলার জন্যই একটি লিস্ট বানানোও এড়ানো যায়।

কিন্তু মান সংরক্ষণ করা যায় না, লিস্টে রাখা যায় না, বা একটিমাত্র আর্গুমেন্ট হিসেবে পাঠানো যায় না।
ফলাফলগুলো যখন একসাথে রাখতে হয়, যেমন ফলাফলের একটি টেবিলে, তখন একটি লিস্ট বা একটি রেকর্ড রিটার্ন করুন, [Records ধারণা][concept-records] থেকে।

মানকে লিস্টে রূপান্তর করতে `call-with-values`-এর কনজিউমার হিসেবে `list` ব্যবহার করুন।
লিস্টকে মানে রূপান্তর করতে [Higher-Order Procedures ধারণা][concept-higher-order-procedures] থেকে `apply` ব্যবহার করুন, `values`-এর সাথে:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## যেখানে Guile ও Chez Scheme আলাদা

R6RS বলে, যেখানে একটি মান প্রত্যাশিত সেখানে একাধিক মান রিটার্ন করা একটি এরর, তবে ইমপ্লিমেন্টেশনগুলো কী করবে তা তাদের ইচ্ছাধীন ছেড়ে দেয়।

Guile চুপচাপ প্রথম মানটি রেখে দেয়, আর বাকিগুলো ফেলে দেয়:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme একটি এরর জানায়:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

তাই Guile-এ যে কোড রান করে, সেটি Chez Scheme-এ ব্যর্থ হতে পারে।
Guile-এর এই আচরণের ওপর ভরসা করবেন না: `let-values` বা `call-with-values` দিয়ে মানগুলো গ্রহণ করুন।

কোনো বডির মাঝখানে, যেখানে ফলাফল ফেলে দেওয়া হয়, সেখানে একাধিক মান দুটোতেই ঠিক আছে:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## R6RS-এর বাইরে

`define-values` প্রতিটি মানের জন্য একটি নাম ডিফাইন করে, টপ লেভেলে বা কোনো বডির শুরুতে:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

এটি Guile ও Chez Scheme দুটোতেই কাজ করে, আর এটি R7RS-এর অংশ, যা Scheme স্ট্যান্ডার্ডের পরবর্তী সংস্করণ, কিন্তু R6RS-এর অংশ নয়।

[SRFI-8][web-srfi-8] থেকে `receive` একটি মাত্র এক্সপ্রেশনের মানগুলো বাইন্ড করে:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile-এ এর আগে `(use-modules (srfi srfi-8))` লাগে, আর Chez Scheme-এ এটি নেই।

## আরও পড়া

- R6RS-এ [Control features][ref-r6rs-control], `values` ও `call-with-values`-এর জন্য, আর [Binding constructs][ref-r6rs-binding], `let-values` ও `let*-values`-এর জন্য।
- The Scheme Programming Language বইয়ে [Multiple Values][web-tspl-values]।
- Guile ম্যানুয়ালে [Multiple Values][ref-guile-values]।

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
