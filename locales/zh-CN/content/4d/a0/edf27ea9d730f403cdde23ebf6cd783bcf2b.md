# 关于

## 默认值

形参可以有默认值。
在形参的类型后面用 `:=` 写出它。

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

如果你省略了带有默认值的实参，Lean 就会使用默认值。
这里，`scoreWithBonus 5` 和 `scoreWithBonus 5 1` 是同一次调用。

实参仍然按顺序传递。
因此，你只能省略位于调用末尾、带默认值的实参。

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## 命名实参

你也可以按形参的名字来传递实参，写成 `(name := value)`。

```lean
#eval boxVolume 2 (height := 3) -- 60
```

这次调用保留了 `width` 的默认值，但设置了 `height`。
如果只用位置实参，就没有办法跳过 `width`。

命名实参可以按任意顺序给出，也可以与位置实参混用。

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

命名实参还能让调用更容易看懂，因为它们说明了每个值代表什么。
