# ভূমিকা

## শর্তসাপেক্ষ বিবৃতি

### তুলনা অপারেটর

Fortran-এ ছয়টি তুলনা অপারেটর আছে, যেগুলো দুটি সংখ্যা তুলনা করে একটি `logical` ফলাফল দেয় ([বুলিয়ান ধারণা][concept-booleans] দেখুন):

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

“সমান নয়” বোঝাতে `/=`, অন্য অনেক ভাষার মতো `!=` নয়: Fortran-এ `!` দিয়ে কমেন্ট শুরু হয়।

কোনো তুলনায় একটি `integer` আর একটি `double precision` একসাথে এলে আগে ইন্টিজারটিকে রূপান্তর করা হয়, [সংখ্যা ধারণা][concept-numbers] অংশের পাটিগণিতের মতোই।

`double precision` হিসাবের ফলাফল খুব কমই নিখুঁত হয়, তাই সেগুলোকে `==` দিয়ে তুলনা করবেন না। বরং দেখুন, তাদের পার্থক্যটি একটি ছোট সংখ্যার চেয়ে ছোট কি না, যাকে সহনসীমা (ইংরেজিতে _tolerance_) বলা হয়, যেমন `1.0d-9`, যার মান 0.000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

তুলনা পাটিগণিতের পরে এবং `.and.` ও `.or.`-এর মতো লজিক্যাল অপারেটরের আগে প্রয়োগ করা হয়, তাই এগুলোতে বন্ধনীর দরকার নেই:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

তুলনা চেইন করা যায় না: `1 <= n <= 5` একটি কম্পাইল এরর দেয়, আর একটি `if`-এর ভেতরে সেটি শুধু `Syntax error in IF-expression` হিসেবে দেখা যায়। এর বদলে `1 <= n .and. n <= 5` লিখুন।

### `if` গঠন

`if` গঠন স্টেটমেন্টের একটি ব্লক কেবল তখনই চালায় যখন কোনো শর্ত সত্য হয়। শর্তটি সবসময় প্রথম বন্ধনীর ভেতরে থাকে, তার পরে আসে `then`। এটি অবশ্যই একটি `logical` হতে হবে: `if (n)`, যেখানে `n` একটি `integer`, সেটি একটি কম্পাইল এরর।

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

`else if` ব্লকগুলো আরও শর্ত পরীক্ষা করে, আর এগুলোর কোনোটিই সত্য না হলে `else` ব্লকটি চলে। Fortran ওপর থেকে নিচে শর্তগুলো পরীক্ষা করে এবং প্রথম যে শর্তটি সত্য, কেবল তার ব্লকটিই চালায়।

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

ফাংশনে খেয়াল রাখুন, যেন প্রতিটি পথ ফলাফল সেট করে। নাহলে ফাংশনটি অর্থহীন কোনো মান রিটার্ন করতে পারে।

### `if` স্টেটমেন্ট

একটি মাত্র স্টেটমেন্টের জন্য এক লাইনের একটি রূপ আছে, যেখানে `then` বা `end if` লাগে না:

```fortran
if (n < 0) n = 0
```

এতে `else` থাকতে পারে না।

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
