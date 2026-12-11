# Instrucciones

En este ejercicio vas a analizar y limpiar archivos de log algo desordenados usando expresiones regulares.

Tienes cinco tareas, cada una implementada como un procedimiento.

## 1. Comprobar si una línea de log es válida

Implementa el procedimiento `isValidLine` para comprobar si una línea de log empieza con uno de los siguientes prefijos:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Recibe un string `line` y devuelve `1` si la línea es válida o `0` en caso contrario.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Dividir una línea de log por separadores personalizados

Implementa el procedimiento `splitLogLine` para dividir una línea de log en una lista de partes.
Un separador empieza con `<`, termina con `>` y tiene cero o más caracteres de `*`, `=`, `-` y `~` en medio.

Recibe un string `line` y devuelve una lista de subcadenas.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Contar líneas con contraseñas entre comillas

Implementa el procedimiento `countQuotedPasswords` para contar cuántas líneas de log contienen la palabra `password` (sin distinguir mayúsculas de minúsculas) dentro de comillas dobles.
Dentro de las comillas puede aparecer otro texto antes o después de `password`.

Recibe una lista de strings `lines` y devuelve la cantidad de líneas que coinciden como número entero.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Eliminar los marcadores de fin de línea

Implementa el procedimiento `removeEndOfLineText` para eliminar cada aparición de `end-of-line` seguida inmediatamente por uno o más dígitos.

Recibe un string `line` y devuelve el string ya limpio.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Etiquetar líneas con nombres de usuario

Implementa el procedimiento `tagWithUserName` para detectar las líneas que mencionan a un usuario y anteponerles `[USR] <username> `.
Una mención de usuario consiste en la palabra `User` seguida de uno o más caracteres de espacio en blanco y un nombre de usuario (uno o más caracteres que no sean espacio en blanco).

Si `line` no contiene ninguna mención de usuario, devuelve `line` sin cambios.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
