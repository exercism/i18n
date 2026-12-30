# Einführung

## Parametererweiterung

_Parametererweiterung_ ist das, was passiert, wenn Bash `$name` durch einen Wert ersetzt.
Mit geschweiften Klammern, `${name...}`, geschrieben, kann sie den Wert auch auf dem Weg nach draußen verändern.

Stell dir vor, du hast eine Variable, die einen Dateinamen enthält, etwa `/home/alice/report.txt`, und du willst nur den Basisnamen, `report.txt`.
Oder vielleicht möchtest du `.txt` durch `.bak` ersetzen, um eine Sicherung anzulegen.
Vielleicht willst du einen Standardwert verwenden, wenn einem Skript kein Argument übergeben wird.
Du könntest ein anderes Programm bemühen, um den String zu ändern, aber Bash kann das alles selbst im Rahmen der Parametererweiterung erledigen.

Einiges davon kommt dir vielleicht aus dem Abschnitt [Variablen][variables] bekannt vor.

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

Die meisten Parametererweiterungen lassen die Variable selbst unverändert.
Sie beeinflussen nur, was die Erweiterung erzeugt.
Um das Ergebnis zu behalten, weise es einer Variablen zu.

Die meisten dieser Formen funktionieren auch bei Positionsparametern, etwa `${1%.txt}`.

### Länge

`${#name}` ist die Anzahl der Zeichen im Wert.
Das ist etwas anderes als `$#`, die Anzahl der Argumente.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
Was als Zeichen zählt, hängt von deiner _Locale_ ab, den Spracheinstellungen deines Systems.
In einer UTF-8-Locale ist `é` ein Zeichen.
In der `C`-Locale zählt Bash Bytes, und `é` braucht zwei davon.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

Manche Symbole, die wie ein einzelnes Zeichen aussehen, etwa ein Flaggen-Emoji, sind eigentlich mehrere aneinandergereihte Zeichen, und jedes davon wird gezählt.
Die Teilstring-Erweiterung zählt auf dieselbe Weise.
~~~~

### Teilstrings

`${name:offset:length}` nimmt `length` Zeichen aus dem Wert in `name`, beginnend an Position `offset`.
Das erste Zeichen steht an Position 0.
Ohne Länge bekommst du alles bis zum Ende.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

Ein negativer Offset zählt vom Ende des Werts.
Ob der Offset positiv oder negativ ist: Wenn er über den Wert hinausreicht, ist das Ergebnis leer.
Setze ein Leerzeichen vor das Minuszeichen, denn `:-` bedeutet etwas anderes, wie wir unten sehen werden.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### Entfernen eines Präfixes oder Suffixes

Diese Erweiterungen entfernen Text, der einem Muster entspricht, von einem Ende des Werts.
Die Muster sind die Glob-Muster, die du in [Dateinamenerweiterung][glob] kennengelernt und in [Bedingungen][conditionals] verwendet hast: `*`, `?` und `[...]`.
Hier gleichen sie gegen den Wert ab, nicht gegen Dateinamen.

| Erweiterung        | Entfernt                         |
| ------------------ | -------------------------------- |
| `${name#pattern}`  | die kürzeste Übereinstimmung am Anfang |
| `${name##pattern}` | die längste Übereinstimmung am Anfang  |
| `${name%pattern}`  | die kürzeste Übereinstimmung am Ende   |
| `${name%%pattern}` | die längste Übereinstimmung am Ende    |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

So merkst du dir, was was ist: Auf einer US-Tastatur steht `#` links von `%`, und `#` arbeitet am linken Ende des Werts.
Ein doppeltes Symbol entfernt mehr.

Das Muster muss direkt am Anfang (oder direkt am Ende) des Werts passen.
Wenn es nicht passt, wird nichts entfernt.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

Damit kannst du das Verzeichnis oder die Dateiendung aus einem Pfad holen.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

Wenn der Wert kein `/` oder kein `.` enthält, passt das Muster nicht, und du bekommst den ganzen Wert zurück.

Ein häufiger Anwendungsfall ist, einen Wert an einem Trennzeichen zu teilen.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

Auf der rechten Seite einer Zuweisung brauchst du keine Anführungszeichen: Bash zerlegt den Wert dort nicht in Wörter.
Wenn der Wert kein `=` enthält, wird nichts entfernt, und sowohl `key` als auch `value` bekommen den ganzen String.

