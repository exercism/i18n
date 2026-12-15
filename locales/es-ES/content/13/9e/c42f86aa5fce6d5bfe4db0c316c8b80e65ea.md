# Iteradores personalizados

Has estado usando iteradores desde `bird-survey`. Ahora vas a escribir uno.

## yield

Un iterador se parece a una rutina con dos diferencias: su nombre termina en `!`, y entrega valores con `yield` en lugar de con `return`.

```sather
   rising!(start : INT) : INT is
      size ::= start;
      loop
         yield size;
         size := size * 2;
      end;
   end;
```

`yield` entrega un valor al bucle que llamó al iterador y luego **espera**. Cuando ese bucle vuelve a dar la vuelta, el iterador continúa justo después del `yield`, con todo exactamente como lo dejó: sus variables, su propio bucle, su posición.

Eso es un iterador: una rutina que puede pausarse en mitad y reanudarse. Una masa que duplica su tamaño cada hora pasa por 50, luego 100 y luego 200, y `size` recuerda dónde se había quedado:

```sather
   loop
      3.times!;
      #OUT + BAKERY::rising!(50) + " ";
   end;
   -- 50 100 200
```

`rising!` nunca termina por sí solo; el bucle de este ejemplo se detiene cuando lo hace `times!`.

## Finalización

Un iterador termina de una de estas dos maneras.

**Agotarse.** Cuando el propio bucle del iterador termina, o la rutina llega a su final, se acabó, y el bucle que lo llamó termina de inmediato.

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

Eso entrega los tamaños de las bandejas que van entrando en un horno hasta que la siguiente ya no cabe, y se detiene. Si las bandejas se acaban antes, también lo termina. `quit` es para un iterador lo que `return` es para una rutina, salvo que no lleva ningún valor: ya no queda nada que entregar.

## once

Un argumento marcado como `once` se calcula una sola vez, cuando empieza el bucle, en lugar de en cada vuelta:

```sather
   rising!(once start : INT) : INT is
```

Úsalo para cualquier cosa que no cambie entre vueltas, lo cual se aplica a la mayoría de los argumentos. Los propios iteradores de la biblioteca lo hacen: `upto!(once i : SAME)`.

## Iteradores sin valor

Un iterador no tiene por qué entregar nada. `times!` es uno, y un iterador propio puede ser otro:

```sather
   batches!(once count : INT) is
      loop
         count.times!;
         yield;
      end;
   end;
```

Un `yield` a secas no entrega nada y simplemente deja que el bucle dé una vuelta.

## Dónde vive la posición

Cada *lugar del programa* que llama a un iterador mantiene su propia posición, y por eso llamar dos veces al mismo iterador dentro del cuerpo de un bucle lo recorre dos veces. Ahora ya ves por qué: las dos llamadas son dos rutinas pausadas distintas.
