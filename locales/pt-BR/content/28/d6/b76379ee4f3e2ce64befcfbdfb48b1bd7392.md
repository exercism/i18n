# Dicas

## Geral

- As posições começam em 0, então a carta do topo de uma pilha de comprimento `n` fica na posição `n - 1`.
- Um procedimento cujo nome termina em `!` altera a pilha que recebe, e seu valor de retorno não importa.
- [Vetores][ref-r6rs-vectors] no R6RS descreve todos os procedimentos de vetor.

## 1. Retirar uma carta de uma pilha

- Um procedimento retorna o elemento que está em um índice.

## 2. Trocar uma carta na pilha

- Um procedimento altera o elemento de um índice, no próprio lugar.

## 3. Conjurar uma pilha de cartas

- Um dos procedimentos que criam um vetor recebe um comprimento e um valor para preenchê-lo.
  Verifique a ordem dos argumentos dele.

## 4. Encantar a pilha

- Qual procedimento cria um novo vetor chamando um procedimento em cada elemento de outro?

## 5. Trocar as cartas do topo e de baixo

- Depois que você define uma das duas posições, a carta que estava ali já se foi, então guarde-a antes.
- `let` ou `let*` podem dar nome à posição do topo e à carta guardada.

## 6. Encontrar uma carta

- Um `let` com nome pode percorrer as posições, começando de 0.
- O laço precisa de duas formas de parar: quando encontra a carta e quando as posições acabam.
  Verifique primeiro se as posições acabaram, para que `vector-ref` nunca receba uma posição além do fim.

## 7. Somar a pilha

- Um vetor pode ser transformado em uma lista, e o [conceito Higher-Order Procedures][concept-higher-order-procedures] mostrou formas de somar uma lista.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
