# مقدمة

## الأخطاء

ليس في Fortran استثناءات: لا يوجد `try` و`catch` كما في Python وJava وJavaScript. بدلًا من ذلك، يُبلّغ الإجراء الذي قد يفشل عما حدث عبر وسيط، هو *الحالة*، ويتحقق المستدعي منها بعد الاستدعاء.

### وسائط الحالة

تكون الحالة عادةً وسيطًا من النوع `integer, intent(out)` في إجراء فرعي.
بحسب الاصطلاح، تعني `0` أن كل شيء سار على ما يرام، وكل قيمة أخرى تمثّل نوعًا من الفشل.

الثوابت المسمّاة، المُعلنة بـ `parameter` كما في [مفهوم الأساسيات][concept-basics]، تمنح كل قيمة اسمًا، حتى لا يحتاج الإجراء ولا مستدعوه إلى تذكّر الأرقام:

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

- عيّن الحالة على كل مسار يمر به الإجراء، بما في ذلك المسار الناجح.
- عند فشل الإجراء، اترك نتائجه الأخرى دون تغيير، كما يترك `withdraw` قيمة `balance` كما هي.

يتحقق المستدعي من الحالة بعد الاستدعاء، ثم يقرر ما سيفعله:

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

لا شيء يُلزم المستدعي بالنظر إلى الحالة، لذا تذكّر أن تتحقق منها.

### الرسائل

تناسب الحالة البرنامجَ الذي عليه أن يقرر ما يفعل، أما الإنسان فيحتاج إلى كلمات.
يمكن للدالة أن تحوّل الحالة إلى رسالة، باستخدام تركيب `select case` من [مفهوم Select Case][concept-select-case]، ونتيجة من النوع `character(len=:), allocatable` من [مفهوم السلاسل النصية][concept-strings]:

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

يستطيع الإجراء الفرعي أن يعيد رسالة عبر وسيط `character(len=:), allocatable, intent(out)`.
ليس لهذا الوسيط قيمة عند بدء الإجراء الفرعي، لذا أعطه قيمة، مثل `""`، قبل قراءته أو الإضافة إليه.

### الأخطاء من `read`

إن قراءة `read` من سلسلة نصية، من [مفهوم تنسيق السلاسل النصية][concept-string-formatting]، توقف البرنامج إذا لم يكن النص عددًا.
أما مع `iostat=`، فتُبلّغ عن حالة بدلًا من ذلك، وهي `0` إذا سار كل شيء على ما يرام:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### إيقاف البرنامج

`error stop` يُنهي البرنامج كله دفعة واحدة، ويُبلّغ عن خطأ:

```fortran
error stop "the account file is missing"
```

استخدمه فقط مع الأخطاء التي لا يستطيع البرنامج التعافي منها.
أما الإجراء الذي يستدعيه آخرون فينبغي أن يُبلّغ عن حالة بدلًا من ذلك، ويترك القرار للمستدعي.

في هذا المسار، يُنهي `error stop` تشغيل الاختبارات، فلا تعمل أي اختبارات لاحقة؛ والاختبارات لا تتوقعه أبدًا.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
