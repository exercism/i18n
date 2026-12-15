# Pistas

## General

- Cada rutina aquí devuelve una fracción, así que cada una se declara
  `: FLTD`.
- Las constantes en la aritmética necesitan el mismo tipo: un número entero escrito como `FLTD` sigue necesitando su `.0d`.

## 1. Subir una octava

- El doble de la frecuencia es una multiplicación, con una constante `FLTD`.

## 2. Bajar una octava

- La mitad es una división.
  A diferencia de `/` con números enteros, `/` con `FLTD` conserva la mitad.

## 3. A mitad de camino

- Súmalos y divide entre dos.
  Los paréntesis importan: `/` se hace antes que `+`, así que sin paréntesis alrededor de la suma solo se divide entre dos la segunda frecuencia.

## 4. ¿Qué tan lejos?

- Resta uno del otro, luego `.abs` para eliminar cualquier signo menos.
- Paréntesis de nuevo: `.abs` tiene que aplicarse a toda la resta, no solo al segundo número.

## 5. Repartir la práctica

- Los dos argumentos son `INT`, y la respuesta es `FLTD`, así que algo tiene que
  hacer una conversión.
- Convierte ambos con `.fltd` **antes** de dividir.
  Dividir primero desecharía la fracción, y convertir después no puede recuperarla.
