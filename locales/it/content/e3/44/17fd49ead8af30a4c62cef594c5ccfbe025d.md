# Istruzioni

Gestisci il tavolo degli oggetti di scena per la recita scolastica.
Gli oggetti di scena sono una mappa che associa il nome di un oggetto al numero di esemplari che ne abbiamo.

Prima che si alzi il sipario, il cast viene a chiedere se un oggetto può essere preso.
Controlli il tavolo e glielo dici: non consegni ancora nulla.
Nessuno di questi compiti modifica la mappa.

Tutti e tre i compiti vanno nella classe `MISSING_PROPS`.

## 1. Quanti ne abbiamo?

Restituisci quanti esemplari di un oggetto ci sono.
Se l'oggetto non è affatto sul tavolo, solleva la stringa `"Unknown prop: "` seguita dal suo nome.

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

Nota la differenza tra un oggetto di cui ne restano zero e un oggetto che non esiste affatto.
Un oggetto elencato con zero esemplari è un oggetto noto: è semplicemente esaurito.

## 2. Se ne può prendere uno?

Restituisci quanti ne resterebbero se ne venisse preso uno.
Non modificare la mappa: è solo un controllo.
Se l'oggetto è elencato ma non ce ne sono, solleva `"Out of "` seguito dal suo nome.

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

Un oggetto che non è affatto sul tavolo deve comunque sollevare `"Unknown prop: ..."`, e non dovresti ritrovarti a scrivere quel messaggio due volte.

## 3. Fai rapporto

Restituisci un messaggio invece di sollevare, qualunque cosa accada.
Questa è la risposta che viene riletta al membro del cast e, come nel compito 2, lascia invariata la mappa.

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

Quando se ne può prendere uno, il messaggio è `"Took "`, il nome, `", "`, quanti ne resterebbero e `" left"`.
Quando non è possibile, il messaggio è esattamente quello che è stato sollevato.
