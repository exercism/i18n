# 簡介

Lean 從不會悄悄混用型別：`Nat` 不是 `Int`，而想要 `Int` 的函式也不能直接接受 `Nat`。
但有些轉換永遠是安全的，Lean 會自動幫你插入。
這些自動轉換稱為強制轉型。

## 從 `Nat` 到 `Int`

每個自然數同時也是整數，所以只要需要 `Int` 的地方，Lean 就會把 `Nat` 轉成 `Int`。

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

在 `steps + change` 中，Lean 看到一個 `Nat` 和一個 `Int`，所以它會轉換 `steps`，然後在 `Int` 上做加法。

## `↑` 箭頭

當 Lean 顯示含有強制轉型的程式碼時，會用箭頭 `↑` 標出這個轉換。
`#check` 會顯示一個運算式及其型別，而不會對它求值。

```lean
#check steps + change -- ↑steps + change : Int
```

如果 Lean 不會自動猜到你需要的強制轉型，而你想要明確要求，就把你要的型別寫在值後面的括號裡：`(steps : Int)`。
這稱為型別註記。
你不需要自己寫 `↑`：那是 Lean 用來顯示它自己插入的強制轉型的方式。

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

第二行留在 `Nat` 上，而 `Nat` 的減法會在 `0` 停住。

## 沒有強制轉型的時候

把 `Int` 轉成 `Nat` 並不總是可行：`-7` 應該變成什麼呢？
所以這裡沒有強制轉型，Lean 會回報錯誤。
你必須自己選擇轉換方式：

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat` 會把負數變成 `0`，而 `natAbs` 會去掉正負號。

## 為你自己的型別定義強制轉型

`Coe α β` 實例會告訴 Lean 如何把 `α` 轉成 `β`。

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

Lean 只在型別不符時才會使用強制轉型。
如果你想直接取得轉換後的值，就把目標型別寫成型別註記：

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

只在轉換永遠安全且不會讓人意外的情況下使用強制轉型，就像上面這些例子。
