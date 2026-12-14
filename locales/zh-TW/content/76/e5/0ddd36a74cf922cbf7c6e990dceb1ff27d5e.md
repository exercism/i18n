# 簡介

新的衍生型別可以*擴充*既有的型別：它一開始就擁有既有型別的所有元件和型別綁定程序，並且可以再加入自己專屬的內容。
這就是 Python、Java 和 C++ 所稱的繼承。

## 擴充型別

`extends` 屬性用來指定要擴充的型別，也就是*父型別*：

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

一個 `bird` 有兩個元件，來自 `animal` 的 `name` 和自己的 `can_fly`，另外還有 `animal` 的綁定：

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

綁定到 `animal` 的程序，接收的傳入物件宣告為 `class(animal)`。
如同[型別綁定程序的概念][concept-type-bound-procedures]所說，`class` 也接受建立在 `animal` 之上的型別，所以同一個 `describe` 對 `bird` 一樣適用。

擴充後的型別也可以加入自己的綁定，例如 `bird` 裡的 `procedure :: fly`。
這麼一來，只有 `bird` 以及擴充它的型別才擁有 `fly`。

## 覆寫綁定

擴充的型別可以用自己的程序取代繼承來的程序，方法是在同一個名稱下綁定新的程序：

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

新程序必須接受和被覆寫的程序相同的引數，名稱、型別和 intent 都要相同，而且回傳相同型別的結果。
唯一改變的是傳入物件，從 `class(animal)` 換成 `class(bird)`，讓新程序可以使用 `bird` 新增的元件。

現在 `polly%describe()` 是 `"Polly is a bird that flies"`，而其他動物仍然被描述成 `"... is an animal"`。

## 多型

宣告為 `class(animal)` 的虛擬引數可以接受 `animal` 或任何擴充它的型別。
當程序在這樣的引數上呼叫綁定時，實際執行的是實際引數本身型別的綁定：

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

以鳥 `polly` 和名叫 Rex 的 `animal` 為例，`introduce(polly, rex)` 對前者呼叫 `bird_describe`，對後者呼叫 `describe`：

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

同一段程式碼會因為型別不同而有不同的行為：這就叫做*多型*。

## 抽象型別與延遲綁定

有時候父型別只是一個範本，每個動物都應該是某種特定的動物，各自有自己的叫聲。
`abstract` 型別不能有自己的值，所以 `type(animal) :: a` 會是編譯錯誤。
它可以宣告 `deferred` 綁定，這種綁定沒有程序，只有一個*介面*：也就是每個擴充型別的程序都必須具備的引數和結果。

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

`abstract interface` 區塊描述程序的樣貌，但沒有主體。
它為介面命名，這裡是 `sound_interface`，而綁定的 `procedure(...)` 指的就是這個介面。
`import :: animal` 這一行讓介面可以使用定義在區塊外的型別 `animal`。

如此一來，每個擴充 `animal` 的型別都必須覆寫 `sound`，否則就是編譯錯誤：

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
