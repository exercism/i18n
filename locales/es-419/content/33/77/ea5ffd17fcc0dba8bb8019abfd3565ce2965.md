# Instrucciones

En la ciudad abrió un nuevo club de poesía y estás pensando en asistir.
Como ha habido incidentes en el pasado, el club tiene una política de entrada muy particular que tendrás que dominar antes de intentar entrar.

En el club de poesía hay dos puertas, una delantera y una trasera, y ambas están custodiadas.
Para entrar, tendrás que averiguar la contraseña del día.

La contraseña siempre se basa en un poema y se puede obtener en un proceso de dos pasos:

1. El guardia recitará el poema, una línea a la vez, y tendrás que responder con la letra correspondiente de esa línea.
2. Luego el guardia te dirá de una vez todas las letras con las que respondiste, y tendrás que escribirlas en un papel con un formato específico.

Los detalles del proceso dependen de la puerta por la que intentes entrar.

## 1. Obtén la primera letra de una línea

Para determinar las letras de la contraseña de la puerta delantera, debes responder con la primera letra de cada línea del poema que el guardia te recite.

Para conseguir una contraseña bonita, a los miembros del club de poesía les gusta usar poemas **acrósticos**.
Esto significa que la primera letra de cada línea forma una palabra.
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

## 2. Pon una palabra en mayúsculas y minúsculas

Ahora que ya tienes todas las letras correctas, lo único que te falta para obtener la contraseña de la puerta delantera es escribir la palabra con la capitalización correcta.

Define el procedimiento `frontDoorPassword`, que acepta un string (las letras combinadas que encontraste en la tarea 1) y lo devuelve con la capitalización correcta: el primer carácter en mayúscula y todos los demás en minúscula.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Obtén la última letra de una línea

Para determinar las letras de la contraseña de la puerta trasera, debes responder con la última letra de cada línea del poema que el guardia te recite.

Los miembros del club de poesía son muy ingeniosos.
El poema que mencionamos antes también es **telestiquio**, lo que significa que la última letra de cada línea también forma una palabra:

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

## 4. Sé cortés

Para entrar al club de poesía por la puerta trasera, tienes que ser especialmente amable.
Así que, para obtener la contraseña esta vez, tienes que escribir la palabra con la capitalización correcta y agregar `", please"` al final.

Define el procedimiento `backDoorPassword`, que acepta un string (las letras combinadas que encontraste en la tarea 3) y devuelve la versión cortés de la contraseña con la capitalización correcta.

```tcl
backDoorPassword "horse"
# => Horse, please
```
