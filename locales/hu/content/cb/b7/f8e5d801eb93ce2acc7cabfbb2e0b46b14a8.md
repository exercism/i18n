# Utasítások

Egy webes kliens azon részét írod meg, amely előkészíti a kéréseket.
A **kérés** egy táblázat, amelynek a következő mezői vannak:

- `method`: a HTTP-módszer, például `"GET"`.
- `url`: a cím, például `"/search"`.
- `headers`: fejlécnevek és értékeik táblázata.
- `query`: a lekérdezési paraméterek neveinek és értékeinek táblázata.

A modulod egy táblázatot ad vissza a következő függvényekkel: `new_request`, `json_request`, `paginate`, `search_request` és `login_builder`.
Az alábbi példák `Requests.new_request` formában hívják meg őket, és így tovább.
Emellett a `RequestBuilder` osztályt is használja, amelyet már megírtunk neked a `builder.moon` fájlban.

A részfeladatok megoldásához `with` blokkokat használj.

## 1. Indíts egy kérést

Valósítsd meg a `new_request(method, url)` függvényt, amely egy új kérést ad vissza a megadott metódussal és URL-lel, üres `headers` és `query` táblázattal.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Készíts elő egy JSON-kérést

Valósítsd meg a `json_request(url, payload)` függvényt, amely `"POST"` metódusú kérést ad vissza.
A kérésnek van egy `body` mezője, amely a `payload` értéket tartalmazza.
Két fejléce van: `content-type` és `accept`, mindkettő értéke `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Adj hozzá lapozást

Valósítsd meg a `paginate(request, page, per_page)` függvényt, amely egy meglévő kérés `page` és `per_page` lekérdezési paraméterét állítja be.
A kapott kérést módosítja, és azt adja vissza.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Keress

Valósítsd meg a `search_request(term, page)` függvényt, amely a `RequestBuilder` osztályt használva `"GET"` kérést készít a `/search` URL-hez.
Rendelkezik a `q` lekérdezési paraméterrel, amelynek értéke `term`, a `page` paraméterrel, valamint az `accept` fejléccel, amelynek értéke `text/html`.
A kész kérést adja vissza, ami a `build` metódus eredménye.

A `RequestBuilder` `header` és `param` metódusa nem a buildert adja vissza, ezért nem lehet őket láncolni.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Jelentkezz be

Valósítsd meg a `login_builder(user)` függvényt, amely magát a buildert adja vissza, nem a kérést.
Ez egy `RequestBuilder` a `"POST"` metódushoz és a `/login` URL-hez, amelynek `user` lekérdezési paramétere `user` értékre van állítva.
A hívó a felépítés előtt még további dolgokat adhat hozzá.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
