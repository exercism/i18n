# はじめに

新しい派生型は、既存の型を*拡張*できます。既存の型が持つすべての成分と型束縛手続きを受け継いだ状態から始まり、独自の成分や型束縛手続きを追加できます。
Python、Java、C++では、これを継承と呼びます。

## 型を拡張する

`extends`属性には、拡張する対象の型、つまり*親型*を指定します。

```fortran
type :: animal
  character(len=:), allocatable :: name
contains
  procedure :: describe
end type animal

type, extends(animal) :: bird
  logical :: can_fly = .true.
end type bird
```

`bird`には、`animal`から受け継いだ`name`と独自の`can_fly`という2つの成分があり、さらに`animal`の束縛も持ちます。

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

`animal`に束縛された手続きは、`class(animal)`と宣言された渡しオブジェクトを受け取ります。
[型束縛手続きの概念][concept-type-bound-procedures]で説明しているとおり、`class`は`animal`を土台にした型も受け付けるので、同じ`describe`が`bird`でも動作します。

拡張型は、`bird`の`procedure :: fly`のように、独自の束縛も追加できます。
その場合、`fly`を持つのは`bird`と、それを拡張した型だけです。

## 束縛をオーバーライドする

拡張型では、同じ名前で新しい手続きを束縛することで、継承した手続きを独自の手続きに置き換えられます。

```fortran
type, extends(animal) :: bird
  logical :: can_fly = .true.
contains
  procedure :: describe => bird_describe
end type bird

...

function describe(self) result(text)
  class(animal), intent(in) :: self
  character(len=:), allocatable :: text

  text = self%name // " is an animal"
end function describe

function bird_describe(self) result(text)
  class(bird), intent(in) :: self
  character(len=:), allocatable :: text

  if (self%can_fly) then
    text = self%name // " is a bird that flies"
  else
    text = self%name // " is a bird that walks"
  end if
end function bird_describe
```

新しい手続きは、オーバーライドする手続きと同じ引数、つまり同じ名前・型・インテントを持つ必要があり、戻り値の型も同じでなければなりません。
変わるのは渡しオブジェクトだけで、`class(animal)`から`class(bird)`になります。これにより、新しい手続きは`bird`が追加した成分を使えます。

これで`polly%describe()`は`"Polly is a bird that flies"`になり、ほかの動物は引き続き`"... is an animal"`と説明されます。

## ポリモーフィズム

`class(animal)`と宣言された仮引数は、`animal`またはそれを拡張した任意の型を受け付けます。
手続きがそのような引数で束縛を呼び出すと、実引数自身の型の束縛が実行されます。

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

birdである`polly`と、Rexという名前の`animal`を用意すると、`introduce(polly, rex)`は1つ目に`bird_describe`を、2つ目に`describe`を呼び出します。

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

同じコードが型によって異なる動作をします。これが*ポリモーフィズム*です。

## 抽象型と遅延束縛

親型が単なるテンプレートで、すべての動物が固有の鳴き声を持つ具体的な種類の動物であるべき場合もあります。
`abstract`型はそれ自身の値を持つことができません。そのため、`type(animal) :: a`はコンパイルエラーになります。
`abstract`型は`deferred`束縛を宣言できます。この束縛には手続きがなく、*インターフェース*だけがあります。インターフェースとは、各拡張型の手続きが備える必要のある引数と戻り値のことです。

```fortran
type, abstract :: animal
  character(len=:), allocatable :: name
contains
  procedure(sound_interface), deferred :: sound
end type animal

abstract interface
  function sound_interface(self) result(noise)
    import :: animal
    class(animal), intent(in) :: self
    character(len=:), allocatable :: noise
  end function sound_interface
end interface
```

`abstract interface`ブロックは、本体を持たない手続きを記述します。
このブロックでは、インターフェースに名前を付けます。ここでは`sound_interface`で、束縛の`procedure(...)`がそのインターフェースを参照します。
`import :: animal`の行により、インターフェースはブロックの外で定義された型`animal`を使えます。

`animal`を拡張するすべての型は、`sound`をオーバーライドしなければなりません。そうしないとコンパイルエラーになります。

```fortran
type, extends(animal) :: dog
contains
  procedure :: sound => dog_sound
end type dog

...

function dog_sound(self) result(noise)
  class(dog), intent(in) :: self
  character(len=:), allocatable :: noise

  noise = self%name // " says Woof"
end function dog_sound
```

[concept-type-bound-procedures]: https://exercism.org/tracks/fortran/concepts/type-bound-procedures
