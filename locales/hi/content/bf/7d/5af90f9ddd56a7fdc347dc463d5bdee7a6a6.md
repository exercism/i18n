# परिचय

[डेराइव्ड टाइप्स कॉन्सेप्ट][concept-derived-types] से आने वाला एक डेराइव्ड टाइप डेटा के साथ-साथ प्रोसीजर भी रख सकता है। किसी टाइप के अंदर रहने वाले प्रोसीजर को *टाइप-बाउंड प्रोसीजर* कहते हैं, ठीक वैसे ही जैसे Python, Java या C++ में मेथड होता है।

## किसी प्रोसीजर को टाइप से बाइंड करना

टाइप अपने प्रोसीजरों की सूची टाइप की परिभाषा के अंदर, `contains` लाइन के बाद लिखता है। प्रोसीजर खुद हमेशा की तरह लिखे जाते हैं, मॉड्यूल के अपने `contains` के बाद:

```fortran
module counters
  implicit none

  type :: counter
    integer :: count = 0
  contains
    procedure :: increment
    procedure :: total => counter_total
  end type counter

contains

  subroutine increment(self)
    class(counter), intent(inout) :: self

    self%count = self%count + 1
  end subroutine increment

  integer function counter_total(self)
    class(counter), intent(in) :: self

    counter_total = self%count
  end function counter_total

end module counters
```

हर `procedure` लाइन एक *बाइंडिंग* है। `procedure :: increment`, सबरूटीन `increment` को उसी के नाम से बाइंड करता है। `procedure :: total => counter_total`, फंक्शन `counter_total` को `total` नाम से बाइंड करता है।

## पास किया गया ऑब्जेक्ट: `class`

हर बाउंड प्रोसीजर का पहला आर्गुमेंट वह वैल्यू होती है जिस पर प्रोसीजर को कॉल किया जाता है, यानी *पास किया गया ऑब्जेक्ट*। इसे `type(counter)` से नहीं, बल्कि `class(counter)` से घोषित किया जाता है: `type` इस्तेमाल करने पर कंपाइल एरर आती है। `class` उन टाइपों को भी स्वीकार करता है जो `counter` के ऊपर बने हों, और इस कॉन्सेप्ट में उनकी चर्चा नहीं है; अभी के लिए पास किए गए ऑब्जेक्ट के लिए हमेशा `class` ही इस्तेमाल कीजिए।

`self` नाम सिर्फ एक परंपरा है, जैसे Python में; Java और C++ की तरह `this` भी आम है। जो सबरूटीन ऑब्जेक्ट को बदलता है, वह उसे `intent(inout)` घोषित करता है, और जो सिर्फ उसे पढ़ता है, वह `intent(in)` घोषित करता है।

## टाइप-बाउंड प्रोसीजर को कॉल करना

टाइप-बाउंड प्रोसीजर को कंपोनेंट की तरह `%` से कॉल किया जाता है। पास किया गया ऑब्जेक्ट आर्गुमेंट सूची में नहीं आता: वह वैल्यू है जो `%` से पहले लिखी जाती है।

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

फंक्शन के साथ ब्रैकेट लगाना ज़रूरी है, चाहे कोई आर्गुमेंट न हो: `c%total` लिखने पर कंपाइल एरर आती है।

बाकी आर्गुमेंट हमेशा की तरह ब्रैकेट के अंदर उसके बाद आते हैं। मान लीजिए इस सबरूटीन के लिए `procedure :: add` बाइंडिंग है:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)`, `c%count` में 5 जोड़ता है।

कोई आर्गुमेंट उसी टाइप की दूसरी वैल्यू भी हो सकता है, जिसे `class(counter)` या `type(counter)` से घोषित किया जाए:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

`procedure :: same_count` बाइंडिंग के साथ, `a%same_count(b)` कॉल `a` की तुलना `b` से करता है।

## प्राइवेट कंपोनेंट

`private` घोषित किया गया कंपोनेंट सिर्फ टाइप के अपने मॉड्यूल का कोड ही इस्तेमाल कर सकता है:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

मॉड्यूल के बाहर अब `c%count` कंपाइल एरर देता है। इसलिए काउंट बदलने का एकमात्र तरीका `increment` और `add` हैं, और उसे पढ़ने का एकमात्र तरीका `total` है। इससे यह तय करने का काम मॉड्यूल के प्रोसीजरों के हाथ में रहता है कि काउंट कैसे बदल सकता है: जैसे `add` किसी ऋणात्मक संख्या को नज़रअंदाज़ कर सकता है।

मॉड्यूल के बाहर स्ट्रक्चर कंस्ट्रक्टर को किसी प्राइवेट कंपोनेंट की वैल्यू नहीं दी जा सकती। इसलिए मॉड्यूल आम तौर पर एक ऐसा फंक्शन देता है जो नई वैल्यू बनाता है। यह एक साधारण मॉड्यूल फंक्शन है, बाइंडिंग नहीं, क्योंकि अभी ऐसी कोई वैल्यू ही नहीं जिस पर इसे कॉल किया जा सके:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
