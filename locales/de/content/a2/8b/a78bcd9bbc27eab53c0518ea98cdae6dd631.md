# Anleitung

In dieser Übung verarbeitest du Zeilen aus einer Logdatei.

Jede Logzeile ist ein String in dieser Form:

```text
[<LEVEL>]: <MESSAGE>
```

Es gibt drei Log-Level:

- `INFO`
- `WARNING`
- `ERROR`

Alle Strings in dieser Übung bestehen nur aus ASCII-Zeichen, und als Leerraum kommen darin nur Leerzeichen vor.

Die Datei `log_levels.f90` deklariert bereits alle drei Funktionen, aber jede von ihnen gibt einen leeren String zurück.
Ersetze jeden Platzhalter durch deinen eigenen Code.
Jede Funktion erwartet ein Argument, `line`, also die Logzeile, als `character(len=*)`, und gibt einen String zurück, der genau so lang ist, wie er sein muss.

## 1. Die Nachricht aus einer Logzeile extrahieren

Vervollständige die Funktion `message`, die die Nachricht aus einer Logzeile zurückgibt:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Entferne alle Leerzeichen am Anfang und am Ende der Nachricht:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

Die Nachricht selbst kann einen Doppelpunkt enthalten.

## 2. Das Log-Level aus einer Logzeile ermitteln

Vervollständige die Funktion `log_level`, die das Log-Level aus einer Logzeile zurückgibt, ohne die eckigen Klammern:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Eine Logzeile neu formatieren

Vervollständige die Funktion `reformat`, die die Nachricht zurückgibt, gefolgt von einem Leerzeichen und dem Log-Level in runden Klammern:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
