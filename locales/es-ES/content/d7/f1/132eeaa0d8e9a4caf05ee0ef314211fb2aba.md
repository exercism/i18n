# Introducción

## Gestión de errores

En Tcl, los errores no son objetos de excepción especiales; son **códigos de retorno** acompañados de un mensaje de error y metadatos.
Además de su resultado normal (el valor que produce `return` o el último comando), cada comando genera también un código de estado entero interno: `0` (`ok`) para una finalización normal y `1` (`error`) cuando se produce un error.
Normalmente solo ves el valor del resultado, porque Tcl gestiona `0` (`ok`) en silencio.
Sin embargo, cuando un comando produce un código de error (`1`), Tcl detiene la ejecución normal y desenrolla la pila de llamadas hasta que un manejador `try` o `catch` lo intercepta o hasta que el script termina.

### Lanzar errores (`error`, `throw` y `return -code error`)

Tcl ofrece tres formas principales de señalar un error:

- `error message` lanza un error genérico con el mensaje dado.
- `throw typeWords message` lanza un error con un código de error estructurado (palabras separadas por espacios entre llaves, como `{INPUT INVALID_PORT}`) y un `message` legible para las personas.
- `return -code error -errorcode typeWords message` devuelve un error directamente desde un procedimiento con metadatos opcionales.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

Usa `throw` (o `return -code error -errorcode ...`) siempre que quien llama necesite distinguir categorías específicas de error de forma programática.

### Gestión estructurada con `try`

El comando `try` evalúa un cuerpo y despacha a las cláusulas `trap`, `on` y `finally`:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` coincide con los errores cuyo `-errorcode` empieza por `pattern` (por ejemplo, `trap {INPUT}` coincide con `{INPUT INVALID_PORT}`).
  Las cláusulas se comprueban en orden, así que coloca los patrones más específicos antes que los generales.
- `on code {msgVar}` coincide según el código de retorno (`ok`, `error`, `return`, `break`, `continue` o un entero).
  `on error` captura cualquier error, independientemente de su `-errorcode`.
- `finally body` se ejecuta siempre después de que `try` (y cualquier manejador coincidente) termine, tanto si tuvo éxito como si lanzó un error.

La lista de variables `{msgVar}` también puede ser `{}` si no necesitas el mensaje, o `{msgVar optsVar}` para capturar además un diccionario de opciones (los diccionarios se tratan en otra parte del itinerario de aprendizaje).

### Supresión rápida con `catch`

Para comprobaciones sencillas, `catch` evalúa un script y devuelve su código de retorno numérico (`0` para `ok`, `1` para `error`).
También guarda el resultado del script (o el mensaje de error) en una variable opcional:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

Para una gestión de errores con varias ramas o para garantizar la limpieza, prefiere `try` a `catch`.
