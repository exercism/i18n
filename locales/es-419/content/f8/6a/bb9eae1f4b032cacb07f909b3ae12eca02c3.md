# Pistas

## General

- Carga los módulos con `List = require 'pl.List'`, `Set = require 'pl.Set'` y `tablex = require 'pl.tablex'`.
- Revisa la [documentación de Penlight][penlight-docs].

## 1. Escribe el titular

- `List` crea una lista que tiene los métodos `slice`, `map` y `join`.
- `slice` toma la primera y la última posición, y ambas se incluyen.
- `map` puede usar una función que obtiene el nombre de un artículo.

## 2. Encuentra los artículos que puedes pagar

- `filter` conserva los artículos para los que una función es verdadera, y `map` genera los nombres.
- La función que le pasas a `filter` puede usar el `limit` de tu función.

## 3. Suma los precios

- Usa `map` para crear una lista de precios, y `reduce` para sumarlos.
- Fíjate qué devuelve `reduce` para una lista vacía.

## 4. Encuentra las etiquetas en común

- `Set` crea un conjunto a partir de una lista.
- Uno de los operadores de conjuntos da los valores que están en ambos.

## 5. Reúne todas las etiquetas

- Crea un conjunto para cada artículo y luego combínalos.
- Uno de los operadores de conjuntos da los valores que están en un conjunto o en el otro, y `reduce` puede combinar los conjuntos.
- Fíjate qué devuelve `reduce` para una lista vacía.

## 6. Verifica las etiquetas requeridas

- Crea un conjunto con las etiquetas buscadas y otro con las etiquetas del artículo.
- Uno de los operadores de conjuntos indica si todos los valores del primer conjunto están en el segundo.
- Encierra los conjuntos entre paréntesis, como en `Set(wanted)`, cuando la llamada va seguida de un operador.

## 7. Toma una instantánea

- `tablex.copy` copia solo el primer nivel, y las tablas internas seguirían compartidas.
- `tablex` tiene una función que también copia las tablas internas.

## 8. Encuentra los campos que cambiaron

- Piensa en una forma de obtener los nombres de los campos de ambas tablas, incluidos los campos que se agregaron o se quitaron.
- `tablex.keys` devuelve las claves de una tabla como una `List`.
- `tablex.deepcompare` compara dos valores por su contenido, incluidas las tablas internas.
- Una `List` tiene los métodos `filter` y `sort`, y `sort` devuelve la lista.

## 9. Rellena los valores predeterminados

- `tablex.merge` devuelve una tabla nueva y no modifica las dos tablas.
- Piensa cuál de las dos tablas tiene que ir al final.
- Sin `true` como último argumento, `tablex.merge` devuelve solo los campos que están en ambas tablas.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
