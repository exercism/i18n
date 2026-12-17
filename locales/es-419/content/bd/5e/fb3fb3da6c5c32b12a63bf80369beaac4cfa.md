# Instrucciones

De repente te dan ganas de comer panqueques.
Como una persona moderna con inclinaciones técnicas, decides escribir un script de bash que imprima tu lista de compras.

La lista de compras completa está guardada en un archivo.
Pasa el nombre del archivo al script como su primer argumento de la línea de comandos.
El código inicial guarda este argumento en la variable `shopping_list_file` por ti; las variables se verán más adelante.
Cada tarea se agrega al mismo script, así que conserva la salida de las tareas anteriores.
No imprimas nada más que la salida solicitada.

Ejecuta el script con:

```bash
bash shopping.sh shopping-list.txt
```

## 1. Imprime el nombre de la lista de compras

Usa `head`, `awk` o `sed` (o cualquier otra herramienta que conozcas) para imprimir solo la primera línea de `"$shopping_list_file"`.
Lee el nombre del archivo en lugar de imprimir un nombre fijo con `echo`.
No necesitas aprender estas herramientas a fondo para este ejercicio; las pistas proporcionan los comandos adecuados.

Con el archivo proporcionado, la salida debe ser:

```text
Ingredients for pancakes
```

## 2. Cuenta los ingredientes

Antes de salir, tienes curiosidad por saber cuántos artículos hay en esta lista de compras.
No necesitas un conteo exacto de ingredientes: el número total de líneas del archivo es una aproximación suficientemente buena.

Usa `wc` para contar las líneas de `"$shopping_list_file"`.
Imprime una línea en blanco después del nombre de la lista de compras y antes de este conteo.

Con el archivo proporcionado, esta tarea agrega la siguiente salida después de esa línea en blanco:

```text
21 shopping-list.txt
```

## 3. Imprime la sustitución del suero de mantequilla

Llegas a la tienda y descubres que no hay suero de mantequilla.
Por suerte, la sección de sustituciones dice que puedes usar leche normal.

Después del conteo de líneas, imprime una línea en blanco.
Luego usa `echo` para imprimir la siguiente frase:

```text
The substitution for buttermilk is    regular milk
```

Los cuatro espacios entre `is` y `regular milk` son intencionales.
Tu salida debe coincidir exactamente con eso.
