# পরিচিতি

Lean একটি ফাংশনাল ভাষা, তবে কিছু অ্যালগরিদম ধাপের তালিকা হিসেবে লিখতে সবচেয়ে সহজ। Lean আপনাকে সাধারণ একটি ফাংশনের ভেতরেও সেই স্টাইলে সেগুলো লিখতে দেয়।

## `Id.run do`

একটি `do` ব্লক হলো ধাপের একটি ক্রম, প্রতি লাইনে একটি ধাপ। `Id.run do` সেই ধাপগুলো চালায় এবং চূড়ান্ত ফলাফল ফিরিয়ে দেয়। `return` বলে দেয় সেই ফলাফলটি কী।

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## মিউটেবল ভ্যারিয়েবল

একটি `do` ব্লকের ভেতরে `let mut` এমন একটি ভ্যারিয়েবল ঘোষণা করে, যাকে `:=` দিয়ে নতুন মান দেওয়া যায়।

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

মানগুলো নিজেরা এখনও ইমিউটেবল। `n := n - 3` সংখ্যা `10`-কে বদলায় না; এটি `n` নামটিকে একটি নতুন সংখ্যার দিকে নির্দেশ করায়। `do` ব্লকের বাইরের কোনো কিছুই এই পরিবর্তন দেখতে পায় না।

## `for` লুপ

`for x in xs do` একটি অ্যারের প্রতিটি এলিমেন্টের জন্য এর বডি একবার চালায়।

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

একটি রেঞ্জ সংখ্যার ওপর লুপ চালায়। `0...n` `0` থেকে শুরু করে `n`-এর আগ পর্যন্ত গোনে, `n`-কে অন্তর্ভুক্ত করে না। `1...=n` `1` থেকে `n` পর্যন্ত গোনে, `n`-কে অন্তর্ভুক্ত করে।

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while` লুপ

`while` যতক্ষণ একটি শর্ত পূরণ হতে থাকে, ততক্ষণ এর বডি পুনরাবৃত্তি করে।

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

Lean যাচাই করে না যে একটি `while` লুপ শেষ হয় কিনা। শর্তটি কখনো ফলস না হলে প্রোগ্রামটি চিরকাল চলতে থাকে।

## লুপ থেকে আগেভাগে বের হওয়া

লুপের ভেতরে `continue` পরের ইটারেশনে চলে যায়, আর `break` লুপ থেকে বেরিয়ে আসে। `do` ব্লকের ভেতরে `else` ছাড়া `if` ব্যবহার করা যায়: শর্ত ফলস হলে কিছুই ঘটে না।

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

`return` পুরো ফাংশন থেকে একবারেই বেরিয়ে আসে, এমনকি লুপের মাঝখান থেকেও।

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
