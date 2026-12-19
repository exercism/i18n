# Testes

Cada exercício tem um programa de testes, `test.sno`.
Ele lê o arquivo da sua solução, compila com `CODE` e roda uma vez para cada caso de teste.

Antes de cada execução, o programa de testes define as variáveis que a sua solução lê: aquelas cujo nome começa com `INPUT.`, como `INPUT.YEAR`, e `PROPERTY`, o nome da propriedade testada.
Sua solução deixa a resposta em `RESULT`.
O esqueleto de cada exercício mostra as variáveis de entrada que ele usa.

## Rodando os testes

Na pasta do exercício, rode:

```shell
snobol4 test.sno
```

O programa imprime uma linha por teste, terminando em `... OK` ou `... FAIL`, e depois um resumo como `9 tests. 9 passes, 0 failures.`.
O status de saída é o número de falhas.

Para rodar apenas alguns testes, informe os números deles:

```shell
snobol4 test.sno 2 5 7
```

Para listar os testes e os números deles:

```shell
snobol4 test.sno -list
```

## Rodando sua solução sozinha

A primeira linha de cada esqueleto lê a entrada do teclado quando você roda a solução sozinha:

```snobol4
 INPUT.YEAR = IDENT(DESCRIPTION) INPUT
```

O programa de testes define `DESCRIPTION`, então durante os testes `IDENT` falha e a linha não faz nada.
Para ver sua resposta quando você rodar `snobol4 leap.sno` e digitar um ano, adicione `OUTPUT = RESULT` logo antes da linha `END`.

## Escrevendo sua solução

- Mantenha toda a sua solução acima da linha `END` do arquivo da solução.
- Não pule para `END` a partir da sua solução.
  Deixe que ela execute até o fim, depois da última instrução, ou pule para um rótulo seu colocado logo antes de `END`.
- As linhas de comentário, que começam com `*`, e as linhas de continuação, que começam com `+` ou `.`, funcionam como em qualquer programa SNOBOL4.
- As variáveis mantêm seus valores de um teste para o outro, então defina cada variável antes de usá-la.
