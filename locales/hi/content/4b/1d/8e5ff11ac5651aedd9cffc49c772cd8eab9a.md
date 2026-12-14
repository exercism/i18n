# विवरण

एक प्रोसीजर दूसरे प्रोसीजर को आर्गुमेंट के रूप में ले सकता है और उसे कॉल कर सकता है। इससे एक ही प्रोसीजर कई तरीकों से काम कर सकता है: किसी भी फंक्शन को ऐरे के हर एलिमेंट पर लागू करना, किसी भी टेस्ट को पास करने वाले एलिमेंट गिनना, या किसी भी वक्र के नीचे का क्षेत्रफल निकालना।

Python, JavaScript और Julia जैसी भाषाएँ फंक्शन को वैल्यू की तरह मानती हैं। ऐसी वैल्यू वेरिएबलो में रखी जा सकती हैं, दूसरे फंक्शन से लौटाई जा सकती हैं, और मौके पर अनाम फंक्शन या लैम्ब्डा के रूप में लिखी जा सकती हैं। Fortran में ये सुविधाएँ सीमित हैं:

- प्रोसीजर को आर्गुमेंट के रूप में पास किया जा सकता है, और इसी विषय को यह कॉन्सेप्ट समझाता है;
- अनाम फंक्शन या लैम्ब्डा नहीं होते, इसलिए जो भी प्रोसीजर पास किया जाता है, उसे सामान्य तरीके से लिखना और नाम देना पड़ता है;
- प्रोसीजर दूसरा प्रोसीजर नहीं लौटा सकता। किसी प्रोसीजर को रखने वाले वेरिएबल के सबसे करीब की चीज़ *प्रोसीजर पॉइंटर* है, जो इस सिलेबस में शामिल नहीं है।

इस वजह से Fortran के प्रोसीजर आर्गुमेंट C के फंक्शन पॉइंटर के ज़्यादा करीब हैं, Python के फंक्शन से नहीं।

## प्रोसीजर को पास करना

यहाँ एक फंक्शन है जो दूसरे फंक्शन `f` को ऐरे के हर एलिमेंट पर लागू करता है, ठीक वैसे ही जैसे Python और JavaScript में `map` करता है:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

आर्गुमेंट `f` को एक `interface` ब्लॉक से घोषित किया जाता है। यह ब्लॉक किसी फंक्शन की पहली लाइन और उसकी घोषणाएँ दोहराता है, पर उसकी बॉडी नहीं। यह बताता है कि `f` किस तरह का फंक्शन होना चाहिए। यहाँ इसका मतलब है ऐसा फंक्शन जो एक `integer` लेता है और एक `integer` लौटाता है। `apply_to_all` के अंदर `f` को किसी भी दूसरे फंक्शन की तरह कॉल किया जाता है।

कॉल करने वाला कोड फंक्शन का नाम पास करता है, बिना ब्रैकेट या आर्गुमेंट के:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

