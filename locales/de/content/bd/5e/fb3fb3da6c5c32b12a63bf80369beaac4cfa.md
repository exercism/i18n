# Anweisungen

Plötzlich hast du großen Appetit auf Pfannkuchen.
Als moderner, technisch interessierter Mensch beschließt du, ein Bash-Skript zu schreiben, das deine Einkaufsliste ausgibt.

Die vollständige Einkaufsliste ist in einer Datei gespeichert.
Übergib den Dateinamen dem Skript als erstes Kommandozeilenargument.
Der Startcode speichert dieses Argument für dich in der Variable `shopping_list_file`; Variablen werden später behandelt.
Jede Aufgabe ergänzt dasselbe Skript, also behalte die Ausgabe der vorherigen Aufgaben bei.
Gib nichts anderes als die geforderte Ausgabe aus.

Führe das Skript so aus:

```bash
bash shopping.sh shopping-list.txt
```

## 1. Namen der Einkaufsliste ausgeben

Verwende `head`, `awk` oder `sed` (oder ein anderes Tool, mit dem du vertraut bist), um nur die erste Zeile von `"$shopping_list_file"` auszugeben.
Lies den Namen aus der Datei, statt einen fest codierten Namen mit `echo` auszugeben.
Für diese Übung musst du diese Tools nicht im Detail lernen; die Hinweise enthalten passende Befehle.

Mit der mitgelieferten Datei sollte die Ausgabe so aussehen:

```text
Ingredients for pancakes
```

## 2. Zutaten zählen

Bevor du losgehst, bist du neugierig, wie viele Einträge auf dieser Einkaufsliste stehen.
Eine genaue Anzahl an Zutaten brauchst du nicht. Die Gesamtzahl der Zeilen in der Datei ist eine ausreichend gute Näherung.

Verwende `wc`, um die Zeilen in `"$shopping_list_file"` zu zählen.
Gib eine Leerzeile nach dem Namen der Einkaufsliste und vor dieser Anzahl aus.

Mit der mitgelieferten Datei fügt diese Aufgabe nach dieser Leerzeile die folgende Ausgabe hinzu:

```text
21 shopping-list.txt
```

## 3. Ersatz für Buttermilch ausgeben

Im Laden stellst du fest, dass die Buttermilch ausverkauft ist.
Glücklicherweise steht im Abschnitt zu Ersatzprodukten, dass du normale Milch verwenden kannst.

Nach der Zeilenzahl gib eine Leerzeile aus.
Dann verwende `echo`, um den folgenden Satz auszugeben:

```text
The substitution for buttermilk is    regular milk
```

Die vier Leerzeichen zwischen `is` und `regular milk` sind beabsichtigt.
Die Ausgabe muss genau damit übereinstimmen.
