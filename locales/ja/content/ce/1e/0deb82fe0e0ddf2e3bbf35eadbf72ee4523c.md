# はじめに

## 文字列

### `character`型

Fortranの文字列型は`character`と呼ばれます。
文字列リテラルは、二重引用符または一重引用符で囲んで書きます：

```fortran
"Hello"
'Hello'
```

すべての`character`値には*長さ*があり、それは型の一部です。
`character(len=n)`で宣言した変数は、常にちょうど`n`文字を保持します。
短い値は末尾に空白が埋められ、長い値は切り詰められます：

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

`character :: initial`のように長さを指定しない場合、長さは1になります。

定数は、`len=*`を使うと、値から長さを決められます：

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

このシラバスでは、文字列である結果を二重引用符で示し、末尾の空白も見えるようにしています。

### 引数と結果としての文字列

文字列を受け取る関数では、`len=*`を使って宣言し、どの長さの文字列も受け取れるようにします。

`character(len=:), allocatable`で宣言した変数は、*長さが後から決まる*ようになっており、代入された値の長さになります。
文字列を返す関数は通常、結果をこの方法で宣言し、必要な長さちょうどの結果になるようにします。
このような関数には`result`節が必要です。`result`節によって結果に独自の名前が付き、ほかの変数と同じように宣言できます。
この例では結果の名前を`greeting`とし、関数は`greet`ではなく`greeting`に代入して結果を設定します：

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### 長さと空白

| 関数          | 結果                                               |
| ------------- | -------------------------------------------------- |
| `len(s)`      | `s`の長さ（末尾の空白を含む）                      |
| `trim(s)`     | 末尾の空白を除いた`s`                              |
| `adjustl(s)`  | 先頭の空白を末尾に移した`s`                        |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl`は文字列の長さを保つので、`trim(adjustl(s))`を使うと両端の空白を取り除けます。

### 文字列の連結

`//`演算子は2つの文字列を連結します。
結果の長さは2つの文字列の長さの合計なので、1つ目の文字列の末尾の空白は途中に残ります：

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### 部分文字列

`s(i:j)`は、`s`の`i`番目から`j`番目までの部分で、両端を含みます。
位置は1から始まり、どちらの端も省略できます：

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

`j`が`i`より小さい場合、部分文字列は空です。
そうでない場合、どちらの位置も文字列の範囲内にある必要があります。コンパイラーは通常これを確認できないため、位置を間違えると誤った結果になったり、クラッシュしたりします。

### 検索

`index(s, sub)`は、`s`の中で`sub`が最初に現れる位置を返します。現れない場合は`0`です：

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### 文字列の比較

`==`と`/=`は文字列を比較します。
長さの異なる2つの文字列を比較する前に、Fortranは短い方に空白を埋めるので、末尾の空白は違いになりません：

```fortran
"abc" == "abc   "   ! => .true.
```
