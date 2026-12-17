# परिचय

## शर्तें

### तुलना ऑपरेटर

Fortran में छह तुलना ऑपरेटर हैं। ये दो संख्याओं की तुलना करते हैं और एक `logical` परिणाम देते हैं, जो [बूलियन की अवधारणा][concept-booleans] से आता है:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

"बराबर नहीं" के लिए `/=` होता है, न कि `!=` जैसा कि कई अन्य भाषाओं में होता है: Fortran में `!` से कमेंट शुरू होता है।

जब कोई तुलना एक `integer` और एक `double precision` को मिलाती है, तो पहले `integer` को बदला जाता है, ठीक वैसे ही जैसे [संख्याओं की अवधारणा][concept-numbers] में गणित करते समय होता है।

`double precision` की गणनाओं के परिणाम शायद ही कभी सटीक होते हैं, इसलिए उनकी तुलना `==` से न कीजिए। इसके बजाय यह जाँचिए कि उनका अंतर एक छोटी संख्या से कम है, जिसे *टॉलरेंस* कहते हैं, जैसे `1.0d-9`, यानी 0.000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

तुलनाएँ गणित के बाद और `.and.` तथा `.or.` जैसे लॉजिकल ऑपरेटरों से पहले लागू होती हैं, इसलिए इनमें ब्रैकेट लगाने की ज़रूरत नहीं होती:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

तुलनाओं को श्रृंखला में नहीं जोड़ा जा सकता: `1 <= n <= 5` एक कंपाइल एरर है, जो `if` में केवल `Syntax error in IF-expression` के रूप में आती है। इसके बजाय `1 <= n .and. n <= 5` लिखिए।

### `if` कंस्ट्रक्ट

`if` कंस्ट्रक्ट स्टेटमेंट के एक ब्लॉक को केवल तब चलाता है जब कोई शर्त सही हो। शर्त हमेशा ब्रैकेट में होती है और उसके बाद `then` आता है। यह एक `logical` होनी चाहिए: `if (n)`, जहाँ `n` एक `integer` है, एक कंपाइल एरर है।

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

`else if` ब्लॉक आगे की शर्तें जाँचते हैं, और `else` ब्लॉक तब चलता है जब उनमें से कोई भी शर्त सही न हो। Fortran शर्तों को ऊपर से नीचे तक जाँचता है और केवल पहली सही शर्त वाले ब्लॉक को चलाता है।

```fortran
integer function sign_of(n)
  integer, intent(in) :: n

  if (n < 0) then
    sign_of = -1
  else if (n == 0) then
    sign_of = 0
  else
    sign_of = 1
  end if
end function sign_of

! sign_of(-5)  ! => -1
! sign_of(0)   ! => 0
! sign_of(42)  ! => 1
```

किसी फंक्शन में इस बात का ध्यान रखिए कि हर रास्ता परिणाम सेट करे। वरना फंक्शन कोई अर्थहीन वैल्यू लौटा सकता है।

### `if` स्टेटमेंट

एक अकेले स्टेटमेंट के लिए एक पंक्ति वाला रूप भी है, जिसमें `then` या `end if` नहीं होता:

```fortran
if (n < 0) n = 0
```

इसमें `else` नहीं हो सकता।

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
