# درباره

Lean یک زبان برنامه‌نویسی تابعی است، اما بعضی الگوریتم‌ها را راحت‌تر می‌توان به صورت فهرستی از گام‌ها نوشت. Lean به شما اجازه می‌دهد آن‌ها را به همین سبک هم بنویسید، داخل یک تابع معمولی.

## `Id.run do`

یک بلوک `do` دنباله‌ای از گام‌ها است، در هر خط یک گام. `Id.run do` آن گام‌ها را اجرا می‌کند و نتیجه‌ی نهایی را برمی‌گرداند. `return` می‌گوید آن نتیجه چیست.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## متغیرهای تغییرپذیر

داخل یک بلوک `do`، دستور `let mut` متغیری را تعریف می‌کند که می‌توان با `:=` مقدار جدیدی به آن داد.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

خود مقادیر همچنان تغییرناپذیرند. `n := n - 3` عدد `10` را تغییر نمی‌دهد؛ باعث می‌شود اسم `n` به عدد جدیدی اشاره کند. بیرون از بلوک `do` این تغییر دیده نمی‌شود.

## حلقه‌های `for`

`for x in xs do` بدنه‌ی خود را یک بار برای هر عنصر یک فهرست اجرا می‌کند.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

یک بازه حلقه‌ای روی اعداد می‌سازد. `0...n` از `0` تا پیش از `n` می‌شمارد. `1...=n` از `1` تا خود `n`، با احتساب آن، می‌شمارد.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## حلقه‌های `while`

`while` بدنه‌ی خود را تا زمانی که یک شرط برقرار باشد تکرار می‌کند.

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

Lean بررسی نمی‌کند که یک حلقه‌ی `while` تمام می‌شود یا نه. اگر شرط هرگز «غلط» نشود، برنامه برای همیشه اجرا می‌شود.

## خروج زودهنگام از حلقه

داخل یک حلقه، `continue` به نوبت بعدی می‌پرد و `break` از حلقه خارج می‌شود. یک `if` بدون `else` داخل بلوک `do` مجاز است: وقتی شرط «غلط» باشد، هیچ اتفاقی نمی‌افتد.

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

`return` یک‌جا از کل تابع خارج می‌شود، حتی از وسط یک حلقه.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
