# Instrucciones

En la ciudad ha abierto un nuevo club de poesía y estás pensando en apuntarte.
Como en el pasado ha habido incidentes, el club tiene una política de acceso muy concreta que tendrás que dominar antes de intentar entrar.

En el club de poesía hay dos puertas, una principal y otra trasera, y ambas están vigiladas.
Para conseguir entrar, tendrás que averiguar la contraseña del día.

La contraseña siempre se basa en un poema y se puede obtener con un proceso de dos pasos:

1. El guardia recitará el poema, línea a línea, y tendrás que responder con la letra correspondiente de esa línea.
2. A continuación, el guardia te dirá de golpe todas las letras con las que has respondido, y tendrás que escribirlas en una hoja de papel con un formato concreto.

Los detalles del proceso dependen de la puerta por la que intentes entrar.

## 1. Obtén la primera letra de una frase

Para determinar las letras de la contraseña de la puerta principal, tienes que responder con la primera letra de cada línea del poema que el guardia te recite.

Para que la contraseña quede bien, a los miembros del club de poesía les gusta usar poemas **acrósticos**.
Esto significa que la primera letra de cada frase forma una palabra.
Aquí tienes un ejemplo de uno de sus escritores favoritos, Michael Lockwood:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Cuando el guardia recite `Stands so high`, responderás con `S`.
Cuando el guardia recite `Huge hooves too`, responderás con `H`.

Define el procedimiento `frontDoorResponse`, que recibe una línea del poema como argumento y devuelve el primer carácter de esa línea.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. Escribe la palabra con mayúscula inicial

Ahora que ya tienes todas las letras correctas, lo único que te queda para obtener la contraseña de la puerta principal es escribir la palabra con mayúscula inicial: el primer carácter en mayúscula y todos los demás en minúscula.

Define el procedimiento `frontDoorPassword`, que acepta un string (las letras que has obtenido en la tarea 1, todas juntas) y lo devuelve escrito con mayúscula inicial: el primer carácter en mayúscula y todos los demás en minúscula.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Obtén la última letra de una frase

Para determinar las letras de la contraseña de la puerta trasera, tienes que responder con la última letra de cada línea del poema que el guardia te recite.

Los miembros del club de poesía son muy ingeniosos.
El poema que hemos mencionado antes también es **telestiquio**, lo que significa que la última letra de cada frase también forma una palabra:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Cuando el guardia recite `Stands so high`, responderás con `h`.
Cuando el guardia recite `Huge hooves too`, responderás con `o`.

Ten en cuenta que a veces el guardia hace pausas estilísticas (en forma de espacios en blanco) al principio o al final de una línea.
Tendrás que ignorar esas pausas para obtener la letra correcta.

Define el procedimiento `backDoorResponse`, que recibe una línea del poema como argumento y devuelve el último carácter de esa línea que no sea un espacio en blanco.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. Sé educado

Para entrar en el club de poesía por la puerta trasera, tienes que ser muy educado.
Así que, para obtener la contraseña, esta vez tienes que escribir la palabra con mayúscula inicial y añadir `", please"` al final.

Define el procedimiento `backDoorPassword`, que acepta un string (las letras que has obtenido en la tarea 3, todas juntas) y devuelve la versión educada de la contraseña escrita con mayúscula inicial.

```tcl
backDoorPassword "horse"
# => Horse, please
```
