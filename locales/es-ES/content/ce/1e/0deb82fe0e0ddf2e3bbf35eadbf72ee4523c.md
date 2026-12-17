# Introducción

## Cadenas de caracteres

### El tipo `character`

El tipo de cadena de caracteres de Fortran se llama `character`.
Un literal de string se escribe entre comillas dobles o simples:

```fortran
"Hello"
'Hello'
```

Cada valor `character` tiene una *longitud*, que forma parte de su tipo.
Una variable declarada con `character(len=n)` siempre contiene exactamente `n` caracteres.
Un valor más corto se rellena con espacios en blanco al final, y uno más largo se recorta:

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

Sin longitud, como en `character :: initial`, la longitud es 1.

Una constante puede tomar su longitud de su valor, con `len=*`:

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

En este temario, los resultados de tipo string se muestran con comillas dobles, para que se vean los espacios en blanco de los extremos.

### Strings como argumentos y resultados

Una función que recibe un string lo declara con `len=*`, para que acepte un string de cualquier longitud.

Una variable declarada con `character(len=:), allocatable` tiene una *longitud diferida*: adopta la longitud de lo que se le asigne.
Una función que devuelve un string suele declarar su resultado de esta forma, para que el resultado tenga exactamente la longitud que necesita.
Esa función necesita la cláusula `result`, que da al resultado un nombre propio, para que se pueda declarar como cualquier otra variable.
En este ejemplo, el resultado se llama `greeting`, y la función lo establece asignando a `greeting`, no a `greet`:

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### Longitud y espacios en blanco

| Función       | Resultado                                          |
| ------------- | -------------------------------------------------- |
| `len(s)`      | la longitud de `s`, incluidos los espacios en blanco del final |
| `trim(s)`     | `s` sin los espacios en blanco del final |
| `adjustl(s)`  | `s` con sus espacios en blanco del inicio trasladados al final |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl` conserva la longitud del string, así que `trim(adjustl(s))` elimina los espacios en blanco de ambos extremos.

### Unión de strings

El operador `//` une dos strings.
La longitud del resultado es la suma de sus longitudes, así que los espacios en blanco del final del primer string quedan en medio:

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### Subcadenas

`s(i:j)` es la parte de `s` desde la posición `i` hasta la posición `j`, ambos extremos incluidos.
Las posiciones empiezan en 1, y se puede omitir cualquiera de los dos extremos:

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

Si `j` es menor que `i`, la subcadena está vacía.
En caso contrario, ambas posiciones deben estar dentro del string: el compilador normalmente no puede comprobarlas, y una posición incorrecta da un resultado incorrecto o un cierre inesperado.

### Búsqueda

`index(s, sub)` devuelve la posición donde `sub` aparece por primera vez en `s`, o `0` si no aparece:

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### Comparación de strings

`==` y `/=` comparan strings.
Antes de comparar dos strings de distinta longitud, Fortran rellena el más corto con espacios en blanco, así que los espacios en blanco del final no influyen:

```fortran
"abc" == "abc   "   ! => .true.
```
