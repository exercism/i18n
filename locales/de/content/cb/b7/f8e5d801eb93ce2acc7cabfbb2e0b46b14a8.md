# Anweisungen

Du schreibst den Teil eines Web-Clients, der Anfragen vorbereitet.
Eine **Anfrage** ist eine Tabelle mit diesen Feldern:

- `method`: die HTTP-Methode, zum Beispiel `"GET"`.
- `url`: die Adresse, zum Beispiel `"/search"`.
- `headers`: eine Tabelle mit Header-Namen und ihren Werten.
- `query`: eine Tabelle mit den Namen von Query-Parametern und ihren Werten.

Dein Modul gibt eine Tabelle mit den Funktionen `new_request`, `json_request`, `paginate`, `search_request` und `login_builder` zurück.
Die folgenden Beispiele rufen sie als `Requests.new_request` und so weiter auf.
Außerdem nutzt es die Klasse `RequestBuilder`, die in `builder.moon` bereits für dich geschrieben ist.

Verwende für die Aufgaben `with`-Blöcke.

## 1. Eine Anfrage starten

Implementiere `new_request(method, url)`, die eine neue Anfrage mit der übergebenen Methode und URL sowie leeren Tabellen für `headers` und `query` zurückgibt.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Eine JSON-Anfrage vorbereiten

Implementiere `json_request(url, payload)`, die eine Anfrage für die Methode `"POST"` zurückgibt.
Die Anfrage hat das Feld `body`, das `payload` enthält.
Sie hat zwei Header: `content-type` und `accept`, beide mit dem Wert `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Paginierung hinzufügen

Implementiere `paginate(request, page, per_page)`, die die Query-Parameter `page` und `per_page` einer bestehenden Anfrage setzt.
Sie verändert die übergebene Anfrage und gibt sie zurück.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Suchen

Implementiere `search_request(term, page)`, die die Klasse `RequestBuilder` nutzt, um eine `"GET"`-Anfrage für die URL `/search` zu erstellen.
Sie hat die Query-Parameter `q` mit dem Wert `term` und `page` sowie den Header `accept` mit dem Wert `text/html`.
Sie gibt die fertige Anfrage zurück, also das Ergebnis der Methode `build`.

Die Methoden `header` und `param` von `RequestBuilder` geben den Builder nicht zurück, deshalb lassen sie sich nicht verketten.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Einloggen

Implementiere `login_builder(user)`, die den Builder selbst zurückgibt und nicht die Anfrage.
Er ist ein `RequestBuilder` für die Methode `"POST"` und die URL `/login`, wobei der Query-Parameter `user` auf `user` gesetzt ist.
Die aufrufende Stelle kann noch mehr hinzufügen, bevor der Builder gebaut wird.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
