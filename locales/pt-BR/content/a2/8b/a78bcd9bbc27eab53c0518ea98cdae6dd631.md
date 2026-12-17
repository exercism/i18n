# Instruções

Neste exercício, você vai processar linhas de um arquivo de log.

Cada linha de log é uma string neste formato:

```text
[<LEVEL>]: <MESSAGE>
```

Existem três níveis de log:

- `INFO`
- `WARNING`
- `ERROR`

Todas as strings deste exercício contêm apenas caracteres ASCII, e o único espaço em branco nelas são espaços.

O arquivo `log_levels.f90` já declara as três funções, mas cada uma retorna uma string vazia.
Substitua cada placeholder pelo seu próprio código.
Cada função recebe um argumento, `line`, a linha de log, como um `character(len=*)`, e retorna uma string com exatamente o tamanho necessário.

## 1. Obter a mensagem de uma linha de log

Complete a função `message`, que retorna a mensagem de uma linha de log:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Remova os espaços em branco no início e no fim da mensagem:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

A própria mensagem pode conter dois-pontos.

## 2. Obter o nível de log de uma linha de log

Complete a função `log_level`, que retorna o nível de log de uma linha de log, sem os colchetes:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Reformatar uma linha de log

Complete a função `reformat`, que retorna a mensagem, seguida de um espaço e do nível de log entre parênteses:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
