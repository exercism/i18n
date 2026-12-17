# Instrucciones

En este ejercicio vas a procesar líneas de un archivo de log.

Cada línea de log es un string con esta forma:

```text
[<LEVEL>]: <MESSAGE>
```

Hay tres niveles de log:

- `INFO`
- `WARNING`
- `ERROR`

Todos los strings de este ejercicio contienen solo caracteres ASCII, y sus únicos espacios en blanco son espacios comunes.

El archivo `log_levels.f90` ya declara las tres funciones, pero cada una devuelve un string vacío.
Reemplaza cada marcador de posición con tu propio código.
Cada función recibe un argumento, `line`, la línea de log, como un `character(len=*)`, y devuelve un string de la longitud exacta que necesite.

## 1. Obtén el mensaje de una línea de log

Completa la función `message`, que devuelve el mensaje de una línea de log:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Quita cualquier espacio en blanco al principio y al final del mensaje:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

El mensaje en sí puede contener dos puntos.

## 2. Obtén el nivel de log de una línea de log

Completa la función `log_level`, que devuelve el nivel de log de una línea de log, sin sus corchetes:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Reformatea una línea de log

Completa la función `reformat`, que devuelve el mensaje, seguido de un espacio en blanco y el nivel de log entre paréntesis:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
