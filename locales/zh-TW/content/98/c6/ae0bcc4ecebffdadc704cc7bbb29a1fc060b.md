# 引號與替換

Tcl 的整套語法由一小組共 12 條規則所支配，這組規則稱為[**Dodekalogue**][dodekalogue]。
大多數程式語言會為關鍵字、運算子和字串常值各自採用不同的語法規則。
Tcl 則不然，它會把每個腳本解析成一條條由字詞組成的指令，在單次由左至右的掃描中對這些字詞套用引號與替換，然後把得到的字詞交給各個指令。

## 字詞與引號的界線

預設情況下，空白（空格與定位字元）會分隔字詞，而換行或分號（`;`）會分隔指令。若想在單一字詞中包含空格、換行或分號，就必須用大括號`{}`或雙引號`""`將它括起來。

Tcl 有一條關鍵規則：引號與大括號只有在出現在字詞的**第一個字元**時才會生效。如果`"`或`{`出現在字詞中間，Tcl 會將它視為普通的字面字元：

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## 大括號（`{}`）：延後與字面分組

大括號會把直到對應右大括號為止的所有內容組成單一字詞，且不進行變數、指令或反斜線替換：

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

`{...}`內部的巢狀大括號會被追蹤並保留為值的一部分，這也是為什麼程序本體、`if` 區塊和 `expr` 運算式都會用大括號包起來。因為 Tcl 即使在`{...}`內部也會計算大括號的巢狀層級，所以大括號字詞內若有任何未配對的字面大括號，都必須用反斜線跳脫（`\{`或`\}`）。

「大括號內不進行替換」的唯一例外是**反斜線加換行**（`\` 位於行末）：Tcl 會把反斜線、換行，以及下一行開頭的空格或定位字元替換成單一空格，即使在大括號內也一樣。

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## 雙引號（`""`）：分組並允許替換

雙引號會把直到對應右引號為止的所有內容組成單一字詞，包括空格、換行與分號。與大括號不同，雙引號允許在字詞內進行變數替換（`$`）、指令替換（`[...]`）與反斜線替換（`\`）：

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

實際的版本號可能會因你安裝的 Tcl 版本而有所不同。

## 變數替換（`$`）

當 Tcl 遇到`$`時，會讀取變數名稱並替換成它的值。共有兩種形式：

- `$name`：讀取由 ASCII 字母、數字與底線組成的變數。
- `${name}`：讀取名稱中含有`[A-Za-z0-9_]`以外字元的變數，或將名稱與相鄰字元隔開。

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## 指令替換（`[...]`）

方括號`[...]`會叫用一段巢狀 Tcl 腳本，並以該腳本最後一個指令的回傳值取代整個方括號運算式：

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

指令替換可以彼此巢狀，而且不會產生新的字詞界線：

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

指令替換若作為整個字詞使用，永遠恰好是一個引數，即使它的結果含有空格也一樣：

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## 反斜線替換（`\`）

反斜線`\`會取消下一個字元的特殊意義，或產生控制字元或 Unicode 字元。常見的跳脫序列包括：

- `\$`、`\[`、`\]`、`\"`、`\\`、`\{`、`\}`：字面的特殊字元。
- `\n`、`\t`、`\r`、`\a`、`\b`、`\f`、`\v`：標準控制字元。
- `\xHH`：2 位數的十六進位字元。
- `\uHHHH` 與 `\UHHHHHHHH`：4 位數與 8 位數的 Unicode 碼位（Tcl 9 能完整支援 Unicode 跳脫序列）。
- `\`後接換行：續行，會把反斜線、換行，以及下一行開頭的縮排合併成單一空格。

```tcl
puts "A\tB\nSmile: \u263A"
```

## 單次求值（不重新掃描）

Tcl 以**單次**由左至右的方式執行替換。變數或指令替換的結果不會被重新掃描，因此不會再觸發`$`、`[...]`或字詞分割字元：

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

因為 Tcl 不會重新依空格分割替換後的值，所以含有空格的變數在傳給指令時仍會是單一引數：

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## 常見陷阱

- **把引號或大括號放在字詞中間**：`set x hello"world"`會把引號當成字面字元保留；應該用引號把整個字詞括起來（`"helloworld"`）。
- **在雙引號內忘了在字面的`$`或`[`前加`\`**：不需要替換時改用大括號`{...}`，或在`"..."`內用`\$`與`\[`跳脫。
- **`proc` 本體註解中的大括號未配對**：因為 `proc` 本體是一個大括號字詞，即使在`#`註解裡，只要有未配對的`{`或`}`，就會導致解析失敗，除非先跳脫。

  ~~~~exercism/caution
  這是個經常犯的錯誤。
  
  與大多數程式語言不同，Tcl 在尋找大括號字詞的結尾時不會辨識註解。
  它只會計算大括號，因此註解的內容會被當作一般文字看待。
  註解要到稍後本體被當作腳本求值時才會被辨識。
  註解中成對的大括號無害，但只要有一個未配對，就會讓計數出錯：

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  未配對的`}`會讓本體提早結束，於是原本本體剩下的部分就會被當成最上層指令執行。
  只要在註解中讓大括號成對，或將它們跳脫（`\{`、`\}`），就能避免這個問題。
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
