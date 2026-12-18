# 概要

## デフォルト値

仮引数にはデフォルト値を設定できます。仮引数の型のあとに`:=`を付けて書きます。

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

デフォルト値がある引数を省略すると、Leanはデフォルト値を使います。ここでは、`scoreWithBonus 5`は`scoreWithBonus 5 1`と同じです。

引数はこれまでどおり順番に渡されます。そのため、デフォルト値がある引数は、呼び出しの末尾でしか省略できません。

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## 名前付き引数

引数は、仮引数の名前を指定して渡すこともできます。`(name := value)`のように書きます。

```lean
#eval boxVolume 2 (height := 3) -- 60
```

この呼び出しでは、`width`はデフォルト値のままにして、`height`を設定しています。位置引数だけでは、`width`を飛ばす方法はありません。

名前付き引数はどの順番で書いてもかまいません。位置引数と混ぜて使うこともできます。

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

名前付き引数を使うと、それぞれの値が何を意味するのかがはっきりするので、呼び出しが読みやすくなります。
