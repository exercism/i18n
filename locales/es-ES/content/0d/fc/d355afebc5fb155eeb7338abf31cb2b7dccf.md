# Instrucciones

En este ejercicio vas a analizar y limpiar ficheros de registro algo desordenados usando expresiones regulares.

Tienes cinco tareas, cada una implementada como un procedimiento.

## 1. Comprobar si una línea de registro es válida

Implementa el procedimiento `isValidLine` para comprobar si una línea de registro empieza por uno de los siguientes prefijos:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Recibe una cadena `line` y devuelve `1` si la línea es válida o `0` en caso contrario.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Dividir una línea de registro por separadores personalizados

Implementa el procedimiento `splitLogLine` para dividir una línea de registro en una lista de partes.
Un separador empieza por `<`, termina en `>` y tiene entre medias cero o más caracteres de entre `*`, `=`, `-` y `~`.

Recibe una cadena `line` y devuelve una lista de subcadenas.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Contar líneas con contraseñas entre comillas

Implementa el procedimiento `countQuotedPasswords` para contar cuántas líneas de registro contienen la palabra `password` (sin distinguir mayúsculas y minúsculas) entre comillas dobles.
Dentro de las comillas puede aparecer otro texto antes o después de `password`.

Recibe una lista de cadenas `lines` y devuelve el número entero de líneas coincidentes.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Eliminar los marcadores de fin de línea

Implementa el procedimiento `removeEndOfLineText` para eliminar cada aparición de `end-of-line` seguido inmediatamente de uno o más dígitos.

Recibe una cadena `line` y devuelve la cadena limpia.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Etiquetar líneas con nombres de usuario

Implementa el procedimiento `tagWithUserName` para detectar las líneas que mencionan a un usuario y añadirles el prefijo `[USR] <username> `.
Una mención a un usuario consta de la palabra `User` seguida de uno o más caracteres de espacio en blanco y de un nombre de usuario (uno o más caracteres que no sean espacios en blanco).

Si `line` no contiene ninguna mención a un usuario, devuelve `line` sin cambios.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
