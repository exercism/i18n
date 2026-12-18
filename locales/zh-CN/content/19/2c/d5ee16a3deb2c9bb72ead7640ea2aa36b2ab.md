# 简介

Lean 从不悄悄混用类型：`Nat`不是`Int`，需要`Int`的函数也不能直接接收`Nat`。不过，有些转换总是安全的，Lean 会自动替你插入。这些自动转换称为强制转换。

## 从`Nat`到`Int`

每个自然数也都是整数，因此凡是需要`Int`的地方，Lean 都会把`Nat`转换成`Int`。

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

在`steps + change`中，Lean 看到一个`Nat`和一个`Int`，于是转换`steps`，并在`Int`上做加法。

## `↑`箭头

当 Lean 展示带有强制转换的代码时，会用箭头`↑`标出这次转换。`#check`会显示一个表达式及其类型，而不会对它求值。

```lean
#check steps + change -- ↑steps + change : Int
```

如果要在 Lean 不会自动推断的地方使用强制转换，就在值的后面用括号写出你想要的类型：`(steps : Int)`。

这叫作类型标注。你不需要自己写`↑`：它是 Lean 显示自己插入的强制转换的方式。

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

第二行仍然留在`Nat`上，而在`Nat`上，减法减到`0`就会停住。

## 没有强制转换时

把`Int`转换成`Nat`并不总是可行：`-7`应该变成什么？所以没有对应的强制转换，Lean 会报告错误。你必须自己选择一种转换方式：

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat`会把负数变成`0`，而`natAbs`会去掉符号。

## 自定义类型的强制转换

`Coe α β`实例告诉 Lean 如何把`α`变成`β`。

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

Lean 只在类型不匹配时使用强制转换。如果你想直接得到转换后的值，就把目标类型写成类型标注：

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

只对总是安全且不出人意料的转换使用强制转换，就像这些例子一样。
