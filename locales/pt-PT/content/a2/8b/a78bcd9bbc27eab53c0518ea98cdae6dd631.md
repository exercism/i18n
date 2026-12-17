# Instruções

Neste exercício vais processar linhas de um ficheiro de registo.

Cada linha de registo é uma string nesta forma:

```text
[<LEVEL>]: <MESSAGE>
```

Existem três níveis de registo:

- `INFO`
- `WARNING`
- `ERROR`

Todas as strings deste exercício usam apenas carateres ASCII, e o único espaço em branco que contêm são espaços.

O ficheiro `log_levels.f90` já declara as três funções, mas cada uma devolve uma string vazia.
Substitui cada marcador pelo teu próprio código.
Cada função recebe um argumento, `line`, a linha de registo, como um `character(len=*)`, e devolve uma string exatamente com o comprimento necessário.

## 1. Obter a mensagem de uma linha de registo

Completa a função `message`, que devolve a mensagem de uma linha de registo:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Remove quaisquer espaços no início e no fim da mensagem:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

A própria mensagem pode conter dois-pontos.

## 2. Obter o nível de registo de uma linha de registo

Completa a função `log_level`, que devolve o nível de registo de uma linha de registo, sem os parênteses retos:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Reformatação de uma linha de registo

Completa a função `reformat`, que devolve a mensagem, seguida de um espaço e do nível de registo entre parênteses:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
