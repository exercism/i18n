# Einführung

## Assoziative Arrays

Assoziative Arrays verwenden Strings als Indizes, nicht Zahlen.
Alles, was im Konzept [Arrays][arrays] beschrieben wird, gilt auch für assoziative Arrays, allerdings mit ein paar kleinen Unterschieden.
Im Allgemeinen verwenden wir den Begriff „Schlüssel“ und nicht „Index“: Assoziative Arrays ordnen Schlüsseln Werte zu.

### Ein assoziatives Array deklarieren

Anders als Arrays **müssen** assoziative Arrays deklariert werden.
Verwende die Option `-A` für `declare` (oder `local` in einer Funktion):

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### Ein assoziatives Array initialisieren

Die Schlüssel-Wert-Paare werden in der Liste in runden Klammern angegeben:

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

Dies gibt Folgendes aus:

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
Beachte, dass assoziative Arrays **ungeordnet** sind.
~~~~

Die Deklaration und Initialisierung können in einer Zeile erfolgen.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

In neueren Bash-Versionen kann die Initialisierung eine Liste der Form `(key value key value ...)` verwenden.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
Diese Syntax `(key value ...)` erfordert getrennte Wörter in der zusammengesetzten Zuweisung. Deshalb funktioniert das direkte Expandieren eines anderen Arrays in Bash 5.3+ **nicht** wie erwartet:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Statt `"${kv[@]}"` in abwechselnde Schlüssel und Werte aufzuteilen, behandelt Bash die gesamte Expansion als einen einzelnen Schlüssel mit leerem Wert (und schlägt mit `bad array subscript` fehl, wenn `kv` leer ist).
Um ein assoziatives Array aus einem indizierten Array zu füllen, iteriere in Zweierschritten über dessen Indizes und weise jedes Paar explizit zu.
~~~~

### Auf Werte zugreifen

Die gleiche Syntax wie für numerisch indizierte Arrays wird verwendet, um auf Elemente zuzugreifen: `${mymap[$key]}`.

Die Schlüssel assoziativer Arrays werden nicht in einem arithmetischen Kontext ausgewertet.
Die übliche Syntax der Parametererweiterung (das `$`) ist erforderlich.

### Prüfen, ob ein Schlüssel existiert

Verwende den `-v`-Test, ähnlich wie bei [numerisch indizierten Arrays][arrays]:

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

So unterscheidest du einen fehlenden Schlüssel von einem Schlüssel, dessen Wert ein leerer String ist.

### Einem assoziativen Array zuweisen

Zuweisungen verwenden dieselbe Syntax wie bei numerisch indizierten Arrays:

```bash
mymap[$key]="$value"
```

### Einen Schlüssel entfernen

Verwende den Befehl `unset`, wie du es im Konzept [Arrays][arrays] gesehen hast.

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
Die einfachen Anführungszeichen hindern die _Shell_ daran, `$key` zu expandieren. `unset` erhält dadurch den wörtlichen Text `mymap[$key]`.
Der Befehl `unset` selbst expandiert dann `$key`, wenn er ermittelt, welches Element entfernt werden soll.
Dadurch bleiben auch Schlüssel mit Leerzeichen oder Glob-Zeichen unverändert.
~~~~

### Die Schlüssel zählen

Die Anzahl der Schlüssel-Wert-Paare ergibt sich aus derselben Syntax wie die Länge eines Arrays:

```bash
echo "${#mymap[@]}"
```

### Iterieren

Du kannst eine Schleife mit `for value in "${mymap[@]}"` verwenden, um zu iterieren.
In der Regel möchtest du aber auch den zugehörigen Schlüssel haben.

Verwende die Syntax `"${!mymap[@]}"`, die wir im Konzept [Arrays][arrays] gesehen haben.

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

Dies gibt Folgendes aus:

```
second -> bar
first -> foo
third -> baz
```

Denk daran: Die Schlüssel haben keine Reihenfolge.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
