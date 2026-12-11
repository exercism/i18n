# Hinweise

## Allgemein

- Verwende für alle Aufgaben `string match ?-nocase? pattern string`.
- Setze wörtliche Glob-Muster immer in geschweifte Klammern `{...}`, damit Tcl `[...]` oder `\` nicht interpretiert, bevor `string match` läuft.
- Die vollständige Syntax von `string match` und von Globs findest du auf der [Handbuchseite zu `string` in Tcl][tcl-string].

## 1. Gleiche einen Pfad mit einem Glob-Muster ab

- Übergib `$pattern` und `$path` direkt an `string match`.

## 2. Gleiche einen Pfad ohne Beachtung der Groß-/Kleinschreibung ab

- Gib die Option `-nocase` in `string match` vor `$pattern` und `$path` an.

## 3. Prüfe auf einen versionierten API-Pfad

- Kombiniere das wörtliche Präfix `/api/v`, eine Zeichenklasse `[0-9]` für eine einzelne Ziffer, einen wörtlichen `/` und `*` für einen beliebigen restlichen Pfad.

## 4. Erkenne eine Wildcard-Route

- Maskiere das wörtliche Sternchen mit `\*` und schließe es auf beiden Seiten mit `*`-Wildcards ein, damit es überall in `$route` passt.

## 5. Validiere einen Tag in eckigen Klammern

- Maskiere die öffnende und die schließende eckige Klammer als `\[` und `\]`.
- Kombiniere zwischen den Klammern `?` (ein Zeichen) mit `*` (null oder mehr Zeichen), damit mindestens ein Zeichen darin stehen muss.

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
