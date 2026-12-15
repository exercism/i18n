# Instrucciones

Estás a cargo de la mesa de atrezzo de la obra de teatro del colegio.
El atrezzo es un mapa que asocia el nombre de cada objeto con cuántas unidades hay de él.

Antes de que se levante el telón, el reparto viene a preguntar si se puede coger un objeto de atrezzo.
Consultas la mesa y se lo dices; todavía no entregas nada.
Ninguna de estas tareas cambia el mapa.

Las tres tareas van en la clase `MISSING_PROPS`.

## 1. ¿Cuántos tenemos?

Devuelve cuántas unidades hay de un objeto de atrezzo.
Si el objeto no está en la mesa en absoluto, lanza el string `"Unknown prop: "` seguido de su nombre.

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

Fíjate en la diferencia entre que haya cero unidades de algo y que tal cosa no exista.
Un objeto de atrezzo que figura con cero es conocido: simplemente se ha agotado.

## 2. ¿Se puede coger uno?

Devuelve cuántos quedarían si se cogiera uno.
No cambies el mapa: esto es solo una comprobación.
Si el objeto figura en la lista pero no hay ninguno, lanza `"Out of "` seguido de su nombre.

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

Un objeto que no está en la mesa en absoluto debe lanzar igualmente `"Unknown prop: ..."`, y no deberías tener que escribir ese mensaje dos veces.

## 3. Informa

Devuelve un mensaje en lugar de lanzar, pase lo que pase.
Esta es la respuesta que se le comunica al miembro del reparto y, como en la tarea 2, no cambia el mapa.

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

Cuando se puede coger uno, el mensaje se compone de `"Took "`, el nombre, `", "`, cuántos quedarían y `" left"`.
Cuando no funciona, el mensaje es exactamente lo que se lanzó.
