# परिचय

अधिकतर भाषाएँ किसी फंक्शन से एक वैल्यू लौटाती हैं।
कई वैल्यू लौटाने के लिए वे उन्हें टपल, ऐरे या ऑब्जेक्ट में पैक करती हैं, और फिर कॉल करने वाला उन्हें खोलकर अलग कर लेता है।

Scheme भी ऐसा कर सकती है, किसी लिस्ट या पेयर से।
लेकिन यह कई वैल्यू सीधे भी लौटा सकती है, उन्हें रखने के लिए कोई डेटा स्ट्रक्चर बनाए बिना।
वैल्यू अलग-अलग वैल्यू के रूप में आती हैं, और कॉल करने वाला हर वैल्यू को एक नाम देता है।

## कई वैल्यू लौटाना

`values` अपने सारे आर्गुमेंट अलग-अलग वैल्यू के रूप में लौटाता है:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

REPL पर Guile और Chez Scheme दोनों हर वैल्यू को अपनी अलग लाइन पर दिखाते हैं।
Guile में वे ऐसी दिखती हैं:

```text
$1 = 1
$2 = 4
```

एक आर्गुमेंट वाला `(values x)` `x` के बराबर है, और बिना आर्गुमेंट वाला `(values)` कोई भी वैल्यू नहीं लौटाता।

## कई वैल्यू प्राप्त करना

जो प्रोसीजर कॉल कई वैल्यू लौटाता है, उसे ऐसी जगह इस्तेमाल नहीं किया जा सकता जहाँ एक ही वैल्यू की अपेक्षा होती है, जैसे किसी दूसरे प्रोसीजर को आर्गुमेंट के रूप में, या किसी `let` में।
इसके बजाय R6RS में ऐसे फॉर्म हैं जो उन्हें प्राप्त करते हैं।

### `let-values`

`let-values` `let` जैसा है, लेकिन इसमें हर बाइंडिंग में नामों की एक लिस्ट होती है, हर वैल्यू के लिए एक नाम:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

ब्रैकेटों पर ध्यान दीजिए।
बाइंडिंग एक लिस्ट के रूप में होती हैं, जैसे `let` में; हर बाइंडिंग नामों और एक्सप्रेशन की एक लिस्ट है; और नाम भी एक लिस्ट हैं।
इसलिए एक अकेली बाइंडिंग तीन खुलने वाले ब्रैकेटों से शुरू होती है।

कई बाइंडिंग हो सकती हैं, और हर एक में कितने भी नाम हो सकते हैं:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

जैसे [लैम्ब्डा कॉन्सेप्ट][concept-lambda] में `lambda` के पैरामीटर होते हैं, वैसे ही अंतिम नाम से पहले एक बिंदु बाकी वैल्यू को एक लिस्ट में इकट्ठा कर देता है, और बिना ब्रैकेट वाला अकेला नाम उन सबको इकट्ठा कर लेता है:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

नामों की संख्या वैल्यू की संख्या से मेल खानी चाहिए, जब तक कि बिंदु न हो।
Guile और Chez Scheme दोनों में बहुत ज़्यादा या बहुत कम वैल्यू होना एक एरर है:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` किसी भी नाम को बाइंड करने से पहले सारे एक्सप्रेशन निकाल लेता है, जैसे `let`।
`let*-values` उन्हें एक-एक करके बाइंड करता है, जैसे `let*`, इसलिए बाद के एक्सप्रेशन पहले के नाम इस्तेमाल कर सकते हैं:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` वह बुनियादी फॉर्म है जिस पर बाकी फॉर्म बने हैं।
यह दो प्रोसीजर लेता है: एक *प्रोड्यूसर*, जिसे यह बिना आर्गुमेंट के कॉल करता है, और एक *कंज्यूमर*, जिसे यह प्रोड्यूसर द्वारा लौटाई गई वैल्यू के साथ आर्गुमेंट के रूप में कॉल करता है:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

कंज्यूमर के रूप में `list` देना किसी प्रोसीजर द्वारा लौटाई जाने वाली हर वैल्यू देखने का तेज़ तरीका है।
`let-values` आम तौर पर पढ़ने में आसान होता है, क्योंकि नाम वैल्यू के ठीक बगल में होते हैं।

## कई वैल्यू लौटाने वाले बिल्ट-इन प्रोसीजर

