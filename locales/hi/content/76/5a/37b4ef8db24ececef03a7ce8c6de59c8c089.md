# परिचय

## नेमस्पेस

Tcl में प्रोसीजर और टॉप-लेवल वेरिएबल डिफ़ॉल्ट रूप से ग्लोबल नेमस्पेस (`::`) में रहते हैं।
जैसे-जैसे प्रोग्राम बड़े होते हैं, सब कुछ `::` में रखने से नामों के टकराव का खतरा रहता है।
नेमस्पेस जुड़े हुए कमांड और वेरिएबलो को अलग-अलग स्कोप में बाँटते हैं, बिल्कुल वैसे ही जैसे दूसरी भाषाओं में मॉड्यूल या पैकेज होते हैं।

### नेमस्पेस बनाना (`namespace eval`)

किसी नेमस्पेस को बनाने के लिए (अगर वह पहले से मौजूद नहीं है) `namespace eval name script` का उपयोग कीजिए और उसके अंदर `script` को चलाइए:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

`namespace eval` के अंदर `proc` उसी नेमस्पेस में कमांड बनाता है, `::` में नहीं।
नेमस्पेस के बाहर आप कमांड के नाम के आगे `::` लगाकर उसे कॉल करते हैं, जैसे `math::double` या `::math::double`।
अगर आप उसी नाम से फिर `namespace eval` कॉल करते हैं, तो Tcl मौजूदा नेमस्पेस को फिर से खोलता है और उसके अंदर नई स्क्रिप्ट चलाता है।

### नेमस्पेस वेरिएबल (`variable`)

नेमस्पेस-स्कोप वाला वेरिएबल घोषित करने के लिए `namespace eval` के अंदर `variable` का उपयोग कीजिए, और उस नेमस्पेस वेरिएबल से जोड़ने के लिए `proc` के अंदर `variable` का उपयोग कीजिए:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

किसी `proc` के अंदर `variable value` लोकल नाम `value` को `counter::value` से जोड़ता है।
यह वेरिएबल उस नेमस्पेस में है जहाँ प्रोसीजर बनाया गया है, कॉल करने वाले के नेमस्पेस में नहीं।

### कमांड और एन्सेम्बल एक्सपोर्ट करना

कॉल करने वालों को `math::double` या `counter::next` टाइप करने के लिए मजबूर करने के बजाय, आप `namespace export` और `namespace ensemble create` का उपयोग करके किसी नेमस्पेस को सबकमांड वाले एक कमांड के रूप में सामने ला सकते हैं (बिल्कुल `string` या `dict` की तरह):

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

सिर्फ एक्सपोर्ट किए गए कमांड ही `math` एन्सेम्बल के सबकमांड बनते हैं। `helper` नेमस्पेस के अंदर ही प्राइवेट रहता है (`math::helper`)।
आप `namespace export` में कई कमांड की सूची दे सकते हैं, या नेमस्पेस के सभी कमांड एक्सपोर्ट करने के लिए `*` दे सकते हैं।

### इम्पोर्ट करना और करंट नेमस्पेस

आप `namespace import` की मदद से किसी दूसरे नेमस्पेस के एक्सपोर्ट किए गए कमांड सीधे करंट स्कोप में भी ला सकते हैं:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

किसी नेमस्पेस या प्रोसीजर के अंदर `namespace current` करंट नेमस्पेस का फुली क्वालिफाइड नाम लौटाता है (जैसे `::math` या `::`)।
