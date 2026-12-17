# Instruções

Como futura maga, a Elyse precisa de praticar o básico.
Tem uma pilha de cartas que quer manipular.

Para facilitar um pouco as coisas, usa apenas as cartas de 1 a 10, por isso a sua pilha de cartas pode ser representada por um vetor de números.
A posição de uma carta é o seu índice no vetor: a posição 0 é a *base* da pilha e a última posição é o *topo*.

## 1. Retirar uma carta de uma pilha

Para escolher uma carta, define o procedimento `get-card`, que recebe uma pilha e uma posição.
Devolve a carta que está nessa posição.

```scheme
(get-card '#(1 2 4 1) 2)
; => 4
```

## 2. Trocar uma carta na pilha

Faz um pouco de prestidigitação: define o procedimento `set-card!`, que recebe uma pilha, uma posição e uma carta de substituição.
Altera a pilha, colocando a carta de substituição nessa posição.
O valor devolvido não interessa.

```scheme
(define stack (vector 1 2 4 1))
(set-card! stack 2 6)
stack
; => #(1 2 6 1)
```

## 3. Fazer aparecer uma pilha de cartas

Faz cartas aparecerem do nada: define o procedimento `make-stack`, que recebe uma carta e uma quantidade.
Devolve uma nova pilha com essa quantidade de cópias da carta.

```scheme
(make-stack 7 3)
; => #(7 7 7)
```

## 4. Encantar a pilha

O feitiço preferido da Elyse duplica o valor de cada carta.
Define o procedimento `enchant`, que recebe uma pilha.
Devolve uma nova pilha, com cada carta duplicada, e deixa a pilha original inalterada.

```scheme
(enchant '#(1 2 4 1))
; => #(2 4 8 2)
```

## 5. Trocar as cartas do topo e da base

Define o procedimento `swap-top-and-bottom!`, que recebe uma pilha com pelo menos uma carta.
Altera a pilha, trocando as cartas do topo e da base, e deixa as restantes onde estão.
O valor devolvido não interessa.

```scheme
(define stack (vector 5 9 7 1))
(swap-top-and-bottom! stack)
stack
; => #(1 9 7 5)
```

## 6. Encontrar uma carta

Define o procedimento `find-card`, que recebe uma pilha e uma carta.
Devolve a posição da carta, ou `#f` se a carta não estiver na pilha.
Se a carta aparecer mais do que uma vez, devolve a posição mais baixa.

```scheme
(find-card '#(5 9 7 1) 7)
; => 2

(find-card '#(5 9 7 1) 10)
; => #f
```

## 7. Somar a pilha

Define o procedimento `stack-total`, que recebe uma pilha.
Devolve a soma de todas as cartas da pilha, ou 0 para uma pilha vazia.

```scheme
(stack-total '#(1 2 4 1))
; => 8
```
