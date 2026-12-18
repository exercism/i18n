# はじめに

Leanは型を暗黙のうちに混ぜることはありません。`Nat`は`Int`ではなく、`Int`を必要とする関数に`Nat`をそのまま渡すことはできません。ただし、常に安全な変換もあり、Leanがそのような変換を自動的に挿入してくれます。このような自動的な変換を強制変換と呼びます。

## `Nat`から`Int`へ

すべての自然数は整数でもあるので、Leanは`Int`が必要な場所では`Nat`を`Int`に変換します。

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

`steps + change`では、Leanは`Nat`と`Int`が1つずつあるのを認識し、`steps`を変換して加算を`Int`で行います。

## `↑`の矢印

Leanが強制変換を含むコードを表示するときは、その変換を矢印`↑`で示します。`#check`は式とその型を表示し、評価はしません。

```lean
#check steps + change -- ↑steps + change : Int
```

Leanが推測しない場所で強制変換を求めるときは、値のあとに欲しい型を括弧（`()`）で書きます：`(steps : Int)`。これは型の指定と呼ばれます。`↑`を自分で書く必要はありません。`↑`は、Leanが挿入した強制変換を表示するためのものです。

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

2行目は`Nat`のままなので、引き算は`0`で止まります。

## 強制変換がないとき

`Int`から`Nat`への変換は、常に可能とは限りません。`-7`は何になるべきでしょうか？　そのため強制変換はなく、Leanはエラーを報告します。変換は自分で選ぶ必要があります：

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat`は負の数を`0`にし、`natAbs`は符号を外します。

## 独自の型のための強制変換

`Coe α β`インスタンスは、`α`を`β`に変換する方法をLeanに伝えます。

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

Leanは型が一致しないときにだけ強制変換を使います。変換後の値を直接得たい場合は、変換先の型を型の指定として書きます：

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

強制変換は、ここで示したような、常に安全で意外性のない変換にだけ使います。
