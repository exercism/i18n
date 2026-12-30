# Instrucciones

Elyse está lista para jugar unas partidas de cartas con sus amigos.
Necesita algunas operaciones auxiliares para formatear manos, repartir porciones de un mazo, previsualizar cartas de bonificación, robar cartas para añadirlas a su mano y dividir una cadena en una mano de cartas.

Tienes seis tareas, una para cada operación.
No imprimas nada que no sea la salida solicitada.

Este programa utiliza una _interfaz de subcomandos_.
El primer argumento indica la operación que se debe realizar y los argumentos restantes son las entradas propias de esa operación.
El código inicial de `card_games.sh` ya se encarga del despacho de `case` y de extraer los argumentos por ti.

## 1. Formatear una mano como una cadena separada

Dada una cadena separadora y un array de cartas, imprime todas las cartas en una sola línea, unidas por el primer carácter del separador.
Si la mano está vacía, imprime una línea vacía.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Repartir una porción de cartas de un mazo

Dados un `offset` inicial (contando desde 0), un `count` y un array de cartas del mazo, imprime `count` cartas a partir de `offset`, separadas por espacios en una sola línea.
Si quedan menos de `count` cartas, imprime todas las que quedan.
Si `count` es `0`, imprime una línea vacía.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. Tomar el resto del mazo

Dados un `offset` inicial (contando desde 0) y un array de cartas del mazo, imprime todas las cartas desde `offset` hasta el final del mazo, separadas por espacios en una sola línea.
Si `offset` está más allá del final del mazo, imprime una línea vacía.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Previsualizar una carta de bonificación sin modificar la mano

Dados una carta `bonus` y un array de cartas en `hand`, completa la función `preview_with_bonus` para que reciba la carta de bonificación y los elementos de `hand` por valor, añada la carta de bonificación a su copia local e imprima la mano previsualizada en una sola línea, con las cartas separadas por espacios.
Después, de vuelta en la rama `preview_bonus`, imprime el array `hand` original de la misma forma en una segunda línea para confirmar que no se modificó (si el array `hand` estaba vacío, la segunda línea estará vacía).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Robar una carta y añadirla a la mano in situ

Dados `new_card` y un array de cartas en `hand`, completa la función `draw_in_place`.
`draw_in_place` recibe el **nombre** del array `hand` y `new_card`.
Añade `new_card` al array de quien hace la llamada mediante una referencia de nombre.
Después, haz que la rama `draw_card` imprima el array `hand` actualizado en una sola línea, con las cartas separadas por espacios.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Dividir una cadena en una mano de cartas

Un amigo de Elyse envía una mano de cartas como una sola cadena.
Dados un carácter separador y esa cadena, divide la cadena en un array `hand` y, a continuación, imprime cada carta en su propia línea.
Si la cadena está vacía, imprime una línea vacía.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
