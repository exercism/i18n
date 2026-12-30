# Instruções

Elyse está pronta para jogar alguns jogos de cartas com seus amigos.
Ela precisa de algumas operações auxiliares para formatar mãos, distribuir fatias de um baralho, pré-visualizar cartas de bônus, puxar cartas para a mão e dividir uma string em uma mão de cartas.

Você tem seis tarefas, uma para cada operação.
Não imprima nada além da saída pedida.

Este programa usa uma _interface de subcomandos_.
O primeiro argumento nomeia a operação a ser executada, e os demais argumentos são as entradas dessa operação.
O código inicial em `card_games.sh` já cuida do despacho do `case` e da extração dos argumentos para você.

## 1. Formatar uma mão como uma string separada

Dada uma string separadora e uma lista de cartas, imprima todas as cartas em uma única linha, unidas pelo primeiro caractere do separador.
Se a mão estiver vazia, imprima uma linha vazia.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Distribuir uma fatia de cartas de um baralho

Dados um `offset` inicial (contando a partir de 0), um `count` e uma lista de cartas do baralho, imprima `count` cartas a partir de `offset`, separadas por espaços em uma única linha.
Se restarem menos de `count` cartas, imprima todas as que restarem.
Se `count` for `0`, imprima uma linha vazia.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. Pegar o resto do baralho

Dados um `offset` inicial (contando a partir de 0) e uma lista de cartas do baralho, imprima todas as cartas de `offset` até o fim do baralho, separadas por espaços em uma única linha.
Se `offset` passar do fim do baralho, imprima uma linha vazia.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Pré-visualizar uma carta de bônus sem modificar a mão

Dados um `bonus` e uma lista de cartas em `hand`, complete a função `preview_with_bonus` para que ela receba a carta de bônus e os elementos de `hand` por valor, acrescente a carta de bônus à sua cópia local e imprima a mão pré-visualizada em uma única linha, com as cartas separadas por espaços.
Depois, de volta ao bloco `preview_bonus`, imprima o `hand` original da mesma forma em uma segunda linha para confirmar que ele não foi modificado (se `hand` estiver vazio, a segunda linha fica vazia).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Puxar uma carta para a mão diretamente

Dados um `new_card` e uma lista de cartas em `hand`, complete a função `draw_in_place`.
A `draw_in_place` recebe o **nome** do array `hand` e o `new_card`.
Ela acrescenta o `new_card` ao array de quem a chamou usando um nameref.
Depois, deixe o bloco `draw_card` imprimir o `hand` atualizado em uma única linha, com as cartas separadas por espaços.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Dividir uma string em uma mão de cartas

A amiga de Elyse envia uma mão de cartas como uma única string.
Dado um caractere separador e essa string, divida a string em um array `hand` e depois imprima cada carta em sua própria linha.
Se a string estiver vazia, imprima uma linha vazia.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
