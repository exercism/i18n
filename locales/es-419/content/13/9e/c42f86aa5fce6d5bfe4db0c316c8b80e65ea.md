# Iteradores personalizados

Has estado usando iteradores desde `bird-survey`. Ahora vas a escribir uno.

## yield

Un iterador se parece a una rutina con dos diferencias: su nombre termina en `!`, y entrega valores con `yield` en lugar de `return`.

```sather
   rising!(start : INT) : INT is
      size ::= start;
      loop
         yield size;
         size := size * 2;
      end;
   end;
```

`yield` le entrega un valor al bucle que llamó al iterador y después **espera**. Cuando ese bucle vuelve a dar la vuelta, el iterador continúa justo después del `yield`, con todo exactamente como lo dejó: sus variables, su propio bucle, su posición.

Eso es un iterador: una rutina que puede hacer una pausa a la mitad y reanudarse después. Una masa que duplica su tamaño cada hora pasa por 50, luego 100, luego 200, y `size` recuerda hasta dónde había llegado:

```sather
   loop
      3.times!;
      #OUT + BAKERY::rising!(50) + " ";
   end;
   -- 50 100 200
```

`rising!` nunca termina por sí solo; el bucle de este ejemplo se detiene cuando `times!` termina.

## Cómo termina

Un iterador termina de una de dos maneras.

**Se agota.** Cuando el propio bucle del iterador termina, o la rutina llega a su final, se acabó, y el bucle que lo llamó termina de inmediato.

**quit.** `quit` lo termina ahí mismo, sin entregar nada.

```sather
   fits!(trays : ARRAY{INT}, room : INT) : INT is
      used ::= 0;
      loop
         tray ::= trays.elt!;
         used := used + tray;
         if used > room then quit; end;
         yield tray;
      end;
   end;
```

Eso entrega los tamaños de las bandejas que van entrando al horno, hasta que la siguiente ya no cabe, y se detiene. Si las bandejas se acaban antes, también termina. `quit` es para un iterador lo que `return` es para una rutina, salvo que no lleva ningún valor: ya no queda nada que entregar.

## once

Un argumento marcado con `once` se calcula una sola vez, cuando el bucle comienza, en lugar de en cada vuelta:

```sather
   rising!(once start : INT) : INT is
```

Úsalo para todo lo que no cambia entre vueltas, que es la mayoría de los argumentos. Los propios iteradores de la biblioteca lo hacen: `upto!(once i : SAME)`.

## Iteradores sin valor

Un iterador no necesita entregar nada. `times!` es uno, y un iterador que tú mismo escribas puede ser otro:

```sather
   batches!(once count : INT) is
      loop
         count.times!;
         yield;
      end;
   end;
```

Un `yield` a secas no entrega nada y simplemente deja que el bucle dé una vuelta.

## Dónde se guarda la posición

Cada *lugar del programa* que llama a un iterador conserva su propia posición, y por eso llamar dos veces al mismo iterador dentro del cuerpo de un bucle lo recorre dos veces. Ahora ya ves por qué: las dos llamadas son dos rutinas pausadas distintas.
