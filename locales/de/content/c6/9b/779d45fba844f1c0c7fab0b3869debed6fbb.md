# Überblick

Das Modul `re` gleicht **Parsing Expression Grammars** (PEGs) ab, die als Text geschrieben sind. Es baut auf der LPeg-Bibliothek auf und wird mit `require 're'` geladen.
PEGs können Dinge, die Lua-Muster nicht können: zwischen Alternativen wählen, Gruppen wiederholen, vorausschauen und verschachtelte Strukturen abgleichen.

## Funktionen

| Funktion | Ergebnis |
| --- | --- |
| `re.match subject, pattern, init` | für einen Treffer ab `init` (Standard 1): die Captures oder, ohne Captures, die Position nach dem Treffer |
| `re.find subject, pattern, init` | die Start- und Endposition des ersten Treffers ab `init`; Captures werden nicht zurückgegeben |
| `re.gsub subject, pattern, repl` | der Ausgangstext mit allen ersetzten Treffern |
| `re.compile pattern, defs` | ein wiederverwendbares Muster-Objekt |

`match` und `find` geben bei einem Fehlschlag `nil` zurück.
`match` ist **verankert**: Es versucht es nur an der Startposition.
Das Muster muss nicht den ganzen Ausgangstext verbrauchen, also beende es mit `!.`, wenn es das tun soll.

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

Das Argument `repl` von `re.gsub` kann ein String, eine Tabelle oder eine Funktion sein.
In einem String steht `%1` für das erste Capture und `%0` für den gesamten Treffer; verwende `%0`, wenn das Muster keine Captures hat.
In einer Tabelle wird mit dem ersten Capture oder dem gesamten Treffer nachgeschlagen, und ein `nil`-Ergebnis lässt den Treffer unverändert.
Anders als bei `string.gsub` darf eine Funktion weder `nil` noch `false` zurückgeben, und eine Tabelle darf kein `false` enthalten, sonst wirft `re.gsub` einen Fehler.
Gib den Treffer selbst zurück, um ihn unverändert zu lassen.

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## Syntax

Leerraum zwischen den Teilen eines Musters wird ignoriert, und `--` beginnt einen Kommentar.

| Muster | Trifft auf |
| --- | --- |
| `'text'`, `"text"` | wörtlichen Text; innerhalb der Anführungszeichen gibt es keine Escape-Sequenzen |
| `[abc]`, `[a-z]`, `[^a-z]` | ein Zeichen aus einer Menge oder nicht aus einer Menge |
| `.` | ein beliebiges Zeichen |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | Buchstabe, Ziffer, Buchstabe oder Ziffer, Leerraum, Kleinbuchstabe, Großbuchstabe, Satzzeichen, Hexadezimalziffer, Steuerzeichen; ein Großbuchstabe negiert |
| `%nl` | einen Zeilenumbruch |
| `p q` | eine Sequenz |
| `p / q` | eine geordnete Auswahl |
| `p?`, `p*`, `p+` | optional, null oder mehr, eins oder mehr |
| `p^n`, `p^+n`, `p^-n` | genau, mindestens, höchstens `n` |
| `&p`, `!p` | Und-Prädikat, Nicht-Prädikat |
| `(p)` | eine Gruppierung |
| `name`, `<name>` | eine Regel in der Grammatik; beide Formen bedeuten dasselbe |

Um ein Anführungszeichen zu treffen, schließe es in die andere Art von Anführungszeichen ein.

Einige Gewohnheiten aus Lua-Mustern lassen sich nicht übertragen:

- Runde Klammern gruppieren nur; verwende `{ }` zum Capturen.
- `%` kann kein Satzzeichen escapen, auch nicht innerhalb einer Menge.
- Es gibt keine `$`- oder `-`-Wiederholung; verwende `!.` für das Ende des Ausgangstexts.
- `^` wird für Anzahlangaben verwendet und innerhalb einer Menge, um sie zu negieren.

In einer Menge wird eine Zeichenklasse, auf die ein Buchstabe, eine Ziffer oder `_` folgt, als längerer Name gelesen, daher ist `[%d_]` ein Fehler.
Setze diese Zeichen vor die Klasse: `[_%d]`.

## PEG-Semantik

Ein Lua-Muster kann Zeichen zurückgeben und es erneut versuchen, wenn der Rest des Musters fehlschlägt.
Ein PEG kann nicht in eine Auswahl oder Wiederholung zurückkehren, die bereits erfolgreich war.