### Suchen und Ersetzen

`${name/pattern/replacement}` ersetzt die erste Übereinstimmung des Musters.
`${name//pattern/replacement}` ersetzt jede Übereinstimmung.
Suchen und Ersetzen ist _gierig_: Jede Übereinstimmung ist so lang wie möglich.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

Ohne Ersatz werden die Übereinstimmungen entfernt.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

Beginne das Muster mit `#`, um nur am Anfang des Werts zu passen, oder mit `%`, um nur am Ende zu passen.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

Um ein `/` zu treffen, setze einen Backslash davor.
Ein Backslash sorgt auch dafür, dass `*` oder `?` wörtlich passen.
Bei Suchen und Ersetzen schreibst du `\#` oder `\%`, um ein wörtliches `#` oder `%` am Anfang eines Musters zu treffen.

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
In Bash 5.2 und neuer steht `&` im Ersatz für den gefundenen Text, selbst wenn die ganze Erweiterung in doppelten Anführungszeichen steht.

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

Um ein einfaches `&` zu bekommen, setze einen Backslash davor.
Die Hinweise und Beispiele in diesem Abschnitt gelten für Bash 5.2 und neuer: Ältere Versionen können den Backslash oder die Anführungszeichen im Ergebnis behalten.

Das gilt auch für ein `&`, das aus einer Variablen kommt.
Setze diese Variable in Anführungszeichen, um ihren Wert unverändert zu verwenden.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### Anführungszeichen und Muster

Setze doppelte Anführungszeichen um die ganze Erweiterung, wie bei einer einfachen Variablen.
Das Muster darin funktioniert weiterhin als Muster.

Wenn das Muster aus einer Variablen kommt, wirken `*`, `?` und `[...]` im Wert der Variablen als Platzhalter.
Setze diese Variable in Anführungszeichen, um ihren Wert wörtlich zu treffen.
In diesem Beispiel passt das nicht in Anführungszeichen gesetzte `***` auf beliebigen Text, sodass die ganze Zeile entfernt wird.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### Standardwerte

Diese Erweiterungen behandeln eine Variable, die möglicherweise keinen Wert hat.
Eine Variable ist _nicht gesetzt_, wenn ihr nie ein Wert zugewiesen wurde, und _leer_, wenn ihr Wert der leere String ist, wie in `name=""`.

| Erweiterung        | Wenn `name` nicht gesetzt oder leer ist            |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | ergibt `word`                                     |
| `${name:=word}`    | weist `name` `word` zu und ergibt dann `word`     |
| `${name:?message}` | gibt `message` als Fehler aus und beendet das Skript |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

Mit `:=` kannst du keine Positionsparameter zuweisen, verwende dafür also `:-`.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

Mit `:?` bricht ein Skript, dem ein Wert fehlt, mit einem Fehler ab.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

Die `1` direkt vor der Meldung ist der Name des Parameters.
Skriptname und Zeilennummer hängen von deinem Skript ab.

Es gibt auch `${name:+word}`, das andersherum funktioniert: Es ergibt nur dann `word`, wenn `name` einen Wert hat.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

Jede dieser Formen kann ohne den Doppelpunkt geschrieben werden: `${name-word}`, `${name=word}`, `${name?message}` und `${name+word}`.
In diesem Fall zählt ein leerer Wert als Wert, und nur eine nicht gesetzte Variable wird als fehlend behandelt.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### Groß-/Kleinschreibung ändern

`^^` wandelt einen Wert in Großbuchstaben um, und `,,` wandelt ihn in Kleinbuchstaben um.
Ein einzelnes `^` oder `,` ändert nur das erste Zeichen.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

Für die Änderung der Groß-/Kleinschreibung brauchst du Bash 4.0 oder neuer.
Das Bash, das mit macOS kommt, ist älter.

### Eine Erweiterung nach der anderen

Du kannst eine dieser Formen nicht auf das Ergebnis einer anderen anwenden: Etwas wie `${${path##*/}%.*}` ist ein Fehler.
Um zwei Dinge mit einem Wert zu machen, gehst du in zwei Schritten vor.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

Das Bash-Handbuch beschreibt diese und weitere Formen in [Shell-Parametererweiterung][param-exp].

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
