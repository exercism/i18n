# Instructions

Como aprendiz de mágica, Elyse precisa praticar o básico.
Ela tem uma pilha de cartas que quer manipular.

Para facilitar um pouco, ela usa só as cartas de 1 a 10, então a pilha dela pode ser representada por um vetor de números.
A posição de uma carta é o índice dela no vetor: a posição 0 é a *base* da pilha, e a última posição é o *topo*.

## 1. Pegue uma carta da pilha

Para pegar uma carta, defina o procedimento `get-card`, que recebe uma pilha e uma posição.
Ele retorna a carta que está nessa posição.

```scheme
(get-card '#(1 2 4 1) 2)
; => 4
```

## 2. Troque uma carta na pilha

Faça um truque de mágica: defina o procedimento `set-card!`, que recebe uma pilha, uma posição e uma carta substituta.
Ele altera a pilha, colocando a carta substituta nessa posição.
O valor de retorno não importa.

```scheme
(define stack (vector 1 2 4 1))
(set-card! stack 2 6)
stack
; => #(1 2 6 1)
```

## 3. Conjure uma pilha de cartas

Faça cartas aparecerem do nada: defina o procedimento `make-stack`, que recebe uma carta e uma contagem.
Ele retorna uma nova pilha com aquela quantidade de cópias da carta.

```scheme
(make-stack 7 3)
; => #(7 7 7)
```

## 4. Encante a pilha

O feitiço favorito de Elyse dobra o valor de cada carta.
Defina o procedimento `enchant`, que recebe uma pilha.
Ele retorna uma nova pilha, com cada carta dobrada, e deixa a pilha original inalterada.

```scheme
(enchant '#(1 2 4 1))
; => #(2 4 8 2)
```

## 5. Troque as cartas do topo e da base

Defina o procedimento `swap-top-and-bottom!`, que recebe uma pilha com pelo menos uma carta.
Ele altera a pilha, trocando as cartas do topo e da base, e deixa as outras onde estão.
O valor de retorno não importa.

```scheme
(define stack (vector 5 9 7 1))
(swap-top-and-bottom! stack)
stack
; => #(1 9 7 5)
```

## 6. Encontre uma carta

Defina o procedimento `find-card`, que recebe uma pilha e uma carta.
Ele retorna a posição da carta, ou `#f` se a carta não estiver na pilha.
Se a carta aparecer mais de uma vez, ele retorna a menor posição.

```scheme
(find-card '#(5 9 7 1) 7)
; => 2

(find-card '#(5 9 7 1) 10)
; => #f
```

## 7. Some a pilha

Defina o procedimento `stack-total`, que recebe uma pilha.
Ele retorna a soma de todas as cartas da pilha, ou 0 para uma pilha vazia.

```scheme
(stack-total '#(1 2 4 1))
; => 8
```
