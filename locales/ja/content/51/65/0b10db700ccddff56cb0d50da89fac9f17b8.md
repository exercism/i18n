# はじめに

## 条件分岐

### 比較演算子

Fortranには、2つの数値を比較して`logical`の結果を返す比較演算子が6つあります。詳しくは[真偽値の概念][concept-booleans]を参照してください。

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

「等しくない」は`/=`であり、ほかの多くの言語のように`!=`ではありません。Fortranでは`!`がコメントの始まりです。

比較で`integer`と`double precision`が混在する場合、[数値の概念][concept-numbers]で扱う算術と同じように、まず整数が変換されます。

`double precision`の計算結果はほとんど正確ではないので、`==`で比較しないでください。代わりに、差が*許容誤差*と呼ばれる小さな数より小さいことを確認します。許容誤差には、例えば`1.0d-9`（0.000000001）のような値を使います。

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

比較は算術のあとに、`.and.`や`.or.`などの論理演算子より前に適用されます。そのため、括弧は必要ありません。

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

比較は連鎖できません。`1 <= n <= 5`はコンパイルエラーになり、`if`の中では`Syntax error in IF-expression`と表示されるだけです。代わりに`1 <= n .and. n <= 5`と書きます。

### `if`構文

`if`構文は、条件が真のときだけ文のブロックを実行します。条件は常に括弧で囲み、そのあとに`then`を続けます。条件は`logical`でなければなりません。`n`が`integer`の`if (n)`はコンパイルエラーです。

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

`else if`ブロックではさらに条件を評価し、どの条件も真でない場合に`else`ブロックが実行されます。Fortranは条件を上から順に評価し、最初に真になった条件のブロックだけを実行します。

```fortran
integer function sign_of(n)
  integer, intent(in) :: n

  if (n < 0) then
    sign_of = -1
  else if (n == 0) then
    sign_of = 0
  else
    sign_of = 1
  end if
end function sign_of

! sign_of(-5)  ! => -1
! sign_of(0)   ! => 0
! sign_of(42)  ! => 1
```

関数では、どの経路でも結果が設定されるようにしてください。そうしないと、関数が意味のない値を返す可能性があります。

### `if`文

1つの文だけの場合は、`then`や`end if`を書かない1行形式があります。

```fortran
if (n < 0) n = 0
```

この形式では`else`を使えません。

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
