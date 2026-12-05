# Tests ausführen

Um die Tests auszuführen, führst du den folgenden Befehl im Verzeichnis der Übung aus:

```bash
$ julia runtests.jl
```

Um die Tests mit mehreren Threads auszuführen (notwendig für die Übung Parallele Buchstabenhäufigkeit, optional für andere Übungen), führst du folgenden Befehl aus:

```bash
julia -t auto runtests.jl
```

Die Form `auto` nutzt alle Kerne deines Computers.