कंपाइलर जाँचता है कि पास किया गया फंक्शन इंटरफेस से मेल खाता है या नहीं। यह जाँच उसके आर्गुमेंट, उनके टाइप और इंटेंट, और उसके परिणाम के टाइप पर होती है। मेल न खाने पर कंपाइल एरर मिलती है, जैसे `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

सबरूटीन को भी इसी तरह पास किया जा सकता है, इंटरफेस ब्लॉक में `subroutine` लिखकर।

## एब्स्ट्रैक्ट इंटरफेस

हर प्रोसीजर आर्गुमेंट के लिए इंटरफेस ब्लॉक लिखना जल्दी ही दोहराव भरा लगने लगता है। *एब्स्ट्रैक्ट इंटरफेस* को मॉड्यूल में `contains` से पहले एक बार घोषित करने से इंटरफेस को एक नाम मिल जाता है:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

`int_function` और `int_test` असली फंक्शन के नाम नहीं, बल्कि इंटरफेस के नाम हैं। इसके बाद `procedure` घोषणा से उस इंटरफेस वाला आर्गुमेंट घोषित किया जाता है:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

`procedure(int_test) :: test` का मतलब वही है जो `test` के लिए इंटरफेस ब्लॉक का होता है, पर यह छोटा है। जो भी प्रोसीजर एक टेस्ट लेता है, वह इसी का उपयोग कर सकता है।

## एक उदाहरण: संख्यात्मक समाकलन

वैज्ञानिक कोड में प्रोसीजर आर्गुमेंट पुराना और आम तरीका है। ऐसे कोड में अक्सर ऐसी गणना चाहिए होती है जो किसी भी फंक्शन पर काम करे। समलंब नियम पतले समलंबों के क्षेत्रफल जोड़कर किसी वक्र के नीचे का क्षेत्रफल लगभग निकालता है:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## वैकल्पिक प्रोसीजर आर्गुमेंट

प्रोसीजर आर्गुमेंट `optional` हो सकता है, जैसा कि [वैकल्पिक आर्गुमेंट कॉन्सेप्ट][concept-optional-arguments] में है। `present` बताता है कि वह दिया गया है या नहीं:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## प्योर प्रोसीजर आर्गुमेंट

एक प्योर प्रोसीजर ([एलिमेंटल प्रोसीजर कॉन्सेप्ट][concept-elemental-procedures] देखिए) सिर्फ प्योर प्रोसीजर को कॉल कर सकता है। इसमें उसके प्रोसीजर आर्गुमेंट भी शामिल हैं। इसलिए इंटरफेस में `pure` लिखना ज़रूरी है:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

`procedure(int_function)` के रूप में घोषित आर्गुमेंट वाला प्योर प्रोसीजर कंपाइल एरर देता है: `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`. और जहाँ इंटरफेस में `pure` लिखा है, वहाँ कोई गैर-प्योर फंक्शन पास करने पर इंटरफेस का मेल नहीं खाता।

## क्या पास किया जा सकता है

- मॉड्यूल का कोई भी प्रोसीजर, चाहे वह फंक्शन हो या सबरूटीन, पास किया जा सकता है, बशर्ते वह इंटरफेस से मेल खाता हो।
- आप जो एलिमेंटल प्रोसीजर लिखते हैं, उसे पास नहीं किया जा सकता। ऐसा करने पर कंपाइल एरर आती है: `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`. इसकी जगह पास करने के लिए कोई गैर-एलिमेंटल फंक्शन लिखिए, या कोई प्योर फंक्शन लिखिए।
- कुछ ही बिल्ट-इन फंक्शन पास किए जा सकते हैं, और वह भी तभी जब कॉल करने वाले प्रोसीजर में `intrinsic` घोषणा हो, जैसे `intrinsic :: dsqrt`। पास किया गया नाम एक *स्पेसिफिक* नाम होना चाहिए, यानी किसी एक टाइप के लिए। `sqrt` डिफॉल्ट `real` का वर्गमूल पास करता है, इसलिए `double precision` के लिए `dsqrt` है, और `integer` के निरपेक्ष मान के लिए `iabs`। कई बिल्ट-इन फंक्शन, जैसे `max` और `min`, पास ही नहीं किए जा सकते: `Intrinsic 'max' at (1) is not allowed as an actual argument`. अक्सर यह ज़्यादा आसान होता है कि बिल्ट-इन फंक्शन को अपने फंक्शन में लपेट दें और उसी को पास करें।

### इंटरनल प्रोसीजर

एक प्रोसीजर के अंदर उसके अपने प्रोसीजर हो सकते हैं, `contains` स्टेटमेंट और उस प्रोसीजर के अपने `end` स्टेटमेंट के बीच। ये *इंटरनल प्रोसीजर* उस प्रोसीजर के वेरिएबलो का उपयोग कर सकते हैं जो इन्हें अपने अंदर रखता है। Fortran 2008 से इन्हें आर्गुमेंट के रूप में पास भी किया जा सकता है:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

`times_factor` `factor` का उपयोग करता है, जो `scaled_sum` का एक आर्गुमेंट है। Fortran में क्लोजर जैसी चीज़ की सबसे करीब पहुँच यही है। लेकिन GFortran ऐसी कॉल को स्टैक पर कोड के छोटे टुकड़ों से बनाता है, और लिंकर चेतावनी देता है कि प्रोग्राम के लिए `requires executable stack` ज़रूरी है। कुछ सिस्टम ऐसे प्रोग्राम चलाने से इनकार कर देते हैं, इसलिए इंटरनल प्रोसीजर को आर्गुमेंट के रूप में सावधानी से इस्तेमाल कीजिए।

## आगे पढ़ने के लिए

- [Fortran-lang: प्रोसीजर][ref-fortran-organising-code]
- [Intel Fortran: एब्स्ट्रैक्ट इंटरफेस][web-intel-abstract-interface]
- [Intel Fortran: `PROCEDURE` घोषणा][web-intel-procedure]
- [Wikipedia: हायर-ऑर्डर फंक्शन][wiki-higher-order-function]
- [Wikipedia: समलंब नियम][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
