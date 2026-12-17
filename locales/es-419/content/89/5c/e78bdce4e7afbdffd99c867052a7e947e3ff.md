# Introducción

## Arrays asociativos

Los arrays asociativos usan strings como índices, no números.
Todo lo que se describe en el concepto [Arrays][arrays] se aplica a los arrays asociativos, pero con algunas pequeñas diferencias.
En general, usamos el término «clave» y no «índice»: los arrays asociativos asignan claves a valores.

### Declarar un array asociativo

A diferencia de los arrays, los arrays asociativos **deben** declararse.
Usa la opción `-A` con `declare` (o `local` dentro de una función):

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### Inicializar un array asociativo

Los pares clave-valor se especifican dentro de la lista entre paréntesis:

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

Esto imprime:

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
Ten en cuenta que los arrays asociativos no tienen **orden**.
~~~~

La declaración y la inicialización pueden hacerse en una sola línea.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

En versiones recientes de Bash, la inicialización puede usar una lista `(key value key value ...)`.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
Esta sintaxis `(key value ...)` requiere palabras separadas en la asignación compuesta, así que expandir otro array directamente **no** funciona como se espera en Bash 5.3+:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

En lugar de dividir `"${kv[@]}"` en claves y valores alternados, Bash trata toda la expansión como una sola clave con un valor vacío (y falla con `bad array subscript` si `kv` está vacío).
Para llenar un array asociativo a partir de un array indexado, recorre sus índices de dos en dos y asigna cada par de forma explícita.
~~~~

### Acceder a los valores

Para acceder a los elementos se usa la misma sintaxis que en los arrays indexados numéricamente: `${mymap[$key]}`.

Las claves de un array asociativo no se evalúan en un contexto aritmético.
Se requiere la sintaxis habitual de expansión de parámetros (el `$`).

### Comprobar si existe una clave

Usa la prueba `-v`, similar a la de los [arrays indexados numéricamente][arrays]:

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

Esto distingue una clave que no existe de una clave cuyo valor es un string vacío.

### Asignar a un array asociativo

La asignación usa la misma sintaxis que en los arrays indexados numéricamente:

```bash
mymap[$key]="$value"
```

### Eliminar una clave

Usa el comando `unset`, como viste en el concepto [Arrays][arrays].

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
Las comillas simples impiden que el _shell_ expanda `$key`, así que `unset` recibe el texto literal `mymap[$key]`.
El comando `unset` mismo expande `$key` cuando determina qué elemento eliminar.
Esto también mantiene intacta una clave que contenga espacios o caracteres de glob.
~~~~

### Contar las claves

La cantidad de pares clave-valor se obtiene con la misma sintaxis que la longitud de un array:

```bash
echo "${#mymap[@]}"
```

### Iterar

Puedes usar un bucle `for value in "${mymap[@]}"` para iterar.
Sin embargo, normalmente también quieres la clave junto con el valor.

Usa la sintaxis `"${!mymap[@]}"` que vimos en el concepto [Arrays][arrays].

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

Esto imprime

```
second -> bar
first -> foo
third -> baz
```

Recuerda que las claves no tienen ningún orden.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
