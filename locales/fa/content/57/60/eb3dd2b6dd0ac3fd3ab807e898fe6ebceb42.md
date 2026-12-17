# مقدمه

## خطاها

Fortran استثنا ندارد: در آن مانند Python، Java و JavaScript خبری از `try` و `catch` نیست. به‌جای آن، رویه‌ای که ممکن است شکست بخورد، آنچه رخ داده را از طریق یک آرگومان، یعنی یک «وضعیت»، گزارش می‌دهد و فراخواننده بعد از فراخوانی آن را بررسی می‌کند.

### آرگومان‌های وضعیت

وضعیت معمولاً آرگومانی از نوع `integer, intent(out)` در یک زیرروال است. طبق قرارداد، `0` یعنی همه‌چیز درست پیش رفته و هر مقدار دیگر نماینده‌ی یک نوع شکست است.

ثابت‌های نام‌دار که با `parameter` اعلام می‌شوند، همان‌طور که در [مفهوم مبانی][concept-basics] آمده، به هر مقدار یک اسم می‌دهند تا نه رویه و نه فراخوانندگانش لازم باشد عددها را به خاطر بسپارند:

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

- وضعیت را در همه‌ی مسیرهای رویه، از جمله مسیر موفق، تنظیم کنید.
- وقتی رویه شکست می‌خورد، نتایج دیگرش را بدون تغییر بگذارید، همان‌طور که `withdraw` مقدار `balance` را دست‌نخورده می‌گذارد.

فراخواننده پس از فراخوانی وضعیت را بررسی می‌کند و تصمیم می‌گیرد چه کار کند:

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

هیچ چیزی فراخواننده را مجبور نمی‌کند به وضعیت نگاه کند، پس یادتان باشد آن را بررسی کنید.

### پیام‌ها

وضعیت برای برنامه‌ای مناسب است که باید تصمیم بگیرد چه کار کند، اما یک انسان به کلمات نیاز دارد. یک تابع می‌تواند با استفاده از ساختار `select case` (از [مفهوم Select Case][concept-select-case]) و نتیجه‌ای از نوع `character(len=:), allocatable` (از [مفهوم رشته‌ها][concept-strings])، وضعیت را به یک پیام تبدیل کند:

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

یک زیرروال می‌تواند پیامی را از طریق آرگومانی از نوع `character(len=:), allocatable, intent(out)` برگرداند. چنین آرگومانی هنگام شروع زیرروال مقداری ندارد، پس پیش از خواندن یا افزودن به آن، مقداری به آن بدهید، مثلاً `""`.

### خطاهای `read`

یک `read` از روی یک رشته (از [مفهوم قالب‌بندی رشته‌ها][concept-string-formatting])، اگر متن عدد نباشد، برنامه را متوقف می‌کند. با `iostat=`، به‌جای آن یک وضعیت گزارش می‌دهد که اگر همه‌چیز درست پیش رفته باشد `0` است:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### توقف برنامه

`error stop` کل برنامه را یک‌جا پایان می‌دهد و یک خطا گزارش می‌کند:

```fortran
error stop "the account file is missing"
```

فقط برای خطاهایی از آن استفاده کنید که برنامه نمی‌تواند از آن‌ها بازیابی کند. رویه‌ای که دیگران آن را فراخوانی می‌کنند باید به‌جای آن یک وضعیت گزارش دهد و تصمیم را به فراخواننده بسپارد.

در این مسیر، `error stop` اجرای آزمون‌ها را پایان می‌دهد، پس هیچ آزمون بعدی اجرا نمی‌شود؛ آزمون‌ها هرگز انتظارش را ندارند.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
