# مقدمة

كانت Fortran أول لغة برمجة عالية المستوى واسعة الانتشار.
ظهرت أول مرة عام 1957، ولا تزال تُطوَّر وتُستخدم على نطاق واسع، وخاصة في الحوسبة العلمية.

يستخدم هذا المسار صيغة حديثة من اللغة، وهي معيار Fortran 2008.
يُترجَم كودك ويُختبر بمترجم GNU Fortran، أي GFortran.

## الوحدات

في هذا المسار، كل حل هو *وحدة*، أي حاوية مسمّاة للثوابت والدوال.
توجد الاختبارات في برنامج منفصل يستخدم وحدتك.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- تُخبر `implicit none` المترجم أن يُبلّغ عن خطأ إذا نسيت الإعلان عن اسم.
  احرص دائمًا على تضمينها.
- تفصل `contains` الإعلانات عن الدوال.
- تبدأ `!` تعليقًا يمتد إلى نهاية السطر.
  في هذا المنهج، يدل `! =>` في مثال الكود على قيمة تعبير.

تحتوي ملفات التمرين بالفعل على هذا الهيكل لك.

## الإعلانات

Fortran لغة ذات أنواع ثابتة: لكل متغير نوع ثابت *تُعلن* عنه قبل استخدام المتغير.
لا يستخدم هذا المفهوم إلا نوعًا واحدًا هو `integer`، للأعداد الصحيحة.

```fortran
integer :: width
```

تُعلن السمة `parameter` عن ثابت.
ويجب إعطاؤه قيمة لا تتغير أبدًا:

```fortran
integer, parameter :: sides = 4
```

## العمليات الحسابية

تجمع `+` وتطرح `-` وتضرب `*`، وتجمّع الأقواس الهلالية كما تتوقع.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## الدوال

إليك وحدة فيها ثابت ودالتان.
تجد الأولى محيط مربع، وتجد الثانية طول إطار موضوع خارج المربع مع فجوة على كل جانب:

```fortran
module geometry
  implicit none

  integer, parameter :: sides = 4

contains

  integer function perimeter(length)
    integer, intent(in) :: length

    perimeter = sides * length
  end function perimeter

  integer function frame_length(length, gap)
    integer, intent(in) :: length
    integer, intent(in) :: gap
    integer :: outer_length

    outer_length = length + 2 * gap
    frame_length = perimeter(outer_length)
  end function frame_length

end module geometry
```

يعطي استدعاء الدالتين هذه النتائج:

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- يعطي السطر الأول نوع النتيجة، ثم اسم الدالة ووسائطها.
- تأتي جميع الإعلانات أولًا، قبل أي عبارات أخرى.
- يجب الإعلان عن كل وسيط أيضًا.
  تدل `intent(in)` على أن الدالة تقرأه فقط.
- يمكن للدالة أن تعلن متغيرات خاصة بها، مثل `outer_length`، للقيم التي تحتاجها في الطريق.
- لتعيين النتيجة، أسنِد قيمة إلى اسم الدالة نفسها.
  لا يمكنك كتابة `return` مع قيمة، كما تفعل في Python أو Java أو JavaScript.
- يمكن للدوال أن تستخدم ثوابت الوحدة، وأن تستدعي بعضها بعضًا بأي ترتيب.

بحسب الاصطلاح، تكون الأسماء كلمات بحروف صغيرة تفصل بينها شرطات سفلية، مثل `frame_length`.
