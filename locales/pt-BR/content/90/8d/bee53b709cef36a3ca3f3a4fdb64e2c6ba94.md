# Dicas

## Geral

- Cada procedimento retorna um procedimento, então o corpo dele é um `lambda`.
- O `lambda` pode usar os parâmetros do procedimento ao redor dele: é isso que o transforma em uma closure.
- Uma transformação retorna as novas coordenadas como uma lista, então pegue-as de volta com `car` para a primeira, e o `car` do `cdr` para a segunda.
  O `about.md` do [conceito de Listas][concept-lists] mostra `cadr`, um atalho para isso.
- A [seção do R6RS sobre procedimentos][ref-r6rs-lambda] descreve o `lambda`.

## 1. Traduza as coordenadas

- O `lambda` recebe as coordenadas do ponto, e as distâncias vêm dos próprios parâmetros de `translate2d`.

## 2. Escale as coordenadas

- Isso tem o mesmo formato da tarefa 1, com um cálculo diferente.

## 3. Combine duas transformações

- `f` e `g` são procedimentos, então o `lambda` pode chamá-los.
- `g` recebe dois números, mas `f` retorna uma lista de dois números.
- Um `let` pode dar nome ao resultado de `f`, assim você consegue tirar as coordenadas dele.

## 4. Mantenha as formas no canvas

- `let*` pode dar nome ao resultado de `f` e depois a cada uma das coordenadas dele.
- Uma comparação como `<=` pode receber mais de dois argumentos, o que deixa a verificação de intervalo curta.
- As duas coordenadas precisam estar no canvas, então combine as duas verificações com `and`.

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
