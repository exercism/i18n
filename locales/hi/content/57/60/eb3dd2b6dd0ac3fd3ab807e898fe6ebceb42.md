# परिचय

## एरर

Fortran में एक्सेप्शन नहीं होते: Python, Java और JavaScript की तरह यहाँ `try` और `catch` नहीं हैं। इसके बजाय, जो प्रोसीजर विफल हो सकता है, वह एक आर्गुमेंट के ज़रिए बताता है कि क्या हुआ, यानी एक *स्टेटस*, और कॉल करने वाला कॉल के बाद स्टेटस जाँचता है।

### स्टेटस आर्गुमेंट

स्टेटस आम तौर पर किसी सबरूटीन का `integer, intent(out)` आर्गुमेंट होता है।
परंपरा से `0` का मतलब है कि सब कुछ ठीक चला, और बाकी हर वैल्यू विफलता के एक प्रकार को दर्शाती है।

नामित स्थिरांक हर वैल्यू को एक नाम देते हैं। इन्हें [बेसिक्स कॉन्सेप्ट][concept-basics] की तरह `parameter` से घोषित किया जाता है, ताकि न प्रोसीजर को और न उसे कॉल करने वालों को संख्याएँ याद रखनी पड़ें:

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- प्रोसीजर के हर रास्ते पर स्टेटस सेट कीजिए, सफल वाले रास्ते पर भी।
- जब प्रोसीजर विफल हो, तो उसके बाकी परिणाम न बदलिए, जैसे `withdraw` में `balance` वैसा ही रहता है।

कॉल करने वाला कॉल के बाद स्टेटस जाँचता है और तय करता है कि क्या करना है:

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

कुछ भी कॉल करने वाले को स्टेटस देखने के लिए मजबूर नहीं करता, इसलिए स्टेटस जाँचना याद रखिए।

### संदेश

स्टेटस प्रोग्राम के लिए ठीक है, क्योंकि प्रोग्राम को तय करना होता है कि क्या करना है, लेकिन इंसान को शब्द चाहिए।
एक फंक्शन स्टेटस को संदेश में बदल सकता है। इसके लिए वह [Select Case कॉन्सेप्ट][concept-select-case] वाला `select case` कंस्ट्रक्ट और [स्ट्रिंग्स कॉन्सेप्ट][concept-strings] वाला `character(len=:), allocatable` परिणाम इस्तेमाल कर सकता है:

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

सबरूटीन `character(len=:), allocatable, intent(out)` आर्गुमेंट के ज़रिए एक संदेश वापस भेज सकता है।
सबरूटीन शुरू होने पर ऐसे आर्गुमेंट की कोई वैल्यू नहीं होती, इसलिए उसे पढ़ने या उसमें कुछ जोड़ने से पहले उसे एक वैल्यू दीजिए, जैसे `""`।

### `read` से मिलने वाले एरर

किसी स्ट्रिंग से `read` करना [स्ट्रिंग फॉर्मेटिंग कॉन्सेप्ट][concept-string-formatting] में समझाया गया है। अगर टेक्स्ट कोई संख्या नहीं है, तो यह प्रोग्राम को रोक देता है।
`iostat=` के साथ `read` प्रोग्राम रोकने के बजाय एक स्टेटस बताता है, जो सब ठीक चलने पर `0` होता है:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### प्रोग्राम रोकना

`error stop` पूरे प्रोग्राम को तुरंत खत्म कर देता है और एक एरर बताता है:

```fortran
error stop "the account file is missing"
```

इसका इस्तेमाल केवल उन एरर के लिए कीजिए जिनसे प्रोग्राम उबर नहीं सकता।
जिस प्रोसीजर को दूसरे कॉल करते हैं, उसे इसके बजाय स्टेटस बताना चाहिए और फैसला कॉल करने वाले पर छोड़ देना चाहिए।

इस ट्रैक पर `error stop` टेस्ट रन को खत्म कर देता है, इसलिए उसके बाद कोई भी टेस्ट नहीं चलता; टेस्ट कभी ऐसा होने की अपेक्षा नहीं करते।

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
