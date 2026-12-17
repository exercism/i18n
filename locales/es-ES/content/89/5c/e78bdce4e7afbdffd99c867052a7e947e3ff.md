# Introducción

## Arrays asociativos

Los arrays asociativos usan strings para los índices, no números.
Todo lo descrito en el concepto [Arrays][arrays] se aplica a los arrays asociativos, con algunas pequeñas diferencias.
En general, hablamos de «clave» y no de «índice»: los arrays asociativos asocian claves a valores.

### Declarar un array asociativo

A diferencia de los arrays, los arrays asociativos **deben** declararse.
Usa la opción `-A` de `declare` (o de `local` dentro de una función):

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
Ten en cuenta que los arrays asociativos **no tienen un orden**.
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
Esta sintaxis `(key value ...)` necesita palabras separadas en la asignación compuesta, así que expandir directamente otro array **no** funciona como cabría esperar en Bash 5.3+:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

En lugar de dividir `"${kv[@]}"` en claves y valores alternos, Bash trata toda la expansión como una única clave con un valor vacío (y falla con `bad array subscript` si `kv` está vacío).
Para rellenar un array asociativo a partir de un array indexado, recorre sus índices de dos en dos y asigna cada par explícitamente.
~~~~

### Acceder a los valores

Para acceder a los elementos se usa la misma sintaxis que en los arrays indexados numéricamente: `${mymap[$key]}`.

Las claves de un array asociativo no se evalúan en un contexto aritmético.
Hace falta la sintaxis habitual de expansión de parámetros (el `$`).

### Comprobar si existe una clave

Usa la prueba `-v`, igual que con los [arrays indexados numéricamente][arrays]:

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
Las comillas simples impiden que el _shell_ expanda `$key`, de modo que `unset` recibe el texto literal `mymap[$key]`.
El propio comando `unset` expande después `$key` cuando averigua qué elemento debe eliminar.
Esto también mantiene intacta una clave que contenga espacios o caracteres comodín.
~~~~

### Contar las claves

El número de pares clave-valor se obtiene con la misma sintaxis que la longitud de un array:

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
