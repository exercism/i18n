# Dicas

## Geral

- As posições contam a partir de 0, por isso a carta de topo de uma pilha de comprimento `n` está na posição `n - 1`.
- Um procedimento cujo nome termina em `!` altera a pilha que recebe, e o valor que devolve não interessa.
- Os [Vectors][ref-r6rs-vectors] do R6RS descrevem todos os procedimentos que existem para vectors.

## 1. Retirar uma carta de uma pilha

- Há um procedimento que devolve o elemento que está numa determinada posição.

## 2. Trocar uma carta na pilha

- Há um procedimento que altera o elemento numa determinada posição, diretamente na pilha.

## 3. Conjurar uma pilha de cartas

- Um dos procedimentos que criam um vector recebe um comprimento e um valor com que o preencher.
  Verifica a ordem dos argumentos.

## 4. Encantar a pilha

- Qual é o procedimento que cria um novo vector ao chamar um procedimento a cada elemento de outro?

## 5. Trocar a carta do topo com a do fundo

- Assim que defines uma das duas posições, a carta que lá estava deixa de estar acessível, por isso guarda-a primeiro.
- O `let` ou o `let*` podem dar nome à posição do topo e à carta guardada.

## 6. Encontrar uma carta

- Um `let` com nome pode percorrer as posições, começando em 0.
- O ciclo precisa de duas formas de parar: quando encontra a carta e quando fica sem posições.
  Verifica primeiro se as posições acabaram, para que `vector-ref` nunca receba uma posição para lá do fim.

## 7. Somar a pilha

- Um vector pode ser transformado numa lista, e o [conceito Higher-Order Procedures][concept-higher-order-procedures] mostrou formas de somar uma lista.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
