# Introducción

## Select Case

### La construcción `select case`

Cuando hay que comparar un valor con varias constantes, una construcción `select case` suele ser más clara que una cadena de bloques `else if`, del [concepto de condicionales][concept-conditionals]:

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

El valor que va después de `select case` es el *selector*.
Fortran ejecuta el bloque del `case` cuyos valores coinciden con él y después sigue a partir de `end select`.

- Un `case` puede incluir varios valores separados por comas.
- `case default` se ejecuta cuando ningún otro `case` coincide.
  Sin él, si nada coincide, no se ejecuta nada.
- A diferencia del `switch` de C y JavaScript, y del `switch` tradicional de Java, un bloque nunca continúa en el siguiente, así que no hay `break`.
- Ningún valor puede aparecer en más de un `case`: el compilador informa de un error.

### Rangos

Un `case` puede coincidir con un rango de valores, escrito con dos puntos, con ambos extremos incluidos.
Se puede omitir cualquiera de los dos extremos:

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### Strings

El selector debe ser un `integer`, un `character` o un `logical`, no un número de coma flotante.
Un selector de string se compara con cada valor igual que lo haría `==`, del [concepto de cadenas][concept-strings]:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

Los valores de cada `case` deben ser constantes, como los literales: no se permite una variable.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
