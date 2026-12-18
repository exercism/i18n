# 關於

## 預設值

參數可以有預設值。寫在參數的型別後面，並使用`:=`。

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

當你省略了有預設值的引數時，Lean 會使用預設值。在這裡，`scoreWithBonus 5`和`scoreWithBonus 5 1`是一樣的。

引數仍然按照順序傳入。因此，你只能省略呼叫中排在最後、且有預設值的引數。

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## 具名引數

你也可以用參數的名稱來傳入引數，寫成`(name := value)`。

```lean
#eval boxVolume 2 (height := 3) -- 60
```

這個呼叫保留了預設的`width`，但設定了`height`。如果只用位置引數，就沒有辦法跳過`width`。

具名引數可以用任何順序提供，也可以和位置引數混用。

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

具名引數也讓呼叫更容易閱讀，因為它們說明了每個值代表什麼。
