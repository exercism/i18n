# Boolesche Werte

In Tcl werden kanonische boolesche Ergebnisse durch die Ganzzahlen `1` (wahr) und `0` (falsch) dargestellt.
Gleichzeitig akzeptieren Tcl-Befehle und -Ausdrücke eine reiche Auswahl boolescher Strings, bei denen die Groß- und Kleinschreibung keine Rolle spielt.
Tcl cacht nach der ersten Prüfung eine interne native boolesche Darstellung, damit wiederholte Auswertungen schnell bleiben.

## Boolesches Vokabular und Wahrheitswerte

Tcl kennt in booleschen Kontexten zwei sich überschneidende Kategorien von Werten, je nachdem, welcher Befehl verwendet wird:

| Kategorie | Wahre Werte | Falsche Werte | Akzeptiert von |
| --- | --- | --- | --- |
| Boolesche Literale | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| Beliebige Zahlen | Jede Ganzzahl oder Gleitkommazahl ungleich null (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (nicht `string is boolean`) |

Boolesche Wörter sind **unabhängig von Groß- und Kleinschreibung** (`True`, `YES`, `oFf`), und Tcl akzeptiert außerdem jedes **eindeutige Präfix** eines booleschen Wortes (`t`, `tr`, `y`, `f`, `n`, `of`):

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

Der einzelne Buchstabe `"o"` wird abgelehnt (`expected boolean value but got "o"`), weil er zwischen `on` und `off` mehrdeutig ist.
Bevorzuge in Code, den du selbst schreibst, zur Klarheit das kanonische `1`/`0` oder die vollständigen Wörter `true`/`false`; die Präfix-Übereinstimmung gibt es vor allem, um interaktive Eingaben oder Konfigurationseingaben zu verarbeiten.

~~~~exercism/note
Warum akzeptiert Tcl `yes`/`no`, `on`/`off` und abgekürzte Präfixe als boolesche Werte?
Tcl entstand 1988 als interaktive Befehlssprache, die in Workstation-Tools eingebettet war, deshalb waren `yes`/`no` und Präfix-Kurzformen (`y`, `n`, `t`, `f`) von Anfang an eingebaut, um an der Kommandozeile Tipparbeit zu sparen.
`on` und `off` kamen 1992 während der frühen Tk-Entwicklung hinzu, um zu X11-Ressourcendateien (`.Xdefaults`) und zu schalterartigen Optionen für Widgets und Kanäle zu passen.
~~~~

### Barewords in `expr`

Innerhalb von `expr {...}` werden Wörter ohne Anführungszeichen normalerweise als Syntaxfehler abgelehnt (`invalid bareword`), mit zwei Ausnahmen: erkannte boolesche Wörter (einschließlich ihrer eindeutigen Präfixe) und die Gleitkommawerte `Inf`/`NaN`.
Dadurch können `true`, `false`, `yes`, `no`, `on` und `off` direkt als Literale in geschweiften Ausdrücken auftauchen:

```tcl
puts [expr {true && !off}]
# => 1
```

## Logische Operatoren und Vorrang in `expr`

`expr` bietet drei logische Operatoren, aufgelistet vom höchsten zum niedrigsten Vorrang:

| Operator | Stelligkeit | Vorrang | Beschreibung |
| --- | --- | --- | --- |
| `!` | Unäres Präfix | Höchster | Logisches NOT (`1`, wenn der Operand falsch ist, `0`, wenn er wahr ist) |
| `&&` | Binäres Infix | Mittlerer | Logisches UND mit Kurzschlussauswertung |
| `\|\|` | Binäres Infix | Niedrigster | Logisches ODER mit Kurzschlussauswertung |

Alle drei Operatoren geben immer `1` oder `0` zurück:

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### Kurzschlussauswertung

`&&` und `||` werten zuerst ihren linken Operanden aus und werten den rechten Operanden nur aus, wenn es nötig ist:

- In `a && b` gibt `expr` sofort `0` zurück, wenn `a` falsch ist, ohne `b` auszuwerten.
- In `a || b` gibt `expr` sofort `1` zurück, wenn `a` wahr ist, ohne `b` auszuwerten.

Durch die Kurzschlussauswertung kannst du einen Ausdruck absichern, der bei ungültiger Eingabe sonst fehlschlagen würde:

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

Weil `[string is boolean -strict $raw]` `0` zurückgibt, versucht `expr` nie, `$raw` als booleschen Wert zu lesen.

### Werte mit `bool()` normalisieren

Ein `expr` mit einem einzigen Operanden gibt seinen Operanden unverändert zurück (`expr {"true"}` ergibt `"true"`, und `expr {42}` ergibt `42`).
Wenn eine Prozedur aus einer Variable, die `"yes"`, `"false"` oder eine Zahl enthalten kann, die kein boolescher Wert ist, ein kanonisches `1` oder `0` zurückgeben soll, packe sie in `bool()` (was sich zu `::tcl::mathfunc::bool` auflöst) oder negiere doppelt mit `!!`:

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### Logische vs. bitweise Operatoren

Verwechsle die logischen Operatoren `&&` und `||` nicht mit den einzeichigen bitweisen Operatoren `&` und `|`:

- `&&` und `||` akzeptieren jedes boolesche Wort und jede Zahl, werten per Kurzschluss aus und geben immer `1` oder `0` zurück.
- `&` und `|` akzeptieren **nur Ganzzahlen** (sie scheitern an `"true"` oder `1.5`), werten **beide** Seiten sofort aus und berechnen ein bitweises Ergebnis (`expr {2 & 1}` ist `0`, obwohl sowohl `2` als auch `1` wahr sind!).

## Boolesche Strings mit `string is` prüfen

Um nicht vertrauenswürdigen Text zu prüfen, ohne eine Ausnahme auszulösen, verwendest du die Befehlsfamilie `string is`:

- `string is boolean ?-strict? string`: Gibt `1` zurück, wenn `string` ein gültiges boolesches Literal ist, andernfalls `0`.
- `string is true ?-strict? string`: Gibt `1` zurück, wenn `string` ein gültiges Wahr-Literal ist (`1`, `true`, `yes`, `on` oder ein eindeutiges Präfix).
- `string is false ?-strict? string`: Gibt `1` zurück, wenn `string` ein gültiges Falsch-Literal ist (`0`, `false`, `no`, `off` oder ein eindeutiges Präfix).

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

Wichtige Verhaltensweisen, die du dir merken solltest:

- **Übergib zur Validierung immer `-strict`**: Historisch gibt `string is <class> ""` bei einem leeren String `1` zurück, damit interaktive Formularfelder leer bleiben können, während getippt wird.
  Mit `-strict` geben leere Strings `0` zurück.
- **Nur boolesches Vokabular**: Anders als `expr` und `bool()` lehnt `string is boolean` allgemeine Ganzzahlen und Gleitkommazahlen wie `2`, `-1`, `0x1` oder `0.0` ab.

## Häufige Stolperfallen

- **Boolesche Werte mit `==` vergleichen**: Schreibe niemals `expr {$flag == true}` oder `expr {$flag == 1}`.
  In Tcl führt `==` nur dann einen numerischen Vergleich durch, wenn beide Operanden Zahlen sind; andernfalls vergleicht es Strings, sodass `expr {"true" == 1}` und `expr {"yes" == "true"}` beide `0` ergeben!
  Schreibe `expr {bool($flag)}` (oder `expr {!$flag}` für die Negation) und vergleiche zwei boolesche Werte auf logische Äquivalenz mit `expr {bool($a) == bool($b)}`.
- **Erwarten, dass ein einargumentiges `expr {$flag}` `1` oder `0` zurückgibt**: `expr {$flag}` gibt `"true"` zurück, wenn `$flag` gleich `"true"` ist.
  Verwende `expr {bool($flag)}`, wenn ein Rückgabewert von `1` oder `0` gefordert ist.
- **`-strict` bei `string is boolean` vergessen**: `[string is boolean ""]` ergibt `1`, während `expr {bool("")}` einen Fehler auslöst.
  Schreibe immer `string is boolean -strict $val`.
- **`&` oder `|` statt `&&` oder `||` verwenden**: Einzelne `&` und `|` sind bitweise Ganzzahloperatoren, die weder per Kurzschluss auswerten noch Wörter wie `"true"` akzeptieren.
