# পরিচিতি

## সিলেক্ট কেস

### `select case` কনস্ট্রাক্ট

একটি মানকে যখন একাধিক কনস্ট্যান্টের সাথে তুলনা করতে হয়, তখন [শর্তের ধারণা][concept-conditionals] থেকে শেখা `else if` ব্লকের চেইনের চেয়ে `select case` কনস্ট্রাক্টটি প্রায়ই বেশি স্পষ্ট:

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

`select case`-এর পরের মানটি হলো *সিলেক্টর*।
Fortran যে `case`-এর মানগুলোর সাথে এটি মেলে সেই ব্লকটি চালায়, তারপর `end select`-এর পর থেকে চালিয়ে যায়।

- একটি `case` কমা দিয়ে আলাদা করা একাধিক মানের তালিকা দিতে পারে।
- `case default` চলে যখন অন্য কোনো `case` মেলে না।
  এটি না থাকলে, কোনো কিছু মেলে না হলে কিছুই চলে না।
- C ও JavaScript-এর `switch` এবং Java-এর প্রচলিত `switch`-এর মতো নয়, এখানে একটি ব্লক কখনোই পরের ব্লকে গিয়ে চলতে থাকে না, তাই `break`-এর প্রয়োজন নেই।
- কোনো মান একাধিক `case`-এ থাকতে পারে না: কম্পাইলার একটি এরর জানায়।

### রেঞ্জ

একটি `case` কোলন দিয়ে লেখা মানের একটি রেঞ্জের সাথে মিলতে পারে, যেখানে দুই প্রান্তই অন্তর্ভুক্ত থাকে।
যেকোনো একটি প্রান্ত বাদ দেওয়া যায়:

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

### স্ট্রিং

সিলেক্টরটি অবশ্যই একটি `integer`, একটি `character` বা একটি `logical` হতে হবে, কোনো ফ্লোট সংখ্যা নয়।
একটি স্ট্রিং সিলেক্টরকে প্রতিটি মানের সাথে `==` যেভাবে তুলনা করে, সেভাবেই তুলনা করা হয়, [স্ট্রিংয়ের ধারণা][concept-strings] অনুসারে:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

প্রতিটি `case`-এর মান অবশ্যই কনস্ট্যান্ট হতে হবে, যেমন লিটারেল: ভ্যারিয়েবল ব্যবহার করা যাবে না।

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
