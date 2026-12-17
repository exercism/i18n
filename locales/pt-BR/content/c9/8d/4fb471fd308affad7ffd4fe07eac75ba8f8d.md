# Introdução

## Select Case

### O construto `select case`

Quando um valor precisa ser comparado com várias constantes, um construto `select case` costuma ser mais claro do que uma sequência de blocos `else if`, do [conceito de condicionais][concept-conditionals]:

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

O valor depois de `select case` é o *seletor*.
O Fortran executa o bloco do `case` cujos valores correspondem a ele e depois segue em frente, após o `end select`.

- Um `case` pode listar vários valores, separados por vírgulas.
- O `case default` é executado quando nenhum outro `case` corresponde.
  Sem ele, se nada corresponder, nada é executado.
- Diferentemente do `switch` de C e JavaScript, e do `switch` tradicional do Java, um bloco nunca continua no seguinte, então não existe `break`.
- Nenhum valor pode aparecer em mais de um `case`: o compilador reporta um erro.

### Intervalos

Um `case` pode corresponder a um intervalo de valores, escrito com dois-pontos, com os dois extremos incluídos.
Qualquer um dos extremos pode ser omitido:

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

O seletor precisa ser um `integer`, um `character` ou um `logical`, e não um número de ponto flutuante.
Um seletor do tipo string é comparado com cada valor do mesmo jeito que `==` compararia, conforme o [conceito de strings][concept-strings]:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

Os valores em cada `case` precisam ser constantes, como literais: uma variável não é permitida.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
