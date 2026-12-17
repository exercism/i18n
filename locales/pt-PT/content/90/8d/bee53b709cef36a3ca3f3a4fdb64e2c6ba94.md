# Dicas

## General

- Cada procedimento devolve um procedimento, por isso o seu corpo é um `lambda`.
- O `lambda` pode usar os parâmetros do procedimento que o envolve: é isso que faz dele um fecho.
- Uma transformação devolve as suas novas coordenadas numa lista, por isso extrai-as novamente com `car` para a primeira, e com o `car` do `cdr` para a segunda.
  O `about.md` do [conceito de Listas][concept-lists] mostra `cadr`, um atalho para isto.
- A [secção do R6RS sobre procedimentos][ref-r6rs-lambda] descreve o `lambda`.

## 1. Traduz as coordenadas

- O `lambda` recebe as coordenadas do ponto, e as distâncias vêm dos próprios parâmetros de `translate2d`.

## 2. Escala as coordenadas

- Isto tem a mesma forma que a tarefa 1, com um cálculo diferente.

## 3. Combina duas transformações

- `f` e `g` são procedimentos, por isso o `lambda` pode chamá-los.
- `g` recebe dois números, mas `f` devolve uma lista de dois números.
- Um `let` pode dar nome ao resultado de `f`, para poderes extrair dele as coordenadas.

## 4. Mantém as formas na tela

- `let*` pode dar nome ao resultado de `f` e depois a cada uma das suas coordenadas.
- Uma comparação como `<=` pode receber mais de dois argumentos, o que torna curta a verificação de um intervalo.
- Ambas as coordenadas têm de estar na tela, por isso combina as duas verificações com `and`.

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
