# Pistas

## General

- Lee sobre [tuberías][pipelines] y [listas de comandos][lists] en el manual de bash.
- Cada comando de una tubería lee la salida del comando anterior.
- Los comandos `grep`, `cut`, `sort`, `uniq`, `head` y `tail` hacen cada uno una tarea pequeña. Lee sus páginas de manual para encontrar las opciones que necesitas.
- Prueba cada tubería un comando a la vez. Agrega el siguiente comando solo cuando la salida hasta ese punto se vea bien.

## 1. Enumera las fuentes de los errores

- Conserva solo las líneas que tengan `ERROR` como nivel.
- Usa `cut` para seleccionar un campo y dile qué carácter separa los campos.
- `sort` tiene una opción para eliminar las líneas duplicadas.

## 2. Encuentra el nivel más común

- Empieza seleccionando el nivel de cada entrada.
- `uniq` solo compara líneas que están juntas, así que ordena las líneas primero.
- `uniq` puede imprimir el conteo de las líneas que combina. Eso pone el conteo delante de cada línea, después de unos espacios.
- Ordena otra vez las líneas contadas, esta vez por número, para que el conteo más grande quede primero.
- `head` toma líneas del inicio de su entrada.
- Quita el conteo de la salida. `tr` puede reducir espacios repetidos a uno y luego `cut` puede seleccionar un campo.

## 3. Muestra los errores recientes

- Empieza con el mismo `grep` que en la primera tarea.
- `tail` toma líneas del final de su entrada, y su opción recibe el número de líneas que debe tomar.
- Para imprimir la fuente y el mensaje, `cut` puede seleccionar un rango de campos: un número seguido de un guion selecciona ese campo y todos los campos que vienen después.

## 4. Da la alarma

- `grep` tiene una opción que hace que no imprima nada. Su estado de salida se puede usar para saber si encontró algo.
- El operador `&&` ejecuta el siguiente comando solo si el anterior tuvo éxito.
- El estado de salida de una lista de comandos es el estado de salida del último comando que se ejecutó. Si `grep` no encuentra nada, su estado de salida no es cero.

## 5. Revisa el archivo de registro

- Usa el mismo `grep` silencioso que en la tarea anterior, con una opción que permita que un patrón coincida con cualquiera de las dos palabras.
- El operador `||` ejecuta el siguiente comando solo si el anterior falló.
- El comando `exit` termina el script. Toma un argumento opcional que establece su estado de salida y, por defecto, usa el estado de salida anterior.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
