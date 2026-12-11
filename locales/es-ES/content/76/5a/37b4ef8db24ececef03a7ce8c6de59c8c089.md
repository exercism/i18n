# Introducción

## Namespaces

De forma predeterminada, los procedimientos y las variables de nivel superior en Tcl viven en el namespace global (`::`).
A medida que los programas crecen, ponerlo todo en `::` corre el riesgo de provocar colisiones de nombres.
Los namespaces agrupan comandos y variables relacionados en scopes separados, de forma muy parecida a los módulos o paquetes de otros lenguajes.

### Crear un namespace (`namespace eval`)

Usa `namespace eval name script` para crear un namespace (si aún no existe) y evaluar `script` dentro de él:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

Dentro de `namespace eval`, `proc` define comandos en ese namespace en lugar de en `::`.
Fuera del namespace, llamas al comando cualificando su nombre con `::`, como `math::double` o `::math::double`.
Si vuelves a llamar a `namespace eval` con el mismo nombre, Tcl reabre el namespace existente y evalúa el nuevo script dentro de él.

### Variables de namespace (`variable`)

Usa `variable` dentro de `namespace eval` para declarar una variable propia del namespace, y usa `variable` dentro de un `proc` para enlazar con esa variable del namespace:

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

Dentro de un `proc`, `variable value` enlaza el nombre local `value` con `counter::value`, es decir, con la variable del namespace donde se define el procedimiento, no con la del namespace de quien llama.

### Exportar comandos y ensembles

En lugar de obligar a quien llama a escribir `math::double` o `counter::next`, puedes exponer un namespace como un único comando con subcomandos (igual que `string` o `dict`) usando `namespace export` y `namespace ensemble create`:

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

Solo los comandos exportados se convierten en subcomandos del ensemble `math`; `helper` permanece privado dentro del namespace (`math::helper`).
Puedes indicar varios comandos en `namespace export` o pasar `*` para exportar todos los comandos del namespace.

### Importar y el namespace actual

También puedes traer los comandos exportados de otro namespace directamente al scope actual con `namespace import`:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

Dentro de un namespace o de un procedimiento, `namespace current` devuelve el nombre totalmente cualificado del namespace actual (por ejemplo, `::math` o `::`).
