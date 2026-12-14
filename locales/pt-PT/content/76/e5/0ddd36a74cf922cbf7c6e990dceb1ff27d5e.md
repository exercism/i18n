# Introdução

Um novo tipo derivado pode *estender* um tipo existente: começa com todos os components e procedimentos ligados ao tipo do tipo existente e pode acrescentar outros seus.
É isto que Python, Java e C++ chamam herança.

## Estender um tipo

O atributo `extends` indica o tipo a estender, o *tipo progenitor*:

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

Um `bird` tem dois components, `name`, que vem de `animal`, e o seu próprio `can_fly`, além da ligação de `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Um procedimento ligado a `animal` recebe um objeto passado declarado como `class(animal)`.
Como diz o [conceito de procedimentos ligados ao tipo][concept-type-bound-procedures], `class` também aceita os tipos construídos a partir de `animal`, por isso o mesmo `describe` funciona para um `bird`.

Um tipo estendido também pode acrescentar ligações próprias, como `procedure :: fly` em `bird`.
Só um `bird`, e os tipos que o estendem, passam então a ter `fly`.

## Substituir uma ligação

Um tipo estendido pode substituir um procedimento herdado por um seu, ligando um novo procedimento com o mesmo nome:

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

O novo procedimento tem de receber os mesmos argumentos que o procedimento que substitui, com os mesmos nomes, tipos e intents, e devolver o mesmo tipo de resultado.
Só o objeto passado muda, de `class(animal)` para `class(bird)`, para que o novo procedimento possa usar os components que `bird` acrescenta.

Agora `polly%describe()` é `"Polly is a bird that flies"`, enquanto qualquer outro animal continua a ser descrito como `"... is an animal"`.

## Polimorfismo

Um argumento fictício declarado como `class(animal)` aceita um `animal` ou qualquer tipo que o estenda.
Quando um procedimento chama uma ligação num argumento deste tipo, é executada a ligação do tipo do argumento real:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Dado o `bird` `polly` e um `animal` chamado Rex, `introduce(polly, rex)` chama `bird_describe` para o primeiro e `describe` para o segundo:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

O mesmo código funciona de forma diferente para tipos diferentes: a isto chama-se *polimorfismo*.

## Tipos abstratos e ligações diferidas

Por vezes o tipo progenitor é apenas um modelo, e cada animal deve ser um tipo específico de animal, cada um com o seu próprio som.
Um tipo `abstract` não pode ter valores próprios: `type(animal) :: a` dá então um erro de compilação.
Pode declarar uma ligação `deferred`, que não tem procedimento, apenas uma *interface*: os argumentos e o resultado que o procedimento de cada extensão tem de ter.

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

O bloco `abstract interface` descreve o procedimento, sem corpo.
Dá nome à interface, aqui `sound_interface`, à qual o `procedure(...)` da ligação faz referência.
A linha `import :: animal` permite à interface usar o tipo `animal`, que está definido fora do bloco.

Todos os tipos que estendem `animal` têm então de substituir `sound`, caso contrário dá erro de compilação:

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
