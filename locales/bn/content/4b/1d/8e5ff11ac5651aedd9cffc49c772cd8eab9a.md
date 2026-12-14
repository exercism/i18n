# পরিচিতি

একটি প্রসিডিউর আরেকটি প্রসিডিউরকে আর্গুমেন্ট হিসেবে নিতে পারে এবং সেটিকে কল করতে পারে।
এতে একটি প্রসিডিউর নানা উপায়ে একটি কাজ করতে পারে: যেকোনো ফাংশন একটি অ্যারের প্রতিটি এলিমেন্টে প্রয়োগ করা, যেকোনো টেস্টে উত্তীর্ণ এলিমেন্ট গণনা করা, বা যেকোনো বক্ররেখার নিচের ক্ষেত্রফল বের করা।

Python, JavaScript ও Julia-র মতো ভাষাগুলো ফাংশনকে মান হিসেবে দেখে; এগুলো ভ্যারিয়েবলে সংরক্ষণ করা যায়, অন্য ফাংশন থেকে রিটার্ন করা যায়, এবং সেখানেই অ্যানোনিমাস ফাংশন বা ল্যামডা হিসেবে লেখা যায়।
Fortran-এর সুযোগ আরও সীমিত:

- একটি প্রসিডিউর আর্গুমেন্ট হিসেবে পাস করা যায়, এই ধারণাটি সেটাই আলোচনা করে;
- অ্যানোনিমাস ফাংশন বা ল্যামডা নেই, তাই পাস করা প্রতিটি প্রসিডিউর স্বাভাবিক নিয়মেই লিখতে ও নাম দিতে হয়;
- একটি প্রসিডিউর আরেকটি প্রসিডিউর রিটার্ন করতে পারে না, আর একটি প্রসিডিউর ধারণ করে এমন ভ্যারিয়েবলের সবচেয়ে কাছাকাছি জিনিস হলো *প্রসিডিউর পয়েন্টার*, যা এই সিলেবাসে আলোচনা করা হয়নি।

এতে Fortran-এর প্রসিডিউর আর্গুমেন্ট Python-এর ফাংশনের চেয়ে C-এর ফাংশন পয়েন্টারের বেশি কাছাকাছি হয়ে যায়।

## প্রসিডিউর পাস করা

নিচে এমন একটি ফাংশন দেখানো হলো যা আরেকটি ফাংশন `f`-কে একটি অ্যারের প্রতিটি এলিমেন্টে প্রয়োগ করে, প্রায় Python ও JavaScript-এ `map` যেভাবে করে:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

আর্গুমেন্ট `f` একটি `interface` ব্লক দিয়ে ডিক্লেয়ার করা হয়।
ব্লকটি একটি ফাংশনের প্রথম লাইন ও ডিক্লেয়ারেশনগুলো بدون তার বডি পুনরাবৃত্তি করে: এটি বলে দেয় `f` কেমন ফাংশন হতে হবে, এখানে এমন একটি ফাংশন যা একটি `integer` নেয় এবং একটি `integer` রিটার্ন করে।
`apply_to_all`-এর ভেতরে `f`-কে অন্য যেকোনো ফাংশনের মতোই কল করা হয়।

কলকারী ফাংশনের নামটি পাস করে, বন্ধনী বা আর্গুমেন্ট ছাড়াই:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

কম্পাইলার যাচাই করে যে পাস করা ফাংশনটি ইন্টারফেসের সাথে মেলে: তার আর্গুমেন্ট, সেগুলোর টাইপ ও ইনটেন্ট, এবং তার ফলাফলের টাইপ।
অমিল হলে তা কম্পাইল এরর, যেমন `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`।

সাবরুটিনও একইভাবে পাস করা যায়, ইন্টারফেস ব্লকে একটি `subroutine` রেখে।

## অ্যাবস্ট্রাক্ট ইন্টারফেস

প্রতিটি প্রসিডিউর আর্গুমেন্টের জন্য ইন্টারফেস ব্লক লিখতে লিখতে শীঘ্রই একঘেয়ে হয়ে ওঠে।
মডিউলে `contains`-এর আগে একবার ডিক্লেয়ার করা একটি *অ্যাবস্ট্রাক্ট ইন্টারফেস* ইন্টারফেসটিকে একটি নাম দেয়:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

`int_function` ও `int_test` নামগুলো ইন্টারফেসের নাম, আসল ফাংশনের নাম নয়।
এরপর একটি `procedure` ডিক্লেয়ারেশন সেই ইন্টারফেস দিয়ে একটি আর্গুমেন্ট ডিক্লেয়ার করে:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

`procedure(int_test) :: test` মানে `test`-এর জন্য একটি ইন্টারফেস ব্লকের মতোই, তবে এটি ছোট, আর একটি টেস্ট নেয় এমন প্রতিটি প্রসিডিউর এটি শেয়ার করতে পারে।

## একটি উদাহরণ: নিউমেরিক্যাল ইন্টিগ্রেশন

