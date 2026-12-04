# Boolean

En Tcl, los resultados booleanos canónicos se representan con los enteros `1` (verdadero) y `0` (falso).
Al mismo tiempo, los comandos y las expresiones de Tcl aceptan un amplio conjunto de strings Boolean que no distinguen entre mayúsculas y minúsculas.
Tcl guarda en caché una representación interna Boolean nativa después de la primera comprobación, para que las evaluaciones repetidas sigan siendo rápidas.

## Vocabulario Boolean y qué se considera verdadero

Tcl reconoce dos categorías de valores que se solapan en los contextos Boolean, según el comando que uses:

| Categoría | Valores verdaderos | Valores falsos | Aceptados por |
| --- | --- | --- | --- |
| Literales Boolean | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| Números arbitrarios | Cualquier entero o número de punto flotante distinto de cero (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (no `string is boolean`) |

Las palabras Boolean **no distinguen entre mayúsculas y minúsculas** (`True`, `YES`, `oFf`), y Tcl también acepta cualquier **prefijo no ambiguo** de una palabra Boolean (`t`, `tr`, `y`, `f`, `n`, `of`):

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

La letra sola `"o"` se rechaza (`expected boolean value but got "o"`) porque es ambigua entre `on` y `off`.
En el código que escribas, prefiere `1`/`0` canónicos o las palabras completas `true`/`false` por claridad; la coincidencia por prefijos existe sobre todo para manejar entradas interactivas o de configuración.

~~~~exercism/note
¿Por qué Tcl acepta `yes`/`no`, `on`/`off` y prefijos abreviados como valores Boolean?
Tcl nació en 1988 como un lenguaje de comandos interactivo embebido en herramientas de estación de trabajo, así que `yes`/`no` y los atajos por prefijo (`y`, `n`, `t`, `f`) se incluyeron desde el principio para escribir menos en la línea de comandos.
`on` y `off` se agregaron en 1992 durante el desarrollo temprano de Tk para coincidir con los archivos de recursos de X11 (`.Xdefaults`) y con las opciones tipo interruptor de los widgets y canales.
~~~~

### Barewords en `expr`

Dentro de `expr {...}`, las palabras sin comillas normalmente se rechazan como errores de sintaxis (`invalid bareword`), con dos excepciones: las palabras Boolean reconocidas (incluidos sus prefijos no ambiguos) y los valores de punto flotante `Inf`/`NaN`.
Eso permite que `true`, `false`, `yes`, `no`, `on` y `off` aparezcan directamente como literales en expresiones entre llaves:

```tcl
puts [expr {true && !off}]
# => 1
```

## Operadores lógicos y precedencia en `expr`

`expr` ofrece tres operadores lógicos, ordenados de mayor a menor precedencia:

| Operador | Aridad | Precedencia | Descripción |
| --- | --- | --- | --- |
| `!` | Prefijo unario | La más alta | NOT lógico (`1` si el operando es falso, `0` si es verdadero) |
| `&&` | Infijo binario | Intermedia | AND lógico con cortocircuito |
| `\|\|` | Infijo binario | La más baja | OR lógico con cortocircuito |

Los tres operadores siempre devuelven `1` o `0`:

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### Evaluación de cortocircuito

`&&` y `||` evalúan primero su operando izquierdo y solo evalúan el derecho si hace falta:

- En `a && b`, si `a` es falso, `expr` devuelve `0` de inmediato sin evaluar `b`.
- En `a || b`, si `a` es verdadero, `expr` devuelve `1` de inmediato sin evaluar `b`.

El cortocircuito te permite proteger una expresión que de otro modo fallaría con una entrada no válida:

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

Como `[string is boolean -strict $raw]` devuelve `0`, `expr` nunca intenta interpretar `$raw` como Boolean.

### Normalizar valores con `bool()`

Un `expr` de un solo operando devuelve su operando sin convertirlo (`expr {"true"}` da `"true"`, y `expr {42}` da `42`).
Cuando un procedimiento necesita devolver un `1` o un `0` canónicos a partir de una variable que podría contener `"yes"`, `"false"` o un número que no es Boolean, envuélvela en `bool()` (que se resuelve a `::tcl::mathfunc::bool`) o usa la doble negación con `!!`:

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### Operadores lógicos frente a operadores de bits

No confundas los operadores lógicos `&&` y `||` con los operadores de bits de un solo carácter `&` y `|`:

- `&&` y `||` aceptan cualquier palabra Boolean o número, hacen cortocircuito y siempre devuelven `1` o `0`.
- `&` y `|` aceptan **solo enteros** (fallan con `"true"` o `1.5`), evalúan **ambos** lados sin excepción y calculan un resultado a nivel de bits (`expr {2 & 1}` es `0`, ¡aunque tanto `2` como `1` se consideran verdaderos!).

## Inspeccionar strings Boolean con `string is`

Para validar texto no confiable sin provocar una excepción, usa la familia de comandos `string is`:

- `string is boolean ?-strict? string`: devuelve `1` si `string` es un literal Boolean válido, y `0` en caso contrario.
- `string is true ?-strict? string`: devuelve `1` si `string` es un literal verdadero válido (`1`, `true`, `yes`, `on` o un prefijo no ambiguo).
- `string is false ?-strict? string`: devuelve `1` si `string` es un literal falso válido (`0`, `false`, `no`, `off` o un prefijo no ambiguo).

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

Comportamientos clave que conviene recordar:

- **Pasa siempre `-strict` al validar**: históricamente, `string is <class> ""` devuelve `1` con un string vacío, para que los campos de formulario interactivos puedan quedarse en blanco mientras se escriben.
  Al pasar `-strict`, los strings vacíos devuelven `0`.
- **Solo vocabulario Boolean**: a diferencia de `expr` y `bool()`, `string is boolean` rechaza enteros y números de punto flotante generales como `2`, `-1`, `0x1` o `0.0`.

## Trampas comunes

- **Comparar valores Boolean con `==`**: nunca escribas `expr {$flag == true}` ni `expr {$flag == 1}`.
  En Tcl, `==` hace una comparación numérica solo cuando ambos operandos son números; en caso contrario compara strings, así que tanto `expr {"true" == 1}` como `expr {"yes" == "true"}` dan `0`.
  Escribe `expr {bool($flag)}` (o `expr {!$flag}` para negar), y para comparar dos valores Boolean por equivalencia lógica usa `expr {bool($a) == bool($b)}`.
- **Esperar que `expr {$flag}` con un solo argumento devuelva `1` o `0`**: `expr {$flag}` devuelve `"true"` si `$flag` es `"true"`.
  Usa `expr {bool($flag)}` cuando necesites un valor de retorno `1` o `0`.
- **Olvidar `-strict` en `string is boolean`**: `[string is boolean ""]` da `1`, mientras que `expr {bool("")}` lanza un error.
  Escribe siempre `string is boolean -strict $val`.
- **Usar `&` o `|` en lugar de `&&` o `||`**: los operadores `&` y `|` sueltos son operadores de bits para enteros que ni hacen cortocircuito ni aceptan palabras como `"true"`.
