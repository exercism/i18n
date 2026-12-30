# Instruções

A Elyse está pronta para jogar alguns jogos de cartas com os amigos.
Precisa de algumas operações auxiliares para formatar mãos, distribuir segmentos de um baralho, pré-visualizar cartas de bónus, tirar cartas para a mão e dividir uma string numa mão de cartas.

Tens seis tarefas, uma para cada operação.
Não imprimas nada além do resultado pedido.

Este programa usa uma _interface de subcomandos_.
O primeiro argumento indica a operação a realizar e os restantes argumentos são os valores de entrada da própria operação.
O código inicial em `card_games.sh` já faz o despacho com `case` e a extração dos argumentos por ti.

## 1. Formata uma mão numa string com separadores

Dadas uma string separadora e uma lista de cartas, imprime todas as cartas numa única linha, unidas pelo primeiro caráter do separador.
Se a mão estiver vazia, imprime uma linha vazia.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Distribui um segmento de cartas de um baralho

Dados um `offset` inicial (contando a partir de 0), um `count` e uma lista de cartas no baralho, imprime `count` cartas a partir de `offset`, separadas por espaços numa única linha.
Se restarem menos de `count` cartas, imprime todas as que restam.
Se `count` for `0`, imprime uma linha vazia.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. Tira o resto do baralho

Dados um `offset` inicial (contando a partir de 0) e uma lista de cartas no baralho, imprime todas as cartas desde `offset` até ao fim do baralho, separadas por espaços numa única linha.
Se `offset` estiver para além do fim do baralho, imprime uma linha vazia.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Pré-visualiza uma carta de bónus sem modificar a mão

Dadas uma carta `bonus` e uma lista de cartas em `hand`, completa a função `preview_with_bonus` para que receba a carta de bónus e os elementos de `hand` por valor, acrescente a carta de bónus à sua cópia local e imprima a mão pré-visualizada numa única linha, separada por espaços.
Depois, de volta ao ramo `preview_bonus`, imprime a `hand` original da mesma forma numa segunda linha para confirmar que não foi modificada (se `hand` estiver vazia, a segunda linha fica vazia).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Tira uma carta para a mão diretamente

Dados um `new_card` e uma lista de cartas em `hand`, completa a função `draw_in_place`.
A `draw_in_place` recebe o **nome** do array `hand` e `new_card`.
Acrescenta `new_card` ao array de quem chama, usando uma nameref.
Depois, deixa o ramo `draw_card` imprimir a `hand` atualizada numa única linha, separada por espaços.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Divide uma string numa mão de cartas

O amigo da Elyse envia uma mão de cartas como uma única string.
Dado um caráter separador e essa string, divide a string num array `hand` e imprime cada carta na sua própria linha.
Se a string estiver vazia, imprime uma linha vazia.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
