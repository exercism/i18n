# 简介

新的派生类型可以*扩展*一个已有类型：它一开始就拥有已有类型的全部组件和类型绑定过程，还可以添加更多属于自己的组件和类型绑定过程。
这就是 Python、Java 和 C++ 所称的继承。

## 扩展类型

`extends`属性指定要扩展的类型，也就是*父类型*：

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

`bird`有两个组件：从`animal`继承来的`name`和它自己的`can_fly`，此外还有`animal`的绑定：

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

绑定到`animal`的过程接收一个声明为`class(animal)`的传递对象。
正如[类型绑定过程概念][concept-type-bound-procedures]所说，`class`也接受建立在`animal`之上的类型，因此同一个`describe`对`bird`也适用。

扩展类型还可以添加自己的绑定，例如`bird`中的`procedure :: fly`。
这样一来，只有`bird`以及扩展它的类型才有`fly`。

## 重写绑定

扩展类型可以通过在相同名称下绑定一个新过程，用自己的过程替换继承来的过程：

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

新过程必须接受与它所重写的过程相同的实参，名称、类型和 intent 都相同，并返回相同类型的结果。
只有传递对象会变，从`class(animal)`变成`class(bird)`，这样新过程就能使用`bird`新增的组件。

现在`polly%describe()`是`"Polly is a bird that flies"`，而任何其他动物仍然被描述为`"... is an animal"`。

## 多态

声明为`class(animal)`的形参可以接受一个`animal`或任何扩展它的类型。
当过程在这样的形参上调用绑定时，运行的是实际传入实参自身类型的绑定：

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

假设有鸟`polly`和一只名叫 Rex 的`animal`，`introduce(polly, rex)`会对第一个参数调用`bird_describe`，对第二个参数调用`describe`：

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

同一段代码对不同的类型会产生不同的行为：这称为*多态*。

## 抽象类型与延迟绑定

有时父类型只是一个模板，每种动物都应该是某种具体的动物，并且各有自己的叫声。
`abstract`类型不能有自己的值：这时`type(animal) :: a`会导致编译错误。
它可以声明一个`deferred`绑定，这种绑定没有过程，只有一个*接口*：也就是每个扩展类型中的过程都必须拥有的实参和结果。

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

`abstract interface`块描述这个过程，但没有过程体。
它为接口命名，这里是`sound_interface`，绑定的`procedure(...)`会引用这个名字。
`import :: animal`这一行让接口可以使用类型`animal`，而该类型定义在块之外。

于是，每个扩展`animal`的类型都必须重写`sound`，否则就会产生编译错误：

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
