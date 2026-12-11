# Consejos

## General

- Define la clase con `oo::class create RemoteControlCar { ... }`.
- Cada objeto tiene su propio espacio de nombres, así que usar `variable` dentro de los cuerpos de `constructor` y `method` mantiene separado el estado de cada auto.
- Consulta el [manual de oo::class de Tcl][class-man], el [manual de my de Tcl][my-man] y el [manual de self de Tcl][self-man] para ver todos los detalles.

## 1. Crea un auto a control remoto totalmente nuevo

- Declara `constructor {} { ... }` dentro del cuerpo de la clase `RemoteControlCar`; se ejecuta automáticamente cuando se crea un auto con `new` o `create`.
- `variable` acepta un valor inicial opcional (`variable name value`), así que puedes declarar e inicializar cada variable de instancia en un solo comando dentro del constructor.

## 2. Muestra la distancia recorrida

- Los métodos no ven automáticamente las variables de instancia declaradas en el constructor; usa `variable` dentro de `distanceDisplay` para enlazar `distance` con el ámbito del método.
- Una vez enlazada, interpólala en la cadena de visualización que se describe en las instrucciones.

## 3. Muestra el porcentaje de batería

- Enlaza `battery` con `batteryDisplay` usando `variable`, igual que lo hiciste con `distance`.
- Maneja primero el caso de la batería vacía con una comprobación condicional y, en caso contrario, da formato al porcentaje restante (las llaves como `${battery}` mantienen el nombre de la variable claramente separado del `%` final).

## 4. Conduce el auto

- Enlaza tanto `battery` como `distance` en `method drive {}` con `variable`.
- Protege las actualizaciones con `if {$battery > 0}` y usa `incr` para actualizar `distance` y `battery`.

## 5. Reporta el estado y la identidad del objeto

- Dentro de un método, `my` invoca otro método del objeto actual, así que `status` puede reutilizar `distanceDisplay` y `batteryDisplay` y combinar sus resultados.
- Llamado sin argumentos, `self` devuelve el nombre de comando del objeto actual, que `carName` puede devolver directamente.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
