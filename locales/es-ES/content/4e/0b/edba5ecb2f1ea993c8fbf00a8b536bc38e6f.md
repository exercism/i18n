# Iteradores

Recorrer un array con un contador exige cuatro líneas de gestión antes de hacer ningún trabajo:

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

El contador, la comprobación de fin y el incremento no tienen nada que ver con sembrar semillas.
Un **iterador** se encarga de las tres cosas.

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!` entrega un elemento en cada vuelta y termina el bucle cuando ya no quedan.
Sin contador y sin forma de salirte del final del array.

## Pregunta primero al iterador

Cuando un iterador se agota, el bucle termina justo ahí, en mitad de la línea que lo llamó.
Todo lo que esa línea ya había hecho sigue hecho.
Sather trabaja a lo largo de una línea de izquierda a derecha, así que en

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

`"Sow "` ya se ha impreso cuando `elt!` no encuentra nada más, y la salida termina con un `Sow ` suelto.
Guarda el valor en una variable en una línea propia, como arriba, y después úsalo.
Todavía no ha pasado nada cuando esa línea termina el bucle.

## El signo de exclamación

El `!` marca un iterador.
Ya has visto tres, `until!`, `while!` y `break!`, y siguen la misma regla: **un iterador solo se puede llamar dentro de un bucle.**
Escribir `crops.elt!` fuera de uno es un error.

A un iterador llamado dentro de un bucle se le pide un valor en cada vuelta.
Cuando ya no le queda ninguno, el bucle termina de inmediato, esté donde esté la llamada dentro del cuerpo.

## Cuatro para empezar

`elt!` da los elementos de un array o de un string, en orden.

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

Los elementos de un string son sus caracteres, así que en un string `elt!` da un `CHAR` en cada vuelta:

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!` cuenta.
`1.upto!(3)` da 1, 2, 3 y después termina el bucle.

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

Cuando solo importa el número de vueltas, `times!` es más sencillo.
`3.times!` ejecuta el bucle tres veces y no da nada en absoluto, así que no hay variable que nombrar: es una instrucción por sí sola:

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!` termina el bucle de inmediato, así que el cuerpo no se ejecuta en absoluto.

Contar de `0` a `.size - 1` da las posiciones de un array, para cuando importa la posición además del valor:

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!` cuenta en sentido contrario.
`3.downto!(1)` da 3, 2, 1.
Contar hacia atrás de `.size - 1` a `0` visita las posiciones de la última a la primera, que es la forma rápida de encontrar el *último* de algo: detente en el primero que encuentres al ir hacia atrás.

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

Los paréntesis importan.
Sin ellos, `crops.size - 1.downto!(0)` cuenta hacia atrás desde `1`, no desde la última posición, porque la llamada ocurre antes de la resta.

`stepto!` cuenta en pasos de cualquier tamaño.
`1.stepto!(9, 2)` da 1, 3, 5, 7, 9: de `1` a `9`, de dos en dos.
Se detiene antes de pasarse del final, así que `1.stepto!(10, 4)` da 1, 5, 9.
Un paso negativo cuenta hacia atrás: `10.stepto!(0, -5)` da 10, 5, 0.

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

Los cuatro son rutinas normales que resulta que acaban en `!`, así que todos se llaman con un punto, sobre un array o sobre un número.

## Guardar el resultado

El bucle termina por sí solo, así que todo lo que se calcula dentro tiene que guardarse en una variable declarada **fuera**; de lo contrario, desaparece cuando el bucle termina.

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## Dividir un string

`(s + c).split!(c)` da los trozos del string `s` separados por el carácter `c`, con cada trozo terminando en `c`:

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

Quita el último carácter de cada trozo para obtener las palabras por separado:

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
