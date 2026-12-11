# परिचय

## एरर हैंडलिंग

Tcl में एरर कोई खास एक्सेप्शन ऑब्जेक्ट नहीं हैं; वे **रिटर्न कोड** होते हैं, जिनके साथ एक एरर संदेश और मेटाडेटा होता है।
अपने सामान्य परिणाम (यानी `return` या आखिरी कमांड से मिली वैल्यू) के साथ-साथ हर कमांड एक आंतरिक पूर्णांक स्टेटस कोड भी देता है: सामान्य पूर्ण होने पर `0` (`ok`), और एरर होने पर `1` (`error`)।
आम तौर पर आपको सिर्फ परिणाम वैल्यू दिखती है, क्योंकि Tcl `0` (`ok`) को चुपचाप संभाल लेता है।
लेकिन जब कोई कमांड एरर कोड (`1`) देता है, तो Tcl सामान्य निष्पादन रोक देता है और कॉल स्टैक में पीछे की ओर लौटता जाता है, जब तक कोई `try` या `catch` हैंडलर उसे बीच में न पकड़ ले या स्क्रिप्ट खत्म न हो जाए।

### एरर उठाना (`error`, `throw`, और `return -code error`)

Tcl में एरर का संकेत देने के तीन मुख्य तरीके हैं:

- `error message` दिए गए संदेश के साथ एक सामान्य एरर उठाता है।
- `throw typeWords message` एक संरचित एरर कोड (घुंघराले ब्रैकेट में स्पेस से अलग किए गए शब्द, जैसे `{INPUT INVALID_PORT}`) और मनुष्य के पढ़ने योग्य `message` के साथ एरर उठाता है।
- `return -code error -errorcode typeWords message` किसी प्रोसीजर से सीधे एरर लौटाता है, साथ में वैकल्पिक मेटाडेटा भी।

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

जब भी कॉलर को प्रोग्राम के जरिए एरर की खास श्रेणियों में फर्क करना हो, `throw` (या `return -code error -errorcode ...`) का इस्तेमाल कीजिए।

### `try` के साथ संरचित हैंडलिंग

`try` कमांड एक बॉडी का मूल्यांकन करता है और फिर `trap`, `on` और `finally` क्लॉज़ में से लागू होने वाली क्लॉज़ को चलाता है:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` उन एरर से मेल खाता है जिनका `-errorcode` `pattern` से शुरू होता है (उदाहरण के लिए, `trap {INPUT}` `{INPUT INVALID_PORT}` से मिलता है)।
  क्लॉज़ को क्रम में जाँचा जाता है, इसलिए ज़्यादा विशिष्ट पैटर्न सामान्य पैटर्न से पहले रखिए।
- `on code {msgVar}` रिटर्न कोड के आधार पर मिलान करता है (`ok`, `error`, `return`, `break`, `continue`, या किसी पूर्णांक से)।
  `on error` किसी भी एरर को पकड़ लेता है, उसका `-errorcode` कुछ भी हो।
- `finally body` हमेशा `try` के खत्म होने के बाद चलता है (और मिलने वाले हैंडलर के बाद भी), चाहे `try` सफल हुआ हो या एरर उठाए।

वेरिएबल सूची `{msgVar}` `{}` भी हो सकती है, अगर आपको संदेश नहीं चाहिए, या `{msgVar optsVar}` भी हो सकती है ताकि ऑप्शन डिक्शनरी भी पकड़ी जा सके (डिक्शनरी पर सीखने के रास्ते में कहीं और चर्चा की गई है)।

### `catch` के साथ तेज़ी से एरर दबाना

सामान्य जाँचों के लिए `catch` एक स्क्रिप्ट का मूल्यांकन करता है और उसका संख्यात्मक रिटर्न कोड लौटाता है (`ok` के लिए `0`, `error` के लिए `1`)।
यह स्क्रिप्ट का परिणाम (या एरर संदेश) एक वैकल्पिक वेरिएबल में भी रखता है:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

कई शाखाओं वाली एरर हैंडलिंग या क्लीनअप की गारंटी के लिए `catch` की जगह `try` को प्राथमिकता दीजिए।
