# Instrucciones

Elyse está lista para jugar unas partidas de cartas con sus amigos.
Necesita algunas operaciones auxiliares para dar formato a las manos, repartir porciones de un mazo, previsualizar cartas de bonificación, robar cartas para su mano y dividir un string en una mano de cartas.

Tienes seis tareas, una por cada operación.
No imprimas nada más que la salida solicitada.

Este programa usa una _interfaz de subcomandos_.
El primer argumento nombra la operación que se va a realizar, y los argumentos restantes son los que esa operación recibe.
El código inicial en `card_games.sh` ya se encarga por ti del despacho con `case` y de extraer los argumentos.

## 1. Formatea una mano como un string separado

Dados un string separador y un array de cartas, imprime todas las cartas en una sola línea, unidas por el primer carácter del separador.
Si la mano está vacía, imprime una línea vacía.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Reparte una porción de cartas de un mazo

Dados un `offset` inicial (contando desde 0), un `count` y un array de cartas del mazo, imprime `count` cartas a partir de `offset`, separadas por espacios en una sola línea.
Si quedan menos de `count` cartas, imprime todas las que queden.
Si `count` es `0`, imprime una línea vacía.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. Toma el resto del mazo

Dados un `offset` inicial (contando desde 0) y un array de cartas del mazo, imprime todas las cartas desde `offset` hasta el final del mazo, separadas por espacios en una sola línea.
Si `offset` está más allá del final del mazo, imprime una línea vacía.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Previsualiza una carta de bonificación sin modificar la mano

Dadas una carta `bonus` y un array de cartas en `hand`, completa la función `preview_with_bonus` para que reciba la carta de bonificación y los elementos de `hand` por valor, agregue la carta de bonificación a su copia local e imprima la mano previsualizada en una sola línea, con las cartas separadas por espacios.
Luego, de vuelta en la rama `preview_bonus`, imprime la `hand` original de la misma manera en una segunda línea para confirmar que no se modificó (si `hand` estaba vacía, la segunda línea queda vacía).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Roba una carta y agrégala a la mano directamente

Dadas una `new_card` y un array de cartas en `hand`, completa la función `draw_in_place`.
`draw_in_place` recibe el **nombre** del array `hand` y `new_card`.
Agrega `new_card` al array de quien hace la llamada usando un nameref.
Después, haz que la rama `draw_card` imprima la `hand` actualizada en una sola línea, con las cartas separadas por espacios.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Divide un string en una mano de cartas

La amiga de Elyse le envía una mano de cartas en un solo string.
Dados un carácter separador y ese string, divide el string en un array `hand` y luego imprime cada carta en su propia línea.
Si el string está vacío, imprime una línea vacía.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
