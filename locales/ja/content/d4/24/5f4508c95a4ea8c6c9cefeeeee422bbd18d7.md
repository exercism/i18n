# はじめに

Fortranは、初めて広く使われるようになった高水準プログラミング言語です。1957年に登場してからも開発が続けられており、特に科学技術計算の分野で今も広く使われています。

このトラックでは、言語の現代的な形式であるFortran 2008標準を使います。コードはGNU Fortranコンパイラー（GFortran）でコンパイルされ、テストされます。

## モジュール

このトラックでは、各解答は*モジュール*です。モジュールとは、定数と関数を入れておく、名前の付いた入れ物です。テストは別のプログラムにあり、そのプログラムがこのモジュールを使います。

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none`は、名前の宣言を忘れたときにコンパイラーがエラーを報告するように指示します。必ず書いてください。
- `contains`は、宣言と関数を分ける区切りです。
- `!`はコメントの始まりで、行の終わりまでがコメントになります。このシラバスでは、コード例の中の`! =>`が式の値を表します。

演習のファイルには、この骨組みがすでに用意されています。

## 宣言

Fortranは静的型付け言語です。各変数は固定の型を持ち、変数を使う前にその型を*宣言*します。この概念では、整数を表す`integer`という1つの型だけを使います。

```fortran
integer :: width
```

`parameter`属性を使うと定数を宣言できます。定数には必ず値を与える必要があり、その値は決して変わりません:

```fortran
integer, parameter :: sides = 4
```

## 算術

`+`、`-`、`*`はそれぞれ加算、減算、乗算を行い、括弧（`()`）も期待どおりに計算のまとまりを作ります。

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## 関数

ここに、1つの定数と2つの関数を持つモジュールを示します。1つ目は正方形の周りの長さを求め、2つ目は、正方形の外側に各辺の分だけ隙間を空けて置いた枠の周りの長さを求めます:

```fortran
module geometry
  implicit none

  integer, parameter :: sides = 4

contains

  integer function perimeter(length)
    integer, intent(in) :: length

    perimeter = sides * length
  end function perimeter

  integer function frame_length(length, gap)
    integer, intent(in) :: length
    integer, intent(in) :: gap
    integer :: outer_length

    outer_length = length + 2 * gap
    frame_length = perimeter(outer_length)
  end function frame_length

end module geometry
```

これらの関数を呼び出すと、次の結果になります:

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- 最初の行には、結果の型、続いて関数の名前と引数を書きます。
- 宣言はすべて、ほかのどの文よりも先に書きます。
- 引数もそれぞれ宣言する必要があります。`intent(in)`は、その引数を関数が読むだけであることを示します。
- 関数は、途中で必要になる値のために、`outer_length`のような独自の変数を宣言できます。
- 結果を設定するには、関数自身の名前に値を代入します。PythonやJava、JavaScriptのように、`return`に値を付けて書くことはできません。
- 関数はモジュールの定数を使うことができ、関数同士はどの順番で呼び出してもかまいません。

慣習として、名前は`frame_length`のように、小文字の単語をアンダースコアでつないだ形にします。
