# Instrucciones

De repente te entran unas ganas enormes de comer tortitas.
Como persona moderna y aficionada a la tecnología, decides escribir un script de bash que imprima tu lista de la compra.

La lista de la compra completa está guardada en un fichero.
Pasa el nombre del fichero al script como su primer argumento de línea de comandos.
El código inicial guarda este argumento en la variable `shopping_list_file` por ti; las variables se verán más adelante.
Cada tarea añade contenido al mismo script, así que conserva la salida de las tareas anteriores.
No imprimas nada que no sea la salida solicitada.

Ejecuta el script con:

```bash
bash shopping.sh shopping-list.txt
```

## 1. Imprime el nombre de la lista de la compra

Usa `head`, `awk` o `sed` (o cualquier otra herramienta con la que estés familiarizado) para imprimir solo la primera línea de `"$shopping_list_file"`.
Lee el nombre del fichero en lugar de imprimir un nombre escrito directamente con `echo`.
No necesitas aprender estas herramientas en profundidad para este ejercicio; las pistas proporcionan comandos adecuados.

Con el fichero proporcionado, la salida debería ser:

```text
Ingredients for pancakes
```

## 2. Cuenta los ingredientes

Antes de irte, sientes curiosidad por saber cuántos productos hay en esta lista de la compra.
No necesitas un recuento exacto de ingredientes: el número total de líneas del fichero es una aproximación suficientemente buena.

Usa `wc` para contar las líneas de `"$shopping_list_file"`.
Imprime una línea en blanco después del nombre de la lista de la compra y antes de este recuento.

Con el fichero proporcionado, esta tarea añade la siguiente salida después de esa línea en blanco:

```text
21 shopping-list.txt
```

## 3. Imprime la sustitución de la leche batida

Llegas a la tienda y descubres que no tienen leche batida.
Por suerte, la sección de sustituciones dice que puedes usar leche normal.

Después del recuento de líneas, imprime una línea en blanco.
Luego usa `echo` para imprimir la siguiente frase:

```text
The substitution for buttermilk is    regular milk
```

Los cuatro espacios entre `is` y `regular milk` son intencionados.
Tu salida debe coincidir exactamente.
