# Quoting und Substitution

Die gesamte Syntax von Tcl wird von einem kleinen Satz von 12 Regeln bestimmt, der als [**Dodekalogue**][dodekalogue] bekannt ist. Die meisten Sprachen verwenden getrennte Syntaxregeln für Schlüsselwörter, Operatoren und String-Literale. Tcl zerlegt stattdessen jedes Skript in Befehle, die aus Wörtern bestehen, wendet Quoting und Substitution auf diese Wörter in einem einzigen Durchlauf von links nach rechts an und übergibt die resultierenden Wörter an jeden Befehl.

## Wörter und Grenzen des Quotings

Standardmäßig trennen Leerraumzeichen (Leerzeichen und Tabulatoren) Wörter, und Zeilenumbrüche oder Semikolons (`;`) trennen Befehle. Um Leerzeichen, Zeilenumbrüche oder Semikolons in ein einzelnes Wort aufzunehmen, musst du es mit geschweiften Klammern `{}` oder doppelten Anführungszeichen `""` umschließen.

Eine entscheidende Tcl-Regel ist, dass Anführungszeichen und geschweifte Klammern nur wirken, wenn sie als **erstes Zeichen** eines Wortes stehen. Wenn `"` oder `{` in der Mitte eines Wortes vorkommt, behandelt Tcl es als gewöhnliches literales Zeichen:

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Geschweifte Klammern (`{}`): verzögerte und literale Gruppierung

Geschweifte Klammern gruppieren alles bis zur passenden schließenden Klammer zu einem einzigen Wort, ohne Variablen-, Befehls- oder Backslash-Substitution durchzuführen:

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

Verschachtelte geschweifte Klammern innerhalb von `{...}` werden verfolgt und als Teil des Werts beibehalten. Deshalb werden Prozedurrümpfe, `if`-Blöcke und `expr`-Ausdrücke in geschweifte Klammern gesetzt. Da Tcl die Klammerverschachtelung auch innerhalb von `{...}` zählt, muss jede unausgeglichene literale Klammer in einem von geschweiften Klammern umschlossenen Wort mit einem Backslash maskiert werden (`\{` oder `\}`).

Die einzige Ausnahme von „keine Substitution innerhalb geschweifter Klammern“ ist **Backslash-Zeilenumbruch** (`\` ganz am Ende einer Zeile): Tcl ersetzt den Backslash, den Zeilenumbruch und alle führenden Leerzeichen oder Tabulatoren der nächsten Zeile durch ein einzelnes Leerzeichen, auch innerhalb geschweifter Klammern.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Doppelte Anführungszeichen (`""`): Gruppierung mit Substitution

Doppelte Anführungszeichen gruppieren alles bis zum passenden schließenden Anführungszeichen zu einem einzigen Wort, einschließlich Leerzeichen, Zeilenumbrüchen und Semikolons. Anders als geschweifte Klammern erlauben doppelte Anführungszeichen innerhalb des Wortes Variablen-, Befehls- und Backslash-Substitution (`$`, `[...]` und `\`):

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

Deine genaue Versionsnummer kann je nach Tcl-Installation abweichen.

## Variablensubstitution (`$`)

Wenn Tcl auf `$` trifft, liest es den Variablennamen und setzt dessen Wert ein. Es gibt zwei Formen:

- `$name`: Liest eine Variable, die aus ASCII-Buchstaben, Ziffern und Unterstrichen besteht.
- `${name}`: Liest eine Variable, deren Name Zeichen außerhalb von `[A-Za-z0-9_]` enthält, oder trennt den Namen von angrenzenden Zeichen.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Befehlssubstitution (`[...]`)

Eckige Klammern `[...]` rufen ein verschachteltes Tcl-Skript auf und setzen den Rückgabewert seines letzten Befehls an die Stelle des eingeklammerten Ausdrucks:

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

Befehlssubstitutionen können ineinander verschachtelt werden, und sie erzeugen keine neuen Wortgrenzen:

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Eine Befehlssubstitution, die als ganzes Wort verwendet wird, ist immer genau ein Argument, auch wenn ihr Ergebnis Leerzeichen enthält:

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Backslash-Substitution (`\`)

Ein Backslash `\` hebt die besondere Bedeutung des nächsten Zeichens auf oder erzeugt ein Steuer- oder Unicode-Zeichen. Häufige Escape-Sequenzen sind:

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: Literale Sonderzeichen.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: Übliche Steuerzeichen.
- `\xHH`: Hexadezimalzeichen mit zwei Ziffern.
- `\uHHHH` und `\UHHHHHHHH`: Unicode-Codepunkte mit vier bzw. acht Ziffern (Tcl 9 unterstützt vollständige Unicode-Escapes problemlos).
- `\` gefolgt von einem Zeilenumbruch: Zeilenfortsetzung. Sie fasst den Backslash, den Zeilenumbruch und die führende Einrückung der folgenden Zeile zu einem einzelnen Leerzeichen zusammen.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Auswertung in einem einzigen Durchlauf (kein erneutes Scannen)

Tcl führt Substitutionen in einem **einzigen Durchlauf** von links nach rechts aus. Das Ergebnis einer Variablen- oder Befehlssubstitution wird nie erneut nach weiteren `$`, `[...]` oder Worttrennzeichen gescannt:

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Da Tcl substituierte Werte nicht erneut an Leerzeichen aufteilt, bleibt eine Variable mit Leerzeichen ein einzelnes Argument, wenn sie an einen Befehl übergeben wird:

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Häufige Stolperfallen

- **Anführungszeichen oder geschweifte Klammern in die Mitte eines Wortes setzen**: `set x hello"world"` behält die Anführungszeichen als literale Zeichen; setze Anführungszeichen um das gesamte Wort (`"helloworld"`).
- **`\` vor einem literalen `$` oder `[` in doppelten Anführungszeichen vergessen**: Verwende geschweifte Klammern `{...}`, wenn keine Substitution nötig ist, oder maskiere mit `\$` und `\[` innerhalb von `"..."`.
- **Unausgeglichene geschweifte Klammern in Kommentaren innerhalb von `proc`-Rümpfen**: Da ein `proc`-Rumpf ein von geschweiften Klammern umschlossenes Wort ist, bricht eine nicht passende `{` oder `}` selbst in einem `#`-Kommentar das Parsen, sofern sie nicht maskiert ist.

  ~~~~exercism/caution
  Das ist ein häufig gemachter Fehler.
  
  Anders als die meisten Sprachen erkennt Tcl keine Kommentare, während es das Ende eines von geschweiften Klammern umschlossenen Wortes sucht.
  Es zählt nur Klammern, daher wird der Text eines Kommentars wie jeder andere Text behandelt.
  Kommentare werden erst später erkannt, wenn der Rumpf als Skript ausgewertet wird.
  Ausgeglichene Klammern in einem Kommentar sind harmlos, aber eine nicht passende Klammer bringt die Zählung durcheinander:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Eine nicht passende `}` beendet den Rumpf vorzeitig, sodass der Rest des eigentlichen Rumpfs stattdessen als Befehle auf oberster Ebene ausgeführt wird.
  Vermeide das Problem, indem du die Klammern ausgleichst oder sie im Kommentar maskierst (`\{`, `\}`).
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
