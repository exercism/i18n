# ভূমিকা

## এরর

Fortran-এ কোনো এক্সসেপশন নেই: Python, Java ও JavaScript-এর মতো `try` আর `catch` নেই।
বরং ব্যর্থ হতে পারে এমন একটি প্রসিডিউর কী ঘটেছে তা একটি আর্গুমেন্টের মাধ্যমে জানায়, আর সেই আর্গুমেন্টটিই একটি *স্টেটাস*; কল করার পরে কলকারী সেটি যাচাই করে।

### স্টেটাস আর্গুমেন্ট

একটি স্টেটাস সাধারণত একটি সাবরুটিনের `integer, intent(out)` আর্গুমেন্ট হয়।
প্রচলিত নিয়ম অনুযায়ী, `0` মানে সব ঠিকঠাক হয়েছে, আর বাকি প্রতিটি মান ভিন্ন ভিন্ন ধরনের ব্যর্থতার নির্দেশক।

[মৌলিক ধারণা][concept-basics]-এ যেমন `parameter` দিয়ে ঘোষণা করা হয়, সেই নামযুক্ত কনস্ট্যান্টগুলো প্রতিটি মানকে একটি নাম দেয়, যাতে প্রসিডিউর বা তার কলকারীদের সংখ্যাগুলো মনে রাখতে না হয়:

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- প্রসিডিউরের প্রতিটি পথে স্টেটাস সেট করুন, সফল পথটিসহ।
- প্রসিডিউর ব্যর্থ হলে তার অন্য ফলাফলগুলো অপরিবর্তিত রাখুন, যেমন `withdraw` `balance`-এর মান বদলায় না।

কল করার পরে কলকারী স্টেটাস যাচাই করে এবং কী করতে হবে তা ঠিক করে:

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

কিছুই কলকারীকে স্টেটাস দেখতে বাধ্য করে না, তাই এটি যাচাই করার কথা মনে রাখুন।

### বার্তা

স্টেটাস একটি প্রোগ্রামের জন্য মানানসই, কারণ প্রোগ্রামকে ঠিক করতে হয় কী করতে হবে; কিন্তু মানুষের জন্য দরকার শব্দ।
একটি ফাংশন [Select Case ধারণা][concept-select-case]-এর `select case` কনস্ট্রাক্ট আর [স্ট্রিং ধারণা][concept-strings]-এর `character(len=:), allocatable` ফলাফল ব্যবহার করে স্টেটাসকে বার্তায় বদলে দিতে পারে:

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

একটি সাবরুটিন `character(len=:), allocatable, intent(out)` আর্গুমেন্টের মাধ্যমে একটি বার্তা ফেরত পাঠাতে পারে।
সাবরুটিন শুরু হওয়ার সময় এমন আর্গুমেন্টের কোনো মান থাকে না, তাই এটি পড়া বা এতে কিছু যোগ করার আগে একটি মান দিন, যেমন `""`।

### `read` থেকে এরর

[স্ট্রিং ফরম্যাটিং ধারণা][concept-string-formatting]-এর একটি স্ট্রিং থেকে `read` করলে, টেক্সট সংখ্যা না হলে প্রোগ্রামটি থেমে যায়।
`iostat=` ব্যবহার করলে এটি বদলে একটি স্টেটাস জানায়, যা সব ঠিকঠাক হলে `0` হয়:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### প্রোগ্রাম থামানো

`error stop` পুরো প্রোগ্রামকে একবারেই শেষ করে দেয় এবং একটি এরর জানায়:

```fortran
error stop "the account file is missing"
```

এটি শুধু সেই এররগুলোর জন্য ব্যবহার করুন, যা থেকে প্রোগ্রাম নিজে সামলে উঠতে পারে না।
অন্যরা যে প্রসিডিউর কল করে, তার বদলে স্টেটাস জানানো উচিত এবং সিদ্ধান্ত নেওয়ার কাজ কলকারীর উপর ছেড়ে দেওয়া উচিত।

এই ট্র্যাকে `error stop` টেস্ট রান শেষ করে দেয়, তাই পরের টেস্টগুলো আর চলে না; টেস্টগুলো কখনোই এটি আশা করে না।

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
