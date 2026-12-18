# حول

Lean لغة برمجة وظيفية، لكن بعض الخوارزميات أسهل في الكتابة على شكل تسلسل من الخطوات.
يتيح لك Lean كتابتها بهذا الأسلوب أيضًا، داخل دالة عادية.

## `Id.run do`

كتلة `do` هي تسلسل من الخطوات، خطوة في كل سطر.
يشغّل `Id.run do` تلك الخطوات ثم يُرجع النتيجة النهائية.
وتحدد `return` ما تكون عليه تلك النتيجة.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## متغيرات قابلة للتغيير

داخل كتلة `do`، يُعلن `let mut` عن متغير يمكن إعطاؤه قيمة جديدة باستخدام `:=`.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

تظل القيم نفسها غير قابلة للتغيير.
لا يغيّر `n := n - 3` العدد `10`، بل يجعل الاسم `n` يشير إلى عدد جديد.
ولا يمكن لأي شيء خارج كتلة `do` أن يرى هذا التغيير.

## حلقات `for`

يشغّل `for x in xs do` جسمه مرة واحدة لكل عنصر في مصفوفة.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

يمنحنا المدى حلقة على الأعداد.
يعدّ `0...n` من `0` صعودًا حتى `n`، لكنه لا يشمل `n`.
ويعدّ `1...=n` من `1` صعودًا حتى `n` شاملًا لها.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## حلقات `while`

يكرر `while` جسم الحلقة ما دام الشرط محققًا.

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

لا يتحقق Lean من أن حلقة `while` تنتهي.
إذا لم يصبح الشرط خطأ أبدًا، فإن البرنامج يستمر في العمل إلى الأبد.

## الخروج من الحلقة مبكرًا

داخل حلقة، يتخطى `continue` إلى الدورة التالية، ويخرج `break` من الحلقة.
يُسمح باستخدام `if` من دون `else` داخل كتلة `do`: فعندما يكون الشرط خطأ، لا يحدث شيء.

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

يخرج `return` من الدالة بأكملها دفعة واحدة، حتى من منتصف حلقة.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
