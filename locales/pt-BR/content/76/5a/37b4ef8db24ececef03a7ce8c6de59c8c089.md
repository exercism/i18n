# Introdução

## Namespaces

Por padrão, os procedimentos e as variáveis de nível superior em Tcl ficam no namespace global (`::`).
À medida que os programas crescem, colocar tudo em `::` aumenta o risco de colisão de nomes.
Namespaces agrupam comandos e variáveis relacionados em escopos separados, mais ou menos como módulos ou pacotes em outras linguagens.

### Criando um namespace (`namespace eval`)

Use `namespace eval name script` para criar um namespace (caso ele ainda não exista) e avaliar `script` dentro dele:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

Dentro de `namespace eval`, o `proc` define comandos nesse namespace, e não em `::`.
Fora do namespace, você chama o comando qualificando o nome com `::`, como `math::double` ou `::math::double`.
Se você chamar `namespace eval` de novo com o mesmo nome, o Tcl reabre o namespace existente e avalia o novo script dentro dele.

### Variáveis de namespace (`variable`)

Use `variable` dentro de `namespace eval` para declarar uma variável de escopo de namespace, e use `variable` dentro de um `proc` para se ligar a essa variável do namespace:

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

Dentro de um `proc`, `variable value` liga o nome local `value` a `counter::value`, ou seja, à variável do namespace onde o procedimento foi definido, e não à do namespace de quem chamou.

### Exportando comandos e ensembles

Em vez de obrigar quem chama a digitar `math::double` ou `counter::next`, você pode expor um namespace como um único comando com subcomandos (assim como `string` ou `dict`), usando `namespace export` e `namespace ensemble create`:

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

Só os comandos exportados se tornam subcomandos do ensemble `math`; o `helper` continua privado ao namespace (`math::helper`).
Você pode listar vários comandos em `namespace export` ou passar `*` para exportar todos os comandos do namespace.

### Importando e o namespace atual

Você também pode trazer os comandos exportados de outro namespace diretamente para o escopo atual com `namespace import`:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

Dentro de um namespace ou procedimento, `namespace current` retorna o nome totalmente qualificado do namespace atual (por exemplo, `::math` ou `::`).
