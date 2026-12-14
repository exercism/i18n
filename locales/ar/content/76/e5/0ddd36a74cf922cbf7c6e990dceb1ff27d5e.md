# مقدمة

يمكن للنوع المشتق الجديد أن *يمدّ* نوعًا موجودًا: فهو يبدأ بجميع مكوّنات النوع الموجود وإجراءاته المرتبطة بالنوع، ويستطيع إضافة المزيد من عنده.
وهذا ما تسميه Python وJava وC++ بالوراثة.

## توسيع نوع

تحدد السمة `extends` النوع المراد توسيعه، أي *النوع الأب*:

```fortran
type :: animal
  character(len=:), allocatable :: name
contains
  procedure :: describe
end type animal

type, extends(animal) :: bird
  logical :: can_fly = .true.
end type bird
```

يمتلك `bird` مكوّنين: `name` القادم من `animal` و`can_fly` الخاص به، بالإضافة إلى ارتباط `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

الإجراء المرتبط بـ `animal` يأخذ كائنًا ممرَّرًا مُعلنًا بـ `class(animal)`.
وكما يوضّح [مفهوم الإجراءات المرتبطة بالنوع][concept-type-bound-procedures]، فإن `class` يقبل أيضًا الأنواع المبنية على `animal`، لذا يعمل الإجراء `describe` نفسه مع `bird`.

ويستطيع النوع الموسَّع أيضًا أن يضيف ارتباطات خاصة به، مثل `procedure :: fly` في `bird`.
عندئذ لا يمتلك `fly` إلا `bird` والأنواع التي توسّعه.

## تجاوز ارتباط

يستطيع النوع الموسَّع أن يستبدل إجراءً موروثًا بإجراء خاص به، وذلك بربط إجراء جديد بالاسم نفسه:

```fortran
type, extends(animal) :: bird
  logical :: can_fly = .true.
contains
  procedure :: describe => bird_describe
end type bird

...

function describe(self) result(text)
  class(animal), intent(in) :: self
  character(len=:), allocatable :: text

  text = self%name // " is an animal"
end function describe

function bird_describe(self) result(text)
  class(bird), intent(in) :: self
  character(len=:), allocatable :: text

  if (self%can_fly) then
    text = self%name // " is a bird that flies"
  else
    text = self%name // " is a bird that walks"
  end if
end function bird_describe
```

يجب أن يأخذ الإجراء الجديد الوسائط نفسها التي يأخذها الإجراء الذي يتجاوزه، بالأسماء والأنواع وقيم `intent` نفسها، وأن يُرجع نوع النتيجة نفسه.
لا يتغير سوى الكائن الممرَّر، من `class(animal)` إلى `class(bird)`، حتى يتمكن الإجراء الجديد من استخدام المكوّنات التي يضيفها `bird`.

الآن تُرجع `polly%describe()` النص `"Polly is a bird that flies"`، بينما يبقى أي حيوان آخر موصوفًا بـ `"... is an animal"`.

## تعدد الأشكال

الوسيط الصوري المُعلن بـ `class(animal)` يقبل `animal` أو أي نوع يوسّعه.
وعندما يستدعي إجراءٌ ارتباطًا على وسيط كهذا، فإن ارتباط النوع الفعلي للوسيط هو الذي يُنفَّذ:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

بمعطى الطائر `polly` وحيوان `animal` اسمه Rex، فإن `introduce(polly, rex)` تستدعي `bird_describe` للوسيط الأول و`describe` للثاني:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

الكود نفسه يعمل بشكل مختلف مع الأنواع المختلفة: وهذا ما يُسمى *تعدد الأشكال*.

## الأنواع المجردة والارتباطات المؤجلة

أحيانًا لا يكون النوع الأب إلا قالبًا، وينبغي أن يكون كل حيوان من نوع محدد، ولكلٍّ صوته الخاص.
النوع `abstract` لا يمكن أن تكون له قيم خاصة به: لذا فإن `type(animal) :: a` يؤدي إلى خطأ في الترجمة.
لكنه يستطيع الإعلان عن ارتباط `deferred`، وهو ارتباط بلا إجراء، له *واجهة* فقط: أي الوسائط والنتيجة التي يجب أن تتوفر في إجراء كل توسيع.

```fortran
type, abstract :: animal
  character(len=:), allocatable :: name
contains
  procedure(sound_interface), deferred :: sound
end type animal

abstract interface
  function sound_interface(self) result(noise)
    import :: animal
    class(animal), intent(in) :: self
    character(len=:), allocatable :: noise
  end function sound_interface
end interface
```

تصف كتلة `abstract interface` الإجراء دون جسم.
وتسمّي الواجهة، وهنا `sound_interface`، التي تشير إليها `procedure(...)` في الارتباط.
أما السطر `import :: animal` فيتيح للواجهة استخدام النوع `animal` المعرّف خارج الكتلة.

عندئذ يجب على كل نوع يوسّع `animal` أن يتجاوز `sound`، وإلا فسيحدث خطأ في الترجمة:

```fortran
type, extends(animal) :: dog
contains
  procedure :: sound => dog_sound
end type dog

...

function dog_sound(self) result(noise)
  class(dog), intent(in) :: self
  character(len=:), allocatable :: noise

  noise = self%name // " says Woof"
end function dog_sound
```

[concept-type-bound-procedures]: https://exercism.org/tracks/fortran/concepts/type-bound-procedures
