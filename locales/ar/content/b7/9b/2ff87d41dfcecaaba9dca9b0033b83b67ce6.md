# مقدمة

## أقنعة المصفوفات

*القناع* هو مصفوفة `logical` تختار بعض عناصر مصفوفة أخرى، وهي العناصر التي يكون القناع فيها `.true.`.
تنتج المقارنة على مصفوفة كاملة قناعًا، كما في [مفهوم عمليات المصفوفات][concept-array-operations]:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

تعمل العديد من الدوال المدمجة، مثل `mod`، على كل عنصر من عناصر المصفوفة أيضًا، وتدمج `.and.` و`.or.` و`.not.` الأقنعة عنصرًا بعنصر:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### الوسيط `mask`

تأخذ عمليات الاختزال مثل `sum` و`product` و`maxval` و`minval` وسيطًا اختياريًا هو `mask`، مما يجعلها تستخدم العناصر التي يكون فيها القناع `.true.` فقط.
ويُكتب باسمه، `mask=`، كما كُتب `dim=` مع `maxloc`:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### اختيار العناصر: `pack`

تُرجع `pack(array, mask)` مصفوفة جديدة تتكون من العناصر التي يكون فيها القناع `.true.`، بترتيبها الأصلي:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

حجم النتيجة هو عدد عناصر `.true.` في القناع، وهو ما تُرجعه `count`.

### الاختيار عنصرًا بعنصر: `merge` و`where`

تختار `merge(tsource, fsource, mask)`، لكل عنصر، العنصر المقابل من `tsource` حيث يكون القناع `.true.`، والعنصر المقابل من `fsource` حيث يكون القناع `.false.`.
تُعامَل القيمة المفردة على أنها تلك القيمة في كل عنصر:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

تؤدي عبارة `where` المهمة نفسها بأن تغيّر مصفوفة: فهي تُسند فقط إلى العناصر التي يكون فيها القناع `.true.`، وتترك العناصر الأخرى دون تغيير.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### البحث: `findloc`

تُرجع `findloc(array, value, dim=1)` موضع أول عنصر يساوي `value`، أو `0` إذا لم يوجد عنصر كهذا.
وكما في `maxloc`، يجعل `dim=1` الدالة تُرجع قيمة واحدة من النوع `integer`:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

البحث في قناع عن `.true.` يجد أول عنصر يحقق شرطًا:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
