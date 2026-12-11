# Einführung

## Fehlerbehandlung

In Tcl sind Fehler keine besonderen Ausnahmeobjekte, sondern **Rückgabecodes**, begleitet von einer Fehlermeldung und Metadaten.
Neben ihrem normalen Ergebnis (dem Wert, den `return` oder der letzte Befehl liefert) erzeugt jeder Befehl zusätzlich einen internen ganzzahligen Statuscode: `0` (`ok`) für den normalen Abschluss und `1` (`error`), wenn ein Fehler auftritt.
Normalerweise siehst du nur den Ergebniswert, weil Tcl `0` (`ok`) stillschweigend behandelt.
Wenn ein Befehl jedoch einen Fehlercode (`1`) erzeugt, stoppt Tcl die normale Ausführung und wickelt den Aufrufstack ab, bis ein `try`- oder `catch`-Handler ihn abfängt oder das Skript endet.

### Fehler auslösen (`error`, `throw` und `return -code error`)

Tcl bietet drei Hauptwege, einen Fehler zu signalisieren:

- `error message` löst einen allgemeinen Fehler mit der angegebenen Meldung aus.
- `throw typeWords message` löst einen Fehler mit einem strukturierten Fehlercode (durch Leerzeichen getrennte Wörter in geschweiften Klammern, etwa `{INPUT INVALID_PORT}`) und einer für Menschen lesbaren `message` aus.
- `return -code error -errorcode typeWords message` gibt einen Fehler direkt aus einer Prozedur zurück, optional mit Metadaten.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

Verwende `throw` (oder `return -code error -errorcode ...`), wenn Aufrufer bestimmte Fehlerkategorien programmatisch unterscheiden müssen.

### Strukturierte Behandlung mit `try`

Der Befehl `try` wertet einen Rumpf aus und verteilt die Ausführung auf `trap`-, `on`- und `finally`-Klauseln:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` trifft auf Fehler zu, deren `-errorcode` mit `pattern` beginnt (zum Beispiel trifft `trap {INPUT}` auf `{INPUT INVALID_PORT}` zu).
  Die Klauseln werden der Reihe nach geprüft, also setze spezifischere Muster vor allgemeinere.
- `on code {msgVar}` gleicht anhand des Rückgabecodes ab (`ok`, `error`, `return`, `break`, `continue` oder eine Ganzzahl).
  `on error` fängt jeden Fehler ab, unabhängig von seinem `-errorcode`.
- `finally body` läuft immer, nachdem `try` (und ein passender Handler) fertig ist, egal, ob `try` erfolgreich war oder einen Fehler ausgelöst hat.

Die Variablenliste `{msgVar}` kann auch `{}` sein, wenn du die Meldung nicht brauchst, oder `{msgVar optsVar}`, um zusätzlich ein Optionswörterbuch zu erfassen (Wörterbücher werden an anderer Stelle im Lernpfad besprochen).

### Schnelles Abfangen mit `catch`

Für einfache Prüfungen wertet `catch` ein Skript aus und gibt dessen numerischen Rückgabecode zurück (`0` für `ok`, `1` für `error`).
Außerdem speichert es das Ergebnis des Skripts (oder die Fehlermeldung) in einer optionalen Variable:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

Für Fehlerbehandlung mit mehreren Zweigen oder garantierte Aufräumarbeiten ziehe `try` dem Einsatz von `catch` vor.
