# Anleitung

In dieser Übung analysierst du mit regulären Ausdrücken etwas unordentliche Logdateien und bereinigst sie.

Es gibt fünf Aufgaben, die jeweils als Prozedur umgesetzt werden.

## 1. Prüfe, ob eine Logzeile gültig ist

Implementiere die Prozedur `isValidLine`, um zu prüfen, ob eine Logzeile mit einem der folgenden Präfixe beginnt:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Sie nimmt einen String `line` entgegen und gibt `1` zurück, wenn die Zeile gültig ist, sonst `0`.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Teile eine Logzeile an eigenen Trennzeichen auf

Implementiere die Prozedur `splitLogLine`, um eine Logzeile in eine Liste von Teilen aufzuteilen.
Ein Trennzeichen beginnt mit `<`, endet mit `>` und enthält dazwischen null oder mehr Zeichen aus `*`, `=`, `-` und `~`.

Sie nimmt einen String `line` entgegen und gibt eine Liste von Teilstrings zurück.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Zähle Zeilen mit Passwörtern in Anführungszeichen

Implementiere die Prozedur `countQuotedPasswords`, um zu zählen, wie viele Logzeilen das Wort `password` (unabhängig von Groß- und Kleinschreibung) in doppelten Anführungszeichen enthalten.
Innerhalb der Anführungszeichen dürfen vor oder nach `password` weitere Zeichen stehen.

Sie nimmt eine Liste von Strings `lines` entgegen und gibt die Anzahl der passenden Zeilen als Ganzzahl zurück.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Entferne End-of-Line-Markierungen

Implementiere die Prozedur `removeEndOfLineText`, um jedes Vorkommen von `end-of-line` zu entfernen, dem unmittelbar eine oder mehrere Ziffern folgen.

Sie nimmt einen String `line` entgegen und gibt den bereinigten String zurück.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Versehe Zeilen mit Benutzernamen

Implementiere die Prozedur `tagWithUserName`, um Zeilen zu erkennen, in denen ein Benutzer erwähnt wird, und ihnen `[USR] <username> ` voranzustellen.
Eine Benutzererwähnung besteht aus dem Wort `User`, gefolgt von einem oder mehreren Leerzeichen und einem Benutzernamen (ein oder mehrere Zeichen, die keine Leerzeichen sind).

Wenn `line` keine Benutzererwähnung enthält, gib `line` unverändert zurück.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
