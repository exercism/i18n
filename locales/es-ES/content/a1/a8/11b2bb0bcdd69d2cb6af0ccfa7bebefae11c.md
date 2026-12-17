# Pistas

## General

- Lee sobre las [tuberías][pipelines] y las [listas de comandos][lists] en el manual de Bash.
- Cada comando de una tubería lee la salida del comando anterior.
- Los comandos `grep`, `cut`, `sort`, `uniq`, `head` y `tail` hacen cada uno una pequeña tarea.
  Consulta sus páginas del manual para encontrar las opciones que necesitas.
- Prueba cada tubería con un comando cada vez.
  Añade el siguiente comando solo cuando la salida hasta ese momento sea correcta.

## 1. Enumera los orígenes de los errores

- Conserva solo las líneas que tengan `ERROR` como nivel.
- Usa `cut` para seleccionar un campo e indícale qué carácter separa los campos.
- `sort` tiene una opción para eliminar las líneas duplicadas.

## 2. Encuentra el nivel más frecuente

- Empieza seleccionando el nivel de cada entrada.
- `uniq` solo compara líneas contiguas, así que ordena las líneas primero.
- `uniq` puede imprimir el recuento de las líneas que combina.
  Eso coloca el recuento delante de cada línea, después de varios espacios.
- Vuelve a ordenar las líneas con recuento, esta vez por número, para que el recuento mayor aparezca primero.
- `head` toma líneas del principio de su entrada.
- Elimina el recuento de la salida.
  `tr` puede comprimir varios espacios repetidos en uno y, después, `cut` puede seleccionar un campo.

## 3. Muestra los errores recientes

- Empieza con el mismo `grep` que en la primera tarea.
- `tail` toma líneas del final de su entrada, y su opción recibe el número de líneas que hay que tomar.
- Para imprimir el origen y el mensaje, `cut` puede seleccionar un rango de campos: un número seguido de un guion selecciona ese campo y todos los campos posteriores.

## 4. Da la alarma

- `grep` tiene una opción que hace que no imprima nada.
  Su estado de salida se puede usar para saber si encontró algo.
- El operador `&&` ejecuta el siguiente comando solo si el anterior tuvo éxito.
- El estado de salida de una lista de comandos es el estado de salida del último comando que se ejecutó.
  Si `grep` no encuentra nada, su estado de salida no es cero.

## 5. Comprueba el archivo de registro

- Usa el mismo `grep` silencioso que en la tarea anterior, con una opción que permita que un patrón coincida con cualquiera de las dos palabras.
- El operador `||` ejecuta el siguiente comando solo si el anterior falló.
- El comando `exit` finaliza el script.
  Acepta un argumento opcional que establece su estado de salida y, si no se indica, usa el estado de salida anterior.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
