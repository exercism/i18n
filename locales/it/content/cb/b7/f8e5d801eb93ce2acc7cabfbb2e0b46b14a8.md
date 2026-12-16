# Istruzioni

Stai scrivendo la parte di un client web che prepara le richieste.
Una **richiesta** è una tabella con questi campi:

- `method`: il metodo HTTP, come `"GET"`.
- `url`: l'indirizzo, come `"/search"`.
- `headers`: una tabella con i nomi degli header e i loro valori.
- `query`: una tabella con i nomi dei parametri di query e i loro valori.

Il modulo restituisce una tabella con le funzioni `new_request`, `json_request`, `paginate`, `search_request` e `login_builder`.
Gli esempi qui sotto le chiamano come `Requests.new_request` e così via.
Usa anche la classe `RequestBuilder`, che è già scritta per te in `builder.moon`.

Usa i blocchi `with` per i task.

## 1. Avvia una richiesta

Implementa `new_request(method, url)`, che restituisce una nuova richiesta con il metodo e l'URL dati, e con le tabelle `headers` e `query` vuote.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Prepara una richiesta JSON

Implementa `json_request(url, payload)`, che restituisce una richiesta per il metodo `"POST"`.
La richiesta ha il campo `body`, che contiene `payload`.
Ha due header, `content-type` e `accept`, entrambi con il valore `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Aggiungi la paginazione

Implementa `paginate(request, page, per_page)`, che imposta i parametri di query `page` e `per_page` di una richiesta esistente.
Modifica la richiesta ricevuta e la restituisce.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Cerca

Implementa `search_request(term, page)`, che usa la classe `RequestBuilder` per creare una richiesta `"GET"` per l'URL `/search`.
Ha i parametri di query `q`, che vale `term`, e `page`, e l'header `accept` con il valore `text/html`.
Restituisce la richiesta finita, cioè il risultato del metodo `build`.

I metodi `header` e `param` di `RequestBuilder` non restituiscono il builder, quindi non si possono concatenare.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Accedi

Implementa `login_builder(user)`, che restituisce il builder stesso, non la richiesta.
È un `RequestBuilder` per il metodo `"POST"` e l'URL `/login`, con il parametro di query `user` impostato a `user`.
Chi chiama può aggiungervi altro prima che venga costruito.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
