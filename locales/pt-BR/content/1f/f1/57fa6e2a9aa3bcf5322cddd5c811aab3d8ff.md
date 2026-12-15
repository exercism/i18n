# Dicas

## Geral

- Toda rotina aqui responde com uma fração, então todas são declaradas `: FLTD`.
- As constantes na aritmética precisam do mesmo tipo: um número inteiro escrito como `FLTD` ainda precisa do `.0d`.

## 1. Uma oitava acima

- O dobro da frequência é uma multiplicação, com uma constante `FLTD`.

## 2. Uma oitava abaixo

- A metade é uma divisão.
  Diferente de `/` com números inteiros, `/` com `FLTD` mantém a metade.

## 3. No meio do caminho

- Some as duas e divida por dois.
  Os parênteses fazem diferença: a divisão `/` acontece antes da soma `+`, então, sem parênteses em volta da soma, só a segunda frequência é dividida pela metade.

## 4. Quão distante?

- Subtraia uma da outra, depois use `.abs` para eliminar qualquer sinal de menos.
- Os parênteses de novo: `.abs` precisa se aplicar à subtração inteira, não só ao segundo número.

## 5. Repartindo a prática

- Os dois argumentos são `INT`, e a resposta é `FLTD`, então algo precisa converter.
- Converta os dois com `.fltd` **antes** de dividir.
  Dividir primeiro jogaria a fração fora, e converter depois não consegue recuperá-la.
