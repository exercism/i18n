# Introdução

Um novo tipo derivado pode *estender* um tipo que já existe: ele começa com todos os components e todos os procedimentos vinculados ao tipo do tipo existente, e pode acrescentar mais coisas próprias.
É o que Python, Java e C++ chamam de herança.

## Estendendo um tipo

O atributo `extends` nomeia o tipo a estender, o *tipo pai*:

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

Um `bird` tem dois components, o `name` que vem de `animal` e o seu próprio `can_fly`, além do vínculo de `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Um procedimento vinculado a `animal` recebe um objeto passado declarado como `class(animal)`.
Como diz o [conceito Type-Bound Procedures][concept-type-bound-procedures], `class` também aceita os tipos construídos sobre `animal`, então o mesmo `describe` funciona para um `bird`.

Um tipo estendido também pode acrescentar vínculos próprios, como `procedure :: fly` em `bird`.
Aí só um `bird`, e os tipos que estendem `bird`, passam a ter `fly`.

## Sobrescrevendo um vínculo

Um tipo estendido pode substituir um procedimento herdado por um próprio, vinculando um novo procedimento com o mesmo nome:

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

O novo procedimento precisa receber os mesmos argumentos do que ele sobrescreve, com os mesmos nomes, tipos e `intent`, e retornar o mesmo tipo de resultado.
Só o objeto passado muda, de `class(animal)` para `class(bird)`, para que o novo procedimento possa usar os components que `bird` acrescenta.

Agora `polly%describe()` é `"Polly is a bird that flies"`, enquanto qualquer outro animal continua sendo descrito como `"... is an animal"`.

## Polimorfismo

Um argumento fictício declarado como `class(animal)` aceita um `animal` ou qualquer tipo que o estenda.
Quando um procedimento chama um vínculo em um argumento assim, o que roda é o vínculo do tipo do argumento real:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Dado o pássaro `polly` e um `animal` chamado Rex, `introduce(polly, rex)` chama `bird_describe` para o primeiro e `describe` para o segundo:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

O mesmo código funciona de forma diferente para tipos diferentes: isso se chama *polimorfismo*.

## Tipos abstratos e vínculos `deferred`

Às vezes o tipo pai é só um modelo, e todo animal deveria ser um tipo específico de animal, cada um com o seu próprio som.
Um tipo `abstract` não pode ter valores próprios: `type(animal) :: a` passa a ser um erro de compilação.
Ele pode declarar um vínculo `deferred`, que não tem procedimento, só uma *interface*: os argumentos e o resultado que o procedimento de cada extensão precisa ter.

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
Ele dá nome à interface, aqui `sound_interface`, que o `procedure(...)` do vínculo referencia.
A linha `import :: animal` permite que a interface use o tipo `animal`, que é definido fora do bloco.

Todo tipo que estende `animal` precisa então sobrescrever `sound`, ou vira um erro de compilação:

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
