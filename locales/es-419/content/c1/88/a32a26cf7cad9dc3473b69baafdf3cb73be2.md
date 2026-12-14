# Instrucciones

Elon tiene una colección de autos a control remoto, y los vas a modelar en código.
Todos los autos empiezan con la batería llena, recorren una distancia fija cada vez que presionas el botón y van gastando un poco de energía en el camino.

Tu módulo devuelve una clase, `RemoteControlCar`.

## 1. Construye un auto

Define la clase `RemoteControlCar`.
Su constructor recibe el nombre del auto.
Un auto nuevo tiene:

- `name`: el nombre que se le pasó al constructor.
- `battery`: `100`, el porcentaje de batería que queda.
- `distance`: `0`, la cantidad de metros recorridos.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Conduce el auto

Agrega un método `drive`.
Cada llamada mueve el auto `20` metros y usa `1` por ciento de la batería.

Si a la batería le queda menos energía de la que usa un recorrido, el auto no se mueve y la batería no cambia.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Lee las pantallas

Agrega un método `display_distance` que devuelva `Driven <distance> metres`.

Agrega un método `display_battery` que devuelva `Battery at <battery>%`, o `Battery empty` cuando la batería está en `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Personaliza un auto

Haz que el constructor reciba un segundo argumento opcional: una tabla con las claves `speed` y `drain`.

- `speed` es la cantidad de metros que el auto avanza cada vez que se conduce.
  Guárdala en el campo `speed`.
  El valor predeterminado es `20`.
- `drain` es el porcentaje de batería que usa cada recorrido.
  Guárdalo en el campo `drain`.
  El valor predeterminado es `1`.

Se puede omitir cualquiera de las dos claves, o la tabla completa.
Actualiza `drive` para que use estos campos.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Cuenta los autos

Lleva la cuenta de cuántos autos se han construido en una propiedad de clase llamada `cars_built` que empieza en `0`.

Dale a cada auto un campo `serial`: el primer auto construido tiene el serial `1`, el segundo tiene el serial `2`, y así sucesivamente.

Agrega un método `is_newest` que devuelva `true` si no se ha construido ningún auto después de este, y `false` en caso contrario.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Protege el auto con un PIN

Agrega un método `set_pin` que guarde un PIN para el auto, y un método `unlock` que reciba una conjetura y devuelva `true` si coincide con el PIN del auto.
`unlock` devuelve `false` si la conjetura es incorrecta o si no se ha establecido ningún PIN.

El PIN debe ser privado: no debe guardarse en ningún campo del auto ni de la clase.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Entrega un botón remoto

Agrega un método `button` que devuelva una función.
Llamar a esa función, sin argumentos, conduce el auto sobre el que se llamó al método.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
