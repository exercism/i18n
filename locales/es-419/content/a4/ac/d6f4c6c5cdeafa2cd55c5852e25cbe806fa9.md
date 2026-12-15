# Pistas

## General

- Cada tarea compara un valor contra una lista fija, y para eso sirve `case`.
- Todos los `case` necesitan un `else`, incluso cuando los brazos de arriba parecen completos. Sin uno, un valor que no coincide con nada detiene el programa.

## 1. La tarifa de una zona

- Tres brazos `when` y un `else`. El `else` cubre todos los números que no son una zona.
- La zona 0 y una zona desconocida no cuestan nada, pero son casos diferentes; escribirlos como brazos separados dice lo que se quiere decir.

## 2. ¿Qué tipo de boleto?

- Dos de las letras dan la misma respuesta, así que comparten un brazo, con una coma entre ellas.
- Comillas simples: el argumento es un `CHAR`, no un `STR`.

## 3. ¿Qué tipo de día?

- Dos brazos, uno que lista dos días y otro que lista cinco.
- Las cadenas se comparan con `=` igual que los números, así que funcionan en un `case` sin cambios.

## 4. El tope diario

- Ya tienes una rutina que convierte un día en un tipo de día. Llámala y después haz un `case` sobre la respuesta.
- Hacerlo así significa que la lista de días se escribe una sola vez. Repetirla aquí es el error que esta tarea está diseñada para detectar.
