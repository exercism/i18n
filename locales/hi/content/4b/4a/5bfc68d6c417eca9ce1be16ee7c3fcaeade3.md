# परिचय

Lean एक फंक्शनल भाषा है, लेकिन कुछ एल्गोरिदम को चरणों की सूची के रूप में लिखना सबसे आसान होता है।
Lean आपको उन्हें उसी तरीके से एक सामान्य फंक्शन के अंदर लिखने देता है।

## `Id.run do`

एक `do` ब्लॉक चरणों का क्रम होता है, जिसमें हर पंक्ति में एक चरण होता है।
`Id.run do` उन चरणों को चलाता है और अंतिम परिणाम लौटाता है।
`return` बताता है कि वह परिणाम क्या है।

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## बदल सकने वाले वेरिएबल

`do` ब्लॉक के अंदर `let mut` ऐसा वेरिएबल घोषित करता है जिसे `:=` से नई वैल्यू दी जा सकती है।

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

वैल्यू खुद तो अपरिवर्तनीय ही रहती हैं।
`n := n - 3` संख्या `10` को नहीं बदलता। यह नाम `n` को एक नई संख्या से जोड़ देता है।
`do` ब्लॉक के बाहर कोई भी यह बदलाव नहीं देख सकता।

## `for` लूप

`for x in xs do` अपने लूप के अंदर के कोड को ऐरे के हर एलिमेंट के लिए एक बार चलाता है।

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

रेंज से संख्याओं पर लूप चलाया जा सकता है।
`0...n` में `0` से `n` तक की गिनती होती है, पर `n` शामिल नहीं है।
`1...=n` में `1` से `n` तक की गिनती होती है, और `n` भी शामिल है।

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while` लूप

जब तक कोई शर्त पूरी होती रहती है, `while` अपने अंदर के कोड को दोहराता रहता है।

```lean
def halvings (n : Nat) : Nat := Id.run do
  let mut value := n
  let mut steps := 0
  while value > 1 do
    value := value / 2
    steps := steps + 1
  return steps

#eval halvings 100 -- 6
```

Lean यह नहीं जाँचता कि `while` लूप खत्म होगा या नहीं।
अगर शर्त कभी गलत नहीं होती, तो प्रोग्राम हमेशा चलता रहता है।

## लूप से जल्दी बाहर निकलना

लूप के अंदर `continue` अगले इटरेशन पर पहुँचा देता है, और `break` लूप से बाहर निकाल देता है।
`do` ब्लॉक के अंदर `else` के बिना `if` लिखना मान्य है: जब शर्त गलत होती है, तो कुछ नहीं होता।

```lean
def sumUntilZero (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    if x == 0 then break
    if x % 2 == 1 then continue
    total := total + x
  return total

#eval sumUntilZero [2, 3, 4, 0, 6] -- 6
```

`return` लूप के बीच में आने पर भी पूरे फंक्शन से तुरंत बाहर निकल जाता है।

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