R6RS में ऐसे कुछ प्रोसीजर हैं।
`partition` [हायर-ऑर्डर प्रोसीजर कॉन्सेप्ट][concept-higher-order-procedures] से आता है, और `hashtable-entries` [हैश टेबल कॉन्सेप्ट][concept-hash-tables] से।

| प्रोसीजर            | क्या लौटाता है                                                  | उदाहरण                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | `div` और `mod` के परिणाम                           | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | `div0` और `mod0` के परिणाम                         | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | पूर्णांक वर्गमूल, और जो बच जाता है             | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | टेस्ट पास करने वाले एलिमेंट, और जो उसे पास नहीं करते    | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | हैश टेबल की सभी की, और उसी क्रम में वैल्यू | दो वेक्टर                  |

`div-and-mod` एक ही कॉल में `div` और `mod` के परिणाम लौटाता है, जो [संख्या कॉन्सेप्ट][concept-numbers] से आते हैं।
दोनों को एक साथ निकालना `div` और `mod` को अलग-अलग कॉल करने से कम खर्चीला है।

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` वह सबसे बड़ा पूर्णांक लौटाता है जिसका वर्ग उसके आर्गुमेंट से बड़ा नहीं होता, और उनका अंतर:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## वैल्यू या लिस्ट?

कई वैल्यू लौटाना पढ़ने वाले को बताता है कि प्रोसीजर हमेशा ठीक उतनी ही वैल्यू लौटाता है, और हर वैल्यू का अपना अर्थ होता है।
लिस्ट यह बताती है कि संख्या कितनी भी हो सकती है, और सभी एक ही तरह की होंगी।

वैल्यू इस्तेमाल करने से सिर्फ लिस्ट बनाकर उसे फिर से खोलने की ज़रूरत भी नहीं पड़ती।

लेकिन वैल्यू को संग्रहीत नहीं किया जा सकता, लिस्ट में नहीं रखा जा सकता, और न ही एक आर्गुमेंट के रूप में आगे भेजा जा सकता।
जब परिणामों को साथ रखना हो, जैसे परिणामों की तालिका में, तो लिस्ट या रिकॉर्ड लौटाइए, जिसका वर्णन [रिकॉर्ड कॉन्सेप्ट][concept-records] में है।

वैल्यू को लिस्ट में बदलने के लिए `call-with-values` के कंज्यूमर के रूप में `list` इस्तेमाल कीजिए।
लिस्ट को वैल्यू में बदलने के लिए [हायर-ऑर्डर प्रोसीजर कॉन्सेप्ट][concept-higher-order-procedures] वाले `apply` को `values` के साथ इस्तेमाल कीजिए:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Guile और Chez Scheme में कहाँ अंतर है

R6RS कहता है कि जहाँ एक वैल्यू की अपेक्षा होती है वहाँ कई वैल्यू लौटाना एरर है, लेकिन इम्प्लीमेंटेशन को जो चाहें करने की छूट देता है।

Guile चुपचाप पहली वैल्यू रख लेता है और बाकी छोड़ देता है:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme एरर देता है:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

इसलिए जो कोड Guile में चलता है वह Chez Scheme में फेल हो सकता है।
Guile के व्यवहार पर भरोसा न कीजिए: वैल्यू को `let-values` या `call-with-values` से प्राप्त कीजिए।

किसी बॉडी के बीच में, जहाँ परिणाम फेंक दिया जाता है, दोनों में कई वैल्यू ठीक हैं:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## R6RS से आगे

`define-values` हर वैल्यू के लिए एक नाम परिभाषित करता है, टॉप लेवल पर या किसी बॉडी की शुरुआत में:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

यह Guile और Chez Scheme दोनों में काम करता है, और Scheme स्टैंडर्ड के बाद के संस्करण R7RS का हिस्सा है, लेकिन R6RS का नहीं।

[SRFI-8][web-srfi-8] से आने वाला `receive` एक ही एक्सप्रेशन की वैल्यू को बाइंड करता है:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile में इससे पहले `(use-modules (srfi srfi-8))` चाहिए, और Chez Scheme में यह नहीं है।

## आगे पढ़ने के लिए

- R6RS में `values` और `call-with-values` के लिए [कंट्रोल फीचर्स][ref-r6rs-control], और `let-values` तथा `let*-values` के लिए [बाइंडिंग कंस्ट्रक्ट्स][ref-r6rs-binding]।
- The Scheme Programming Language में [कई वैल्यू][web-tspl-values]।
- Guile मैनुअल में [कई वैल्यू][ref-guile-values]।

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
