# Introdução

## Namespaces

Por predefinição, os procedimentos e as variáveis de nível superior em Tcl vivem no namespace global (`::`).
À medida que os programas crescem, pôr tudo em `::` corre o risco de criar colisões de nomes.
Os namespaces agrupam comandos e variáveis relacionados em âmbitos separados, tal como os módulos ou os pacotes noutras linguagens.

### Criar um namespace (`namespace eval`)

Usa `namespace eval name script` para criar um namespace (caso ainda não exista) e avaliar o `script` dentro dele:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

Dentro de `namespace eval`, o `proc` define comandos nesse namespace e não em `::`.
Fora do namespace, chamas o comando qualificando o nome com `::`, como em `math::double` ou `::math::double`.
Se chamares `namespace eval` outra vez com o mesmo nome, o Tcl reabre o namespace existente e avalia o novo script dentro dele.

### Variáveis de namespace (`variable`)

Usa `variable` dentro de `namespace eval` para declarar uma variável com âmbito de namespace e usa `variable` dentro de um `proc` para ligar a essa variável do namespace:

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

Dentro de um `proc`, `variable value` liga o nome local `value` a `counter::value`, ou seja, à variável do namespace onde o procedimento está definido e não à do namespace de quem chama.

### Exportar comandos e ensembles

Em vez de obrigares quem chama a escrever `math::double` ou `counter::next`, podes expor um namespace como um único comando com subcomandos (tal como `string` ou `dict`), usando `namespace export` e `namespace ensemble create`:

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

Só os comandos exportados passam a ser subcomandos do ensemble `math`; o `helper` fica privado do namespace (`math::helper`).
Podes listar vários comandos em `namespace export` ou passar `*` para exportar todos os comandos do namespace.

### Importar e o namespace atual

Também podes trazer os comandos exportados de outro namespace diretamente para o âmbito atual com `namespace import`:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

Dentro de um namespace ou de um procedimento, `namespace current` devolve o nome totalmente qualificado do namespace atual (por exemplo, `::math` ou `::`).
