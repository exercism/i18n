# はじめに

## Select Case

### `select case`構文

1つの値を複数の定数と比較する必要があるときは、[条件分岐の概念][concept-conditionals]で扱う`else if`ブロックの連鎖より、`select case`構文のほうがわかりやすいことがよくあります：

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

`select case`のあとに書く値が*セレクター*です。
Fortranは、セレクターに一致する値を持つ`case`のブロックを実行し、そのあと`end select`の後ろへ進みます。

- 1つの`case`には、カンマで区切って複数の値を並べられます。
- ほかのどの`case`にも一致しないときは、`case default`が実行されます。
  これがない場合、何にも一致しなければ何も実行されません。
- CやJavaScriptの`switch`、またJavaの従来の`switch`と違い、あるブロックが次のブロックへ流れ込むことはありません。そのため`break`はありません。
- 同じ値を複数の`case`に書くことはできません。書くとコンパイラーがエラーを報告します。

### 範囲

`case`では、コロンを使って値の範囲に一致させられます。両端の値も範囲に含まれます。
端のどちらか一方は省略できます：

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### 文字列

セレクターは`integer`、`character`、`logical`のいずれかでなければならず、浮動小数点数は使えません。
文字列のセレクターは、[文字列の概念][concept-strings]で扱う`==`と同じように、各値と比較されます：

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

各`case`に書く値は、リテラルなどの定数でなければなりません。変数は使えません。

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
