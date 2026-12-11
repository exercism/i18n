# はじめに

## 名前空間

Tclでは、プロシージャとトップレベルの変数は、デフォルトでグローバル名前空間（`::`）にあります。プログラムが大きくなるにつれて、すべてを`::`に置くと名前の衝突が起きるおそれがあります。名前空間は、関連するコマンドと変数をまとめて、別々のスコープに分けます。ほかの言語のモジュールやパッケージによく似ています。

### 名前空間を作成する（`namespace eval`）

`namespace eval name script`を使うと、名前空間を作成し（まだ存在しない場合）、その中で`script`を評価できます。

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

`namespace eval`の中では、`proc`は`::`ではなくその名前空間にコマンドを定義します。名前空間の外からコマンドを呼び出すときは、`math::double`や`::math::double`のように、名前に`::`を付けて修飾します。同じ名前で`namespace eval`を再度呼び出すと、Tclは既存の名前空間を開き直し、新しいスクリプトをその中で評価します。

### 名前空間の変数（`variable`）

名前空間に属する変数を宣言するには、`namespace eval`の中で`variable`を使います。その名前空間の変数にリンクするには、`proc`の中で`variable`を使います。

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

`proc`の中で`variable value`と書くと、ローカル名`value`が`counter::value`にリンクされます。これは、呼び出し元の名前空間ではなく、プロシージャが定義されている名前空間の変数です。

### コマンドとアンサンブルをエクスポートする

呼び出し側に`math::double`や`counter::next`と入力させる代わりに、`namespace export`と`namespace ensemble create`を使って、名前空間をサブコマンド付きの1つのコマンドとして公開できます（`string`や`dict`と同じように）。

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

エクスポートされたコマンドだけが`math`アンサンブルのサブコマンドになります。`helper`は名前空間内にプライベートなまま残ります（`math::helper`）。`namespace export`には複数のコマンドを列挙できます。また、`*`を渡すと、その名前空間内のすべてのコマンドをエクスポートできます。

### インポートと現在の名前空間

`namespace import`を使うと、別の名前空間でエクスポートされたコマンドを、現在のスコープに直接取り込むこともできます。

```tcl
namespace import math::double
puts [double 7]
# => 14
```

名前空間またはプロシージャの中で`namespace current`を使うと、現在の名前空間の完全修飾名が返ります（たとえば`::math`や`::`）。
