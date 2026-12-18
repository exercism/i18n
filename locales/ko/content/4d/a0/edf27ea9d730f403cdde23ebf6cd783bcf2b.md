# 개요

## 기본값

매개변수에는 기본값을 지정할 수 있어요.
기본값은 매개변수의 타입 뒤에 `:=`로 써요.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

기본값이 있는 인자를 생략하면 Lean은 기본값을 사용해요.
여기서 `scoreWithBonus 5`는 `scoreWithBonus 5 1`과 같아요.

인자는 여전히 순서대로 전달해요.
그래서 기본값이 있는 인자는 호출의 끝에서만 생략할 수 있어요.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## 명명된 인자

매개변수의 이름을 써서 인자를 전달할 수도 있어요.
이름은 `(name := value)`처럼 써요.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

이 호출은 `width`의 기본값은 그대로 두고 `height`만 지정해요.
위치 인자만으로는 `width`를 건너뛸 방법이 없어요.

명명된 인자는 순서와 상관없이 전달할 수 있고, 위치 인자와 섞어서 써도 돼요.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

명명된 인자는 각 값이 무엇을 뜻하는지 알려 주기 때문에 호출을 더 읽기 쉽게 만들어요.