বৈজ্ঞানিক কোডে প্রসিডিউর আর্গুমেন্ট পুরোনো ও কমন একটি প্যাটার্ন; এই কোডে প্রায়ই এমন হিসাব দরকার যা যেকোনো ফাংশনের জন্য কাজ করে।
ট্র্যাপিজয়েড নিয়ম সরু সরু ট্র্যাপিজয়েডের ক্ষেত্রফল যোগ করে একটি বক্ররেখার নিচের ক্ষেত্রফল আসন্নভাবে বের করে:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## অপশনাল প্রসিডিউর আর্গুমেন্ট

একটি প্রসিডিউর আর্গুমেন্ট `optional` হতে পারে, যেমন [অপশনাল আর্গুমেন্ট ধারণা][concept-optional-arguments]-এ, আর `present` বলে দেয় সেটি দেওয়া হয়েছে কি না:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## পিওর প্রসিডিউর আর্গুমেন্ট

[এলিমেন্টাল প্রসিডিউর ধারণা][concept-elemental-procedures] থেকে আসা একটি পিওর প্রসিডিউর কেবল পিওর প্রসিডিউরই কল করতে পারে, আর তার প্রসিডিউর আর্গুমেন্টগুলোও এর মধ্যে পড়ে।
তাই ইন্টারফেসে `pure` বলতে হবে:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

`procedure(int_function)` হিসেবে ডিক্লেয়ার করা আর্গুমেন্টসহ একটি পিওর প্রসিডিউর কম্পাইল এরর দেয়: `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`।
আর যেখানে ইন্টারফেসে `pure` বলা আছে, সেখানে পিওর নয় এমন ফাংশন পাস করা ইন্টারফেস মিসম্যাচ।

## কী কী পাস করা যায়

- মডিউলের যেকোনো প্রসিডিউর, ফাংশন হোক বা সাবরুটিন, যতক্ষণ তা ইন্টারফেসের সাথে মেলে।
- আপনি যে এলিমেন্টাল প্রসিডিউর লেখেন, তা পাস করা যায় না: এটি কম্পাইল এরর, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`।
  এর বদলে পাস করার জন্য এলিমেন্টাল নয় এমন একটি ফাংশন, বা পিওর একটি ফাংশন লিখুন।
- কিছু বিল্ট-ইন ফাংশনই কেবল পাস করা যায়, আর তাও একটি `intrinsic` ডিক্লেয়ারেশনের পরেই, যেমন কলকারী প্রসিডিউরে `intrinsic :: dsqrt`।
  পাস করা নামটি একটি টাইপের জন্য *স্পেসিফিক* নাম হতে হবে: `sqrt` ডিফল্ট `real`-এর বর্গমূল পাস করে, তাই `double precision`-এর জন্য এটি `dsqrt`, আর একটি `integer`-এর পরম মানের জন্য এটি `iabs`।
  `max` ও `min`-এর মতো অনেক বিল্ট-ইন ফাংশন আদৌ পাস করা যায় না: `Intrinsic 'max' at (1) is not allowed as an actual argument`।
  সাধারণত বিল্ট-ইন ফাংশনটিকে নিজের একটি ফাংশনে মুড়িয়ে সেই ফাংশনটি পাস করাই সহজতর।

### ইন্টারনাল প্রসিডিউর

একটি প্রসিডিউর নিজের ভেতরে প্রসিডিউর রাখতে পারে, একটি `contains` স্টেটমেন্ট আর প্রসিডিউরের নিজের `end` স্টেটমেন্টের মধ্যে।
এই *ইন্টারনাল প্রসিডিউরগুলো* যে প্রসিডিউরের ভেতরে থাকে তার ভ্যারিয়েবল ব্যবহার করতে পারে, আর Fortran 2008 থেকে সেগুলোকে আর্গুমেন্ট হিসেবে পাস করা যায়:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

`times_factor` `scaled_sum`-এর একটি আর্গুমেন্ট `factor` ব্যবহার করে, আর Fortran ক্লোজারের সবচেয়ে কাছাকাছি আসে এখানেই।
কিন্তু GFortran স্ট্যাকের ওপর ছোট ছোট কোডের টুকরো দিয়ে এ ধরনের কল তৈরি করে, আর লিংকার সতর্ক করে যে প্রোগ্রামটির `requires executable stack` দরকার।
কিছু সিস্টেম এ ধরনের প্রোগ্রাম চালাতে অস্বীকার করে, তাই ইন্টারনাল প্রসিডিউরকে আর্গুমেন্ট হিসেবে সাবধানে ব্যবহার করুন।

## আরও পড়ুন

- [Fortran-lang: প্রসিডিউর][ref-fortran-organising-code]
- [Intel Fortran: অ্যাবস্ট্রাক্ট ইন্টারফেস][web-intel-abstract-interface]
- [Intel Fortran: `PROCEDURE` ডিক্লেয়ারেশন][web-intel-procedure]
- [উইকিপিডিয়া: হায়ার-অর্ডার ফাংশন][wiki-higher-order-function]
- [উইকিপিডিয়া: ট্র্যাপিজয়েডাল নিয়ম][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
