# Introducción

## Espacios de nombres

De forma predeterminada, los procedimientos y las variables de nivel superior en Tcl viven en el espacio de nombres global (`::`).
A medida que los programas crecen, ponerlo todo en `::` aumenta el riesgo de colisiones de nombres.
Los espacios de nombres agrupan comandos y variables relacionados en ámbitos separados, de forma muy parecida a los módulos o paquetes de otros lenguajes.

### Crear un espacio de nombres (`namespace eval`)

Usa `namespace eval name script` para crear un espacio de nombres (si todavía no existe) y evaluar `script` dentro de él:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

Dentro de `namespace eval`, `proc` define comandos en ese espacio de nombres y no en `::`.
Fuera del espacio de nombres, llamas al comando calificando su nombre con `::`, por ejemplo `math::double` o `::math::double`.
Si vuelves a llamar a `namespace eval` con el mismo nombre, Tcl reabre el espacio de nombres existente y evalúa el nuevo script dentro de él.

### Variables de espacio de nombres (`variable`)

Usa `variable` dentro de `namespace eval` para declarar una variable con ámbito de espacio de nombres, y usa `variable` dentro de un `proc` para enlazarla con esa variable del espacio de nombres:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

Dentro de un `proc`, `variable value` enlaza el nombre local `value` con `counter::value`, es decir, con la variable del espacio de nombres donde se define el procedimiento, no con la del espacio de nombres de quien lo llama.

### Exportar comandos y ensembles

En lugar de obligar a quien llama a escribir `math::double` o `counter::next`, puedes exponer un espacio de nombres como un solo comando con subcomandos (igual que `string` o `dict`) usando `namespace export` y `namespace ensemble create`:

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

Solo los comandos exportados se convierten en subcomandos del ensemble `math`; `helper` queda privado en el espacio de nombres (`math::helper`).
Puedes listar varios comandos en `namespace export` o pasar `*` para exportar todos los comandos del espacio de nombres.

### Importar y el espacio de nombres actual

También puedes traer los comandos exportados de otro espacio de nombres directamente al ámbito actual con `namespace import`:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

Dentro de un espacio de nombres o de un procedimiento, `namespace current` devuelve el nombre totalmente cualificado del espacio de nombres actual (por ejemplo, `::math` o `::`).