In `p / q` wird `q` nie versucht, sobald `p` erfolgreich war, selbst wenn später etwas fehlschlägt:

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

Wiederholungen sind außerdem **possessiv**: Sie nehmen alles, was sie können, und geben nichts zurück.

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

Verwende Prädikate, um anzugeben, wo eine Wiederholung aufhören soll, zum Beispiel `(!'end' .)*`.

Ein Prädikat schaut voraus, ohne etwas zu verbrauchen: `&p` ist nur erfolgreich, wenn `p` hier trifft, und `!p` ist nur erfolgreich, wenn `p` nicht trifft.

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

Es gibt keine Option, um Groß- und Kleinschreibung zu ignorieren.
Schreibe beide Schreibweisen aus, zum Beispiel `[Oo][Kk]`, oder wandle den Ausgangstext zuerst in Kleinbuchstaben um.

## Grammatiken

Eine Grammatik ist eine Liste von Regeln `name <- pattern`.
Der Abgleich beginnt mit der ersten Regel.
Regeln dürfen rekursiv sein, daher lassen sich verschachtelte Strukturen leicht beschreiben:

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

Eine Regel muss etwas verbrauchen, bevor sie sich selbst aufruft.
Eine Regel wie `sum <- sum '+' %d+` ist **linksrekursiv**, und `re` lehnt sie ab.
Schreibe sie stattdessen mit einer Wiederholung: `sum <- %d+ ('+' %d+)*`.

Ein `[[...]]`-String endet beim ersten `]]`, verwende daher `[=[...]=]` für ein Muster, das `]]` enthält.

## Captures

| Muster | Erzeugt |
| --- | --- |
| `{p}` | den Text, den `p` trifft, gefolgt von allen Captures darin |
| `{}` | die aktuelle Position |
| `{\| p \|}` | eine Tabelle der Captures in `p` |
| `{:name: p :}` | das Capture von `p` (oder den gematchten Text, wenn es keins hat), abgelegt unter `name` in der umgebenden Tabelle |
| `{~ p ~}` | den Text, den `p` trifft, wobei jedes Capture darin durch seinen Wert ersetzt ist |
| `=name` | denselben Text, den die Gruppe `name` gecaptured hat |
| `p -> 'text'` | den String, wobei `%1`, `%2`, ... durch Captures ersetzt sind |
| `p -> number` | nur das Capture mit dieser Nummer |
| `p -> {}` | eine Tabelle der Captures, wie `{\| p \|}` |
| `p -> name` | das Ergebnis der Funktion `name` oder ein Nachschlagen, wenn `name` eine Tabelle ist |

### Benannte Captures

Benannte Gruppen bauen Tabellen mit Schlüsseln:

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### Substitution

`{~ ~}` kopiert den gematchten Text und ersetzt die gecapturten Teile:

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### Rückverweise

`=name` verlangt denselben Text noch einmal.
Unten bedeutet `! =quote .` „jedes Zeichen, das nicht das öffnende Anführungszeichen ist“:

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## Definitionen

Das zweite Argument von `re.compile` ist eine Tabelle mit Werten, die die Grammatik benennen darf.
`re.match` nimmt keine solche Tabelle, also kompiliere zuerst.

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

Ein Name nach `%` stammt ebenfalls aus dieser Tabelle, sodass du ein kompiliertes Muster wiederverwenden kannst:

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### Captures zur Match-Zeit

`p => name` ruft die Funktion **während des Abgleichs** auf, als `name(subject, position, ...)`.
`position` liegt direkt hinter dem Text, den `p` trifft, und `...` sind seine Captures oder der gesamte Treffer, wenn es keine hat.
Ein Rückgabewert `true` akzeptiert den Treffer, `false` oder `nil` lehnt ihn ab.
Die Captures von `p` werden von `match` nicht zurückgegeben:

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### Akkumulieren

`p >> name` kombiniert Captures von links nach rechts.
Es steht hinter einem früheren Capture, das den Startwert bildet.
Die Funktion wird mit dem bisherigen Wert und den Captures von `p` aufgerufen, und ihr Ergebnis wird zum neuen Wert:

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## Wann du was verwendest

Lua-Muster reichen aus, um einfache Formen zu finden oder zu ersetzen, und brauchen keine Bibliothek.
Greif zu `re`, wenn du Alternativen, wiederholte Gruppen, Lookahead oder Verschachtelung brauchst.
Wenn du Muster aus MoonScript-Werten statt aus Text bauen willst, verwende die zugrunde liegende LPeg-Bibliothek.
