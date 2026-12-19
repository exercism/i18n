# Testes

Cada exercício tem um programa de testes, `test.sno`.
Lê o ficheiro da tua solução, compila-o com `CODE` e executa-o uma vez por cada caso de teste.

Antes de cada execução, o programa de testes define as variáveis que a tua solução lê: aquelas cujos nomes começam por `INPUT.`, como `INPUT.YEAR`, e `PROPERTY`, o nome da propriedade que está a ser testada.
A tua solução deixa a resposta em `RESULT`.
O esqueleto de cada exercício mostra as variáveis de entrada que utiliza.

## Executar os testes

Na pasta do exercício, executa:

```shell
snobol4 test.sno
```

O programa imprime uma linha por teste, terminada em `... OK` ou `... FAIL`, e depois um resumo como `9 tests. 9 passes, 0 failures.`.
O estado de saída é o número de falhas.

Para executar apenas alguns testes, indica os respetivos números:

```shell
snobol4 test.sno 2 5 7
```

Para listar os testes e os respetivos números:

```shell
snobol4 test.sno -list
```

## Executar a tua solução isoladamente

A primeira linha de cada esqueleto lê a entrada do teclado quando executas a solução isoladamente:

```snobol4
 INPUT.YEAR = IDENT(DESCRIPTION) INPUT
```

O programa de testes define `DESCRIPTION`, por isso, durante os testes, `IDENT` falha e a linha não faz nada.
Para veres a tua resposta quando executas `snobol4 leap.sno` e introduzes um ano, acrescenta `OUTPUT = RESULT` imediatamente antes da linha `END`.

## Escrever a tua solução

- Mantém toda a tua solução acima da linha `END` do ficheiro da solução.
- Não saltes para `END` a partir da tua solução.
  Deixa-a terminar após a última instrução ou salta para uma etiqueta tua colocada imediatamente antes de `END`.
- As linhas de comentário, que começam por `*`, e as linhas de continuação, que começam por `+` ou `.`, funcionam como em qualquer programa SNOBOL4.
- As variáveis mantêm os seus valores de um teste para o outro, por isso, define cada variável antes de a utilizares.
