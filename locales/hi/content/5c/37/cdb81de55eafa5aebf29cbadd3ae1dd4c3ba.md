# ऐरे पर इटरेशन

Tcl में ऐरे पर इटरेशन को एक सामान्य, जोड़कर इस्तेमाल किए जा सकने वाला पैटर्न माना जाता है, जो `foreach`, `lmap` और `lfilter` में एक जैसा दिखता है। संख्याओं की रेंज बनाने वाला `lseq` भी इन्हीं के साथ मिलकर आपको बिना हाथ से इंडेक्स गिने या बदलते एक्युमुलेटर वेरिएबलो के ऐरे बनाने, बदलने, छानने और उन पर चलने देता है।

## एक से ज़्यादा वेरिएबल वाला `foreach`

अपने सामान्य रूप में `foreach` लूप के अंदर का कोड आने से पहले वेरिएबल नामों के ऐरे और वैल्यू के ऐरे के एक या अधिक जोड़े लेता है:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

जब कोई ऐरे एक के बाद एक जुड़े रिकॉर्ड रखता है (जैसे की-वैल्यू जोड़े, निर्देशांक या सपाट टेबल), तो `varlist1` के रूप में वेरिएबल नामों वाला ब्रेसिज़ में लिपटा ऐरे दीजिए:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

अगर ऐरे की लंबाई वेरिएबल की संख्या का ठीक गुणज नहीं है, तो अंतिम इटरेशन में जो वेरिएबल बच जाते हैं, उन्हें `""` पर सेट किया जाता है:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## एक से ज़्यादा ऐरे वाला `foreach`

दो या अधिक ऐरे पर एक साथ, कदम से कदम मिलाकर चलने के लिए, कोड से पहले वेरिएबल नामों के ऐरे और वैल्यू के ऐरे वाले आर्गुमेंट बारी-बारी से दीजिए:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

लूप उतने ही इटरेशन चलता है जितने सबसे लंबे ऐरे के लिए ज़रूरी हैं।
छोटे ऐरे अपने एलिमेंट खत्म होते ही `""` देते हैं।
आप एक ही `foreach` कॉल में एक से ज़्यादा वेरिएबल में खोलना और एक से ज़्यादा ऐरे पर इटरेशन, दोनों मिला सकते हैं:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## `lmap` से ऐरे बदलना

`lmap` का सिंटैक्स `foreach` जैसा ही है, लेकिन यह हर इटरेशन के कोड का परिणाम रखने वाला नया ऐरे लौटाता है:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

`lmap` के अंदर `continue` इस्तेमाल करने पर उस इटरेशन के लिए एलिमेंट जोड़ना छूट जाता है, और `break` लूप से जल्दी बाहर निकल जाता है, साथ ही अब तक जुड़े एलिमेंट लौटा देता है:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

खाली ऐरे बनाकर `foreach` के अंदर `lappend` कॉल करने के बजाय `lmap` इस्तेमाल कीजिए।
ध्यान रखिए कि `lmap` वैल्यू पर आधारित है और इनपुट ऐरे को बदलता नहीं है।

## `lfilter` से ऐरे छानना (Tcl 9.1)

`lfilter` (Tcl 9.1 में जोड़ा गया) का लूप सिंटैक्स भी वही है:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

यह हर इटरेशन में `body` चलाता है और वे एलिमेंट रखता है जहाँ स्क्रिप्ट बूलियन रूप से सही लौटाती है:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### `lfilter` की मुख्य बारीकियाँ

- **`body` एक Tcl स्क्रिप्ट है, `expr` एक्सप्रेशन नहीं**: `{expr {$n > 3}}` लिखिए, `{$n > 3}` नहीं।
  `{$n > 3}` जैसा सीधा एक्सप्रेशन उसमें रखी गई संख्या को कमांड नाम समझकर चलाने की कोशिश करता है और फेल हो जाता है।
- **एक से ज़्यादा वेरिएबल और एक से ज़्यादा ऐरे से संग्रह**: जब `lfilter` एक से ज़्यादा वेरिएबल या एक से ज़्यादा ऐरे इस्तेमाल करता है, तो परिणाम में सिर्फ **पहले वेरिएबल ऐरे के पहले वेरिएबल** की वैल्यू जोड़ी जाती है:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` और `break`**: `lmap` की तरह ही, `continue` मौजूदा एलिमेंट छोड़ देता है (उसे रखता नहीं), और `break` इटरेशन जल्दी रोककर अब तक जुड़े एलिमेंट लौटा देता है।

## `lseq` से सीक्वेंस बनाना (Tcl 9.0)

`lseq` (Tcl 9.0 में जोड़ा गया) बिना `for` लूप की ज़रूरत के संख्याओं का ऐरे बनाता है (पूर्णांक या दशमलव संख्याएँ):

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

आप `by` से स्टेप या `count` से एलिमेंट की तय संख्या भी बता सकते हैं:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### `lseq` में आम गलतियाँ

- **दिशा और स्टेप का चिह्न**: `lseq 5 to 1` अपने आप `-1` के स्टेप से चलता है, लेकिन अगर आप `by` के साथ ऐसा स्टेप दें जिसका चिह्न अंतिम वैल्यू से दूर की ओर ले जाता है (जैसे `lseq 1 to 5 by -1`), तो `lseq` खाली ऐरे `{}` लौटाता है।
- **`from` कीवर्ड नहीं है**: `lseq` पहले आर्गुमेंट के रूप में सीधे `start` लेता है (`lseq 1 to 5`, न कि `lseq from 1 to 5`)।
- **फ्लोटिंग-पॉइंट राउंडिंग**: IEEE 754 फ्लोटिंग-पॉइंट गणित की तरह ही, भिन्नात्मक स्टेप छोटे-छोटे राउंडिंग अंतर जमा कर सकते हैं; जब सटीक दशमलव वैल्यू चाहिए हों, तो पूर्णांक वाला `lseq` लेकर `lmap` के अंदर उसे स्केल कीजिए।
