# Pistas

## General

- Cada rutina de aquí responde con una fracción, así que todas se declaran `: FLTD`.
- Las constantes de la aritmética necesitan el mismo tipo: un número entero escrito como `FLTD` sigue necesitando su `.0d`.

## 1. Subir una octava

- El doble de la frecuencia se obtiene con una multiplicación, usando una constante `FLTD`.

## 2. Bajar una octava

- La mitad es una división.
  A diferencia de `/` con números enteros, `/` con `FLTD` conserva la mitad.

## 3. A mitad de camino

- Súmalos y divide entre dos.
  Los paréntesis importan: `/` se hace antes que `+`, así que si no se ponen paréntesis alrededor de la suma, solo se divide entre dos la segunda frecuencia.

## 4. ¿Cuánto se desvía?

- Resta uno del otro y luego usa `.abs` para eliminar cualquier signo menos.
- Otra vez los paréntesis: `.abs` tiene que aplicarse a toda la resta, no solo al segundo número.

## 5. Repartir la práctica

- Los dos argumentos son `INT`, y la respuesta es `FLTD`, así que algo tiene que convertir.
- Convierte ambos con `.fltd` **antes** de dividir. Dividir primero descartaría la
  fracción, y convertir después no puede recuperarla.
