# 简介

## 命名空间

默认情况下，Tcl 中的过程和顶层变量都位于全局命名空间（`::`）中。随着程序不断变大，把所有东西都塞进`::`里会增加名称冲突的风险。命名空间把相关的命令和变量归入各自独立的作用域，很像其他语言中的模块或包。

### 创建命名空间（`namespace eval`）

用`namespace eval name script`创建一个命名空间（如果它还不存在），并在其中执行`script`：

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

在`namespace eval`内部，`proc`定义的命令属于该命名空间，而不是`::`。在命名空间外部调用命令时，要用`::`限定它的名字，例如`math::double`或`::math::double`。如果用相同的名字再次调用`namespace eval`，Tcl 会重新打开已有的命名空间，并在其中执行新的脚本。

### 命名空间变量（`variable`）

在`namespace eval`中用`variable`声明一个属于该命名空间作用域的变量，在`proc`中用`variable`链接到那个命名空间变量：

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

在`proc`内部，`variable value`把局部名字`value`链接到`counter::value`，也就是定义该过程时所在命名空间中的变量，而不是调用方命名空间中的变量。

### 导出命令和命令集合

不必强迫调用方每次都写`math::double`或`counter::next`，你可以用`namespace export`和`namespace ensemble create`把一个命名空间暴露成一个带子命令的单一命令（就像`string`或`dict`那样）：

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

只有被导出的命令才会成为`math`命令集合的子命令；`helper`仍然为该命名空间私有（`math::helper`）。你可以在`namespace export`中列出多个命令，也可以传入`*`来导出命名空间中的全部命令。

### 导入与当前命名空间

你还可以用`namespace import`把另一个命名空间导出的命令直接引入当前作用域：

```tcl
namespace import math::double
puts [double 7]
# => 14
```

在命名空间或过程内部，`namespace current`返回当前命名空间的完全限定名（例如`::math`或`::`）。
