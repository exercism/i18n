# مقدمة

لا يخلط Lean بين الأنواع بصمت أبدًا: `Nat` ليس `Int`، والدالة التي تريد `Int` لا يمكنها أخذ `Nat` كما هو.
لكن بعض التحويلات آمنة دائمًا، ويدرجها Lean لك.
تُسمّى هذه التحويلات التلقائية تحويلات ضمنية.

## من `Nat` إلى `Int`

كل عدد طبيعي هو أيضًا عدد صحيح، لذا يحوّل Lean أي `Nat` إلى `Int` حيثما كان `Int` مطلوبًا.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

في `steps + change`، يرى Lean قيمة من نوع `Nat` وأخرى من نوع `Int`، فيحوّل `steps` ويجري الجمع على `Int`.

## سهم `↑`

عندما يعرض Lean كودًا يحتوي على تحويل ضمني، يعلّم التحويل بسهم هو `↑`.
يعرض `#check` تعبيرًا ونوعه، دون تقييمه.

```lean
#check steps + change -- ↑steps + change : Int
```

لطلب تحويل ضمني حيث لا يخمّنه Lean، اكتب النوع الذي تريده بعد القيمة، بين قوسين: `(steps : Int)`.
يُسمّى هذا إسناد النوع.
لست بحاجة إلى كتابة `↑` بنفسك: فهي الطريقة التي يعرض بها Lean تحويلًا ضمنيًا أدرجه.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

يبقى السطر الثاني على `Nat`، حيث يتوقف الطرح عند `0`.

## عندما لا يوجد تحويل ضمني

ليس تحويل `Int` إلى `Nat` ممكنًا دائمًا: فماذا يجب أن يصبح `-7`؟
لذلك لا يوجد تحويل ضمني، ويُظهر Lean خطأً.
عليك أن تختار التحويل بنفسك:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

تحوّل `toNat` الأعداد السالبة إلى `0`، وتحذف `natAbs` الإشارة.

## تحويلات ضمنية لأنواعك

تخبر نسخة `Coe α β` Lean بكيفية تحويل `α` إلى `β`.

```lean
structure Meters where
  value : Nat
  deriving Repr

structure Kilometers where
  value : Nat
  deriving Repr

instance : Coe Kilometers Meters where
  coe km := { value := km.value * 1000 }

def walk (distance : Meters) : String :=
  s!"walking {distance.value} m"

#eval walk ({ value := 3 } : Kilometers) -- "walking 3000 m"
```

لا يستخدم Lean تحويلًا ضمنيًا إلا عندما لا يتطابق النوعان.
إذا أردت القيمة المحوّلة مباشرة، فاكتب النوع الهدف كإسناد نوع:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

استخدم التحويلات الضمنية فقط للتحويلات الآمنة دائمًا وغير المفاجئة، مثل هذه.
