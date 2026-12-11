# 簡介

## 命名空間

在 Tcl 中，程序與頂層變數預設存在於全域命名空間（`::`）裡。
隨著程式成長，把所有東西都塞進`::`裡，就會有名稱衝突的風險。
命名空間會把相關的指令與變數分組到各自獨立的作用域中，就像其他語言的模組或套件那樣。

### 建立命名空間（`namespace eval`）

用`namespace eval name script`建立命名空間（如果它還不存在），並在其中求值`script`：

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

在`namespace eval`裡面，`proc`會把指令定義在那個命名空間中，而不是定義在`::`裡。
在命名空間外面，你要用`::`限定指令的名稱才能呼叫它，例如`math::double`或`::math::double`。
如果你再用同樣的名稱呼叫一次`namespace eval`，Tcl 會重新開啟既有的命名空間，並在其中求值新的腳本。

### 命名空間變數（`variable`）

在`namespace eval`裡用`variable`宣告屬於該命名空間的變數，並在`proc`裡用`variable`連結到那個命名空間變數：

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

在`proc`裡面，`variable value`會把區域名稱`value`連結到`counter::value`，也就是定義該程序的命名空間中的變數，而不是呼叫者所在的命名空間。

### 匯出指令與集成指令

與其強迫呼叫者自己輸入`math::double`或`counter::next`，你可以用`namespace export`和`namespace ensemble create`，把一個命名空間公開成單一指令，再以子指令的方式使用（就像`string`或`dict`那樣）：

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

只有匯出的指令會成為`math`集成指令的子指令；`helper`則保持為該命名空間私有（`math::helper`）。
你可以在`namespace export`中列出多個指令，或傳入`*`來匯出命名空間中的所有指令。

### 匯入與目前命名空間

你也可以用`namespace import`，把另一個命名空間匯出的指令直接帶進目前的作用域：

```tcl
namespace import math::double
puts [double 7]
# => 14
```

在命名空間或程序裡面，`namespace current`會回傳目前命名空間的完整名稱（例如`::math`或`::`）。
