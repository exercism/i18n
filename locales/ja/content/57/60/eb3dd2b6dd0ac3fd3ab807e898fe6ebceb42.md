# はじめに

## エラー

Fortranには例外がありません。PythonやJava、JavaScriptにあるような`try`と`catch`は存在しません。
代わりに、失敗する可能性のある手続きは、引数である*ステータス*を通じて何が起きたかを報告し、呼び出し元は呼び出しのあとにそれを確認します。

### ステータス引数

ステータスは通常、サブルーチンの`integer, intent(out)`引数です。
慣例として、`0`はすべてがうまくいったことを意味し、それ以外の値はそれぞれ何らかの失敗の種類を表します。

[基礎の概念][concept-basics]で説明したように、`parameter`で宣言する名前付き定数を使えば、それぞれの値に名前を付けられます。そうすれば、手続きも呼び出し元も数値を覚えておく必要がありません。

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- 成功した場合も含め、手続きのどの経路でもステータスを設定しましょう。
- 手続きが失敗したときは、`withdraw`が`balance`をそのままにするように、ほかの結果も変更しないようにしましょう。

呼び出し元は呼び出しのあとにステータスを確認し、どうするかを決めます。

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

呼び出し元がステータスを見ることを強制する仕組みはありません。そのため、必ず確認するようにしましょう。

### メッセージ

ステータスは、どうするかを決める必要があるプログラムには向いていますが、人には言葉が必要です。
関数を使えば、[Select Caseの概念][concept-select-case]で扱う`select case`構文と、[文字列の概念][concept-strings]で扱う`character(len=:), allocatable`の戻り値を使って、ステータスをメッセージに変えられます。

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

サブルーチンでは、`character(len=:), allocatable, intent(out)`の引数を通じてメッセージを返せます。
このような引数は、サブルーチンが始まった時点では値を持ちません。そのため、読み取ったり文字を追加したりする前に、`""`などの値を入れておいてください。

### `read`からのエラー

[文字列フォーマットの概念][concept-string-formatting]で扱う文字列からの`read`は、テキストが数値でない場合にプログラムを停止します。
`iostat=`を付けると、代わりにステータスを報告します。すべてがうまくいった場合は`0`です。

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### プログラムを停止する

`error stop`はプログラム全体を即座に終了し、エラーを報告します。

```fortran
error stop "the account file is missing"
```

プログラムが回復できないエラーにだけ使います。
ほかのコードから呼び出される手続きは、代わりにステータスを報告し、呼び出し元に判断を任せるべきです。

このトラックでは、`error stop`を使うとテストの実行が終了し、そのあとのテストは実行されません。テストが`error stop`を期待することはありません。

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
