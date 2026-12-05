# Esecuzione dei test

Per eseguire i test, esegui questo comando dalla directory dell'esercizio:

```bash
$ julia runtests.jl
```

Per eseguire i test su più thread (necessario per Parallel Letter Frequency, opzionale per gli altri esercizi), esegui:

```bash
julia -t auto runtests.jl
```

La forma `auto` userà tutti i core del tuo computer.
