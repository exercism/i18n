# Pistas

## General

- Carga los módulos con `List = require 'pl.List'`, `Set = require 'pl.Set'` y `tablex = require 'pl.tablex'`.
- Consulta la [documentación de Penlight][penlight-docs].

## 1. Escribe el titular

- `List` crea una lista que tiene los métodos `slice`, `map` y `join`.
- `slice` toma la primera y la última posición, y ambas se incluyen.
- `map` puede usar una función que recibe el nombre de un elemento.

## 2. Encuentra los elementos asequibles

- `filter` conserva los elementos para los que una función es verdadera, y `map` genera los nombres.
- La función que pasas a `filter` puede usar el `limit` de tu función.

## 3. Suma los precios

- Usa `map` para crear una lista de precios y `reduce` para sumarlos.
- Comprueba qué devuelve `reduce` para una lista vacía.

## 4. Encuentra las etiquetas compartidas

- `Set` crea un conjunto a partir de una lista.
- Uno de los operadores de conjuntos da los valores que están en ambos.

## 5. Recopila todas las etiquetas

- Crea un conjunto para cada elemento y luego combínalos.
- Uno de los operadores de conjuntos da los valores que están en un conjunto o en el otro, y `reduce` puede combinar los conjuntos.
- Comprueba qué devuelve `reduce` para una lista vacía.

## 6. Comprueba las etiquetas obligatorias

- Crea un conjunto con las etiquetas deseadas y otro con las etiquetas del elemento.
- Uno de los operadores de conjuntos indica si todos los valores del primer conjunto están en el segundo.
- Envuelve los conjuntos entre paréntesis, como en `Set(wanted)`, cuando a la llamada le sigue un operador.

## 7. Toma una instantánea

- `tablex.copy` copia solo el nivel superior, y las tablas de dentro seguirían compartiéndose.
- `tablex` tiene una función que también copia las tablas de dentro.

## 8. Encuentra los campos modificados

- Piensa en una forma de obtener los nombres de los campos de ambas tablas, incluidos los campos que se añadieron o se eliminaron.
- `tablex.keys` da las claves de una tabla como una `List`.
- `tablex.deepcompare` compara dos valores por su contenido, incluidas las tablas de dentro.
- Una `List` tiene los métodos `filter` y `sort`, y `sort` devuelve la propia lista.

## 9. Rellena los valores predeterminados

- `tablex.merge` devuelve una tabla nueva y no modifica las dos tablas.
- Piensa cuál de las dos tablas tiene que ir al final.
- Sin `true` como último argumento, `tablex.merge` devuelve solo los campos que están en ambas tablas.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
