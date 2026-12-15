# Dicas

## Geral

- Todas as rotinas aqui devolvem uma fração, por isso cada uma é declarada `: FLTD`.
- As constantes na aritmética precisam do mesmo tipo: um número inteiro escrito como um `FLTD` ainda precisa do seu `.0d`.

## 1. Subir uma oitava

- O dobro da frequência é uma multiplicação, com uma constante `FLTD`.

## 2. Descer uma oitava

- Metade é uma divisão.
  Ao contrário de `/` com números inteiros, `/` com `FLTD` mantém a metade.

## 3. A meio caminho

- Soma-os e divide ao meio.
  Os parênteses fazem a diferença: `/` é feito antes de `+`, por isso sem parênteses à volta da soma só a segunda frequência é dividida ao meio.

## 4. Qual é o desvio?

- Subtrai um do outro, depois usa `.abs` para eliminar o sinal de menos.
- Outra vez os parênteses: o `.abs` tem de se aplicar à subtração toda, e não só ao segundo número.

## 5. Dividir a prática

- Os dois argumentos são `INT` e o valor devolvido é `FLTD`, por isso é preciso converter algo.
- Converte ambos com `.fltd` **antes** de dividir.
  Dividir primeiro descartaria a fração, e converter depois já não a recupera.
