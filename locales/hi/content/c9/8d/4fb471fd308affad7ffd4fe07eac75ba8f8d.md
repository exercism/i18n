# परिचय

## Select Case

### `select case` स्ट्रक्चर

जब एक वैल्यू की तुलना कई कॉन्स्टेंट से करनी हो, तो `else if` ब्लॉक की लंबी श्रृंखला की तुलना में `select case` स्ट्रक्चर अक्सर ज़्यादा साफ़ होता है, जैसा कि [शर्तों की अवधारणा][concept-conditionals] में बताया गया है:

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

`select case` के बाद दी गई वैल्यू को *सिलेक्टर* कहा जाता है।
Fortran उस `case` वाले ब्लॉक को चलाता है जिसकी वैल्यू इस सिलेक्टर से मेल खाती हैं, और फिर `end select` के बाद वाले हिस्से से आगे बढ़ता है।

- एक `case` में कॉमा से अलग करके कई वैल्यू दी जा सकती हैं।
- `case default` तब चलता है जब कोई अन्य `case` मेल नहीं खाता।
  इसे न लिखने पर अगर कुछ भी मेल नहीं खाता, तो कुछ भी नहीं चलता।
- C और JavaScript के `switch` और Java के पारंपरिक `switch` के विपरीत, एक ब्लॉक खत्म होने पर अगला ब्लॉक अपने आप नहीं चलता, इसलिए `break` की ज़रूरत नहीं होती।
- कोई भी वैल्यू एक से अधिक `case` में नहीं आ सकती: कंपाइलर एरर की सूचना देता है।

### रेंज

एक `case` वैल्यू की एक रेंज से मेल खा सकता है। रेंज को कोलन के साथ लिखा जाता है और उसमें दोनों सिरे शामिल होते हैं।
दोनों में से कोई भी सिरा छोड़ा जा सकता है:

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### स्ट्रिंग

सिलेक्टर एक `integer`, `character` या `logical` ही हो सकता है, कोई दशमलव संख्या नहीं।
स्ट्रिंग सिलेक्टर की तुलना हर वैल्यू से उसी तरह होती है जैसे `==` उसकी तुलना करता है। इसे [स्ट्रिंग की अवधारणा][concept-strings] में समझाया गया है:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

हर `case` में दी गई वैल्यू कॉन्स्टेंट होनी चाहिए, जैसे लिटरल। वहाँ कोई वेरिएबल नहीं लिखा जा सकता।

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
