# Instrucciones

En este ejercicio procesarás líneas de un fichero de registro.

Cada línea de registro es un string con esta forma:

```text
[<LEVEL>]: <MESSAGE>
```

Hay tres niveles de registro:

- `INFO`
- `WARNING`
- `ERROR`

Todos los strings de este ejercicio usan solo caracteres ASCII y sus únicos espacios en blanco son espacios.

El fichero `log_levels.f90` ya declara las tres funciones, pero cada una devuelve un string vacío.
Sustituye cada marcador por tu propio código.
Cada función recibe un argumento, `line`, la línea de registro, como un `character(len=*)`, y devuelve un string exactamente de la longitud que necesita.

## 1. Obtén el mensaje de una línea de registro

Completa la función `message`, que devuelve el mensaje de una línea de registro:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Elimina los espacios en blanco del principio y del final del mensaje:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

El propio mensaje puede contener dos puntos.

## 2. Obtén el nivel de registro de una línea de registro

Completa la función `log_level`, que devuelve el nivel de registro de una línea de registro, sin sus corchetes:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Reformatea una línea de registro

Completa la función `reformat`, que devuelve el mensaje, seguido de un espacio y del nivel de registro entre paréntesis:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
