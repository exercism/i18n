# Pistas

## General

- Cada tarea compara un valor con una lista fija, y `case` sirve precisamente para eso.
- Todo `case` necesita un `else`, incluso cuando las ramas que tiene por encima parecen completas. Sin él, un valor que no coincide con nada detiene el programa.

## 1. La tarifa de una zona

- Tres ramas `when` y un `else`. El `else` cubre todos los números que no son una zona.
- La zona 0 y una zona desconocida no cuestan nada, pero son casos distintos; escribirlas como ramas separadas deja claro lo que se quiere decir.

## 2. ¿Qué tipo de billete?

- Dos de las letras dan la misma respuesta, así que comparten una rama, con una coma entre ellas.
- Comillas simples: el argumento es un `CHAR`, no un `STR`.

## 3. ¿Qué tipo de día?

- Dos ramas, una que enumera dos días y otra que enumera cinco.
- Los strings se comparan con `=` igual que los números, así que funcionan en un `case` sin cambios.

## 4. El tope diario

- Ya tienes una rutina que convierte un día en un tipo de día. Llámala y luego aplica `case` a la respuesta.
- Hacerlo así significa que la lista de días se escribe una sola vez. Repetirla aquí es el error que esta tarea está pensada para detectar.
