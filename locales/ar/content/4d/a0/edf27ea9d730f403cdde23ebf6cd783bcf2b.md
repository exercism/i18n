# نبذة

## القيم الافتراضية

يمكن أن يكون للمعامل قيمة افتراضية.
اكتبها بعد نوع المعامل باستخدام `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

عندما تحذف وسيطًا له قيمة افتراضية، يستخدم Lean القيمة الافتراضية.
هنا، الاستدعاء `scoreWithBonus 5` مكافئ للاستدعاء `scoreWithBonus 5 1`.

تُمرَّر الوسائط بالترتيب كما هو.
لذلك لا يمكنك حذف الوسائط ذات القيم الافتراضية إلا في نهاية الاستدعاء.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## الوسائط المسماة

يمكنك أيضًا تمرير وسيط باسم معامله، ويُكتب بالصيغة `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

يحتفظ هذا الاستدعاء بقيمة `width` الافتراضية، لكنه يضبط `height`.
بالوسائط الموضعية وحدها، لن تكون هناك طريقة لتخطي `width`.

يمكن تمرير الوسائط المسماة بأي ترتيب، ويمكن مزجها مع الوسائط الموضعية.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

تسهّل الوسائط المسماة أيضًا قراءة الاستدعاء، لأنها توضح معنى كل قيمة.
