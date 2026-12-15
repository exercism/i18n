# Instrucciones

Estás a cargo de la tabla de utilería para la obra de la escuela. La utilería es un mapa del nombre de cada objeto a cuántos hay de él.

Antes de que se levante el telón, el elenco viene a preguntar si se puede tomar un objeto. Revisas la tabla y se lo dices; todavía no entregas nada. Ninguna de estas tareas modifica el mapa.

Las tres tareas van en la clase `MISSING_PROPS`.

## 1. ¿Cuántos tenemos?

Devuelve cuántos hay de un objeto. Si el objeto no está en la tabla en absoluto, lanza el string `"Unknown prop: "` seguido de su nombre.

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

Fíjate en la diferencia entre cero de algo y que no exista tal cosa. Un objeto que figura con cero sí se conoce; simplemente se agotó.

## 2. ¿Se puede tomar uno?

Devuelve cuántos quedarían si se tomara uno. No cambies el mapa: esto es solo una comprobación. Si el objeto está listado pero no hay ninguno, lanza `"Out of "` seguido de su nombre.

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

Un objeto que no está en la tabla en absoluto también debería lanzar `"Unknown prop: ..."`, y no deberías tener que escribir ese mensaje dos veces.

## 3. Reporta

Devuelve un mensaje en lugar de lanzar, pase lo que pase. Esta es la respuesta que se le lee a la persona del elenco y, como en la tarea 2, no modifica el mapa.

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

Cuando se puede tomar uno, el mensaje es `"Took "`, el nombre, `", "`, cuántos quedarían y `" left"`. Cuando no se puede, el mensaje es exactamente lo que se lanzó.
