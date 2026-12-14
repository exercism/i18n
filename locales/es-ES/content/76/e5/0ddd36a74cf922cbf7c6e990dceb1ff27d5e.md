# Introducción

Un nuevo tipo derivado puede *extender* un tipo existente: hereda todos sus componentes y procedimientos vinculados al tipo, y puede añadir más propios.
Esto es lo que Python, Java y C++ llaman herencia.

## Extender un tipo

El atributo `extends` indica el tipo que se va a extender, el *tipo padre*:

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

Un `bird` tiene dos componentes, `name` heredado de `animal` y su propio `can_fly`, y el enlace de `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Un procedimiento vinculado a `animal` recibe un objeto pasado declarado `class(animal)`.
Como explica el [concepto de procedimientos vinculados al tipo][concept-type-bound-procedures], `class` también acepta los tipos construidos a partir de `animal`, así que el mismo `describe` funciona para un `bird`.

Un tipo extendido también puede añadir sus propios enlaces, como `procedure :: fly` en `bird`.
Entonces solo un `bird`, y los tipos que lo extienden, tienen `fly`.

## Sobrescribir un enlace

Un tipo extendido puede reemplazar un procedimiento heredado por uno propio, enlazando un nuevo procedimiento con el mismo nombre:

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

El nuevo procedimiento debe recibir los mismos argumentos que el que sobrescribe, con los mismos nombres, tipos e intenciones, y devolver el mismo tipo de resultado.
Lo único que cambia es el objeto pasado, de `class(animal)` a `class(bird)`, para que el nuevo procedimiento pueda usar los componentes que añade `bird`.

Ahora `polly%describe()` es `"Polly is a bird that flies"`, mientras que cualquier otro animal se sigue describiendo como `"... is an animal"`.

## Polimorfismo

Un argumento ficticio declarado `class(animal)` acepta un `animal` o cualquier tipo que lo extienda.
Cuando un procedimiento llama a un enlace de ese argumento, se ejecuta el enlace correspondiente al tipo del argumento real:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Con el ave `polly` y un `animal` llamado Rex, `introduce(polly, rex)` llama a `bird_describe` para el primero y a `describe` para el segundo:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

El mismo código funciona de forma distinta para tipos distintos: esto se llama *polimorfismo*.

## Tipos abstractos y enlaces diferidos

A veces el tipo padre es solo una plantilla, y todo animal debe ser un tipo concreto de animal, cada uno con su propio sonido.
Un tipo `abstract` no puede tener valores propios: `type(animal) :: a` es entonces un error de compilación.
Puede declarar un enlace `deferred`, que no tiene procedimiento, solo una *interfaz*: los argumentos y el resultado que debe tener el procedimiento de cada extensión.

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

El bloque `abstract interface` describe el procedimiento, sin cuerpo.
Nombra la interfaz, aquí `sound_interface`, a la que hace referencia el `procedure(...)` del enlace.
La línea `import :: animal` permite que la interfaz use el tipo `animal`, que está definido fuera del bloque.

Todo tipo que extienda `animal` debe entonces sobrescribir `sound`, o se producirá un error de compilación:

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
