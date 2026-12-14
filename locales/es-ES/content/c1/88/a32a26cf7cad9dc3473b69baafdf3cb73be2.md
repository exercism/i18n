# Instrucciones

Elon tiene una colección de coches teledirigidos y vas a modelarlos en código.
Todos los coches empiezan con la batería llena, recorren una distancia fija cada vez que pulsas el botón y van gastando un poco de energía a medida que avanzan.

Tu módulo devuelve una clase, `RemoteControlCar`.

## 1. Construye un coche

Define la clase `RemoteControlCar`.
Su constructor recibe el nombre del coche.
Un coche nuevo tiene:

- `name`: el nombre que se le pasa al constructor.
- `battery`: `100`, el porcentaje de energía restante.
- `distance`: `0`, el número de metros recorridos.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Conduce el coche

Añade un método `drive`.
Cada llamada mueve el coche `20` metros y consume un `1` por ciento de la batería.

Si a la batería le queda menos energía de la que consume un desplazamiento, el coche no se mueve y la batería no cambia.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Lee los indicadores

Añade un método `display_distance` que devuelva `Driven <distance> metres`.

Añade un método `display_battery` que devuelva `Battery at <battery>%`, o `Battery empty` cuando la batería esté a `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Personaliza un coche

Haz que el constructor acepte un segundo argumento opcional: una tabla con las claves `speed` y `drain`.

- `speed` es el número de metros que recorre el coche cada vez que se desplaza.
  Guárdalo en el campo `speed`.
  El valor predeterminado es `20`.
- `drain` es el porcentaje de batería que consume cada desplazamiento.
  Guárdalo en el campo `drain`.
  El valor predeterminado es `1`.

Se puede omitir cualquiera de las dos claves, o la tabla entera.
Actualiza `drive` para que use estos campos.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Cuenta los coches

Lleva la cuenta de cuántos coches se han construido en una propiedad de clase llamada `cars_built` que empieza en `0`.

Dale a cada coche un campo `serial`: el primer coche construido tiene el número de serie `1`, el segundo tiene el `2`, y así sucesivamente.

Añade un método `is_newest` que devuelva `true` si no se ha construido ningún coche después de este, y `false` en caso contrario.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Protege el coche con un PIN

Añade un método `set_pin` que guarde un PIN para el coche, y un método `unlock` que reciba un intento y devuelva `true` si coincide con el PIN del coche.
`unlock` devuelve `false` si el intento es incorrecto o si no se ha establecido ningún PIN.

El PIN debe ser privado: no debe guardarse en ningún campo del coche ni de la clase.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Entrega un botón remoto

Añade un método `button` que devuelva una función.
Al llamar a esa función, sin argumentos, se conduce el coche sobre el que se llamó al método.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
