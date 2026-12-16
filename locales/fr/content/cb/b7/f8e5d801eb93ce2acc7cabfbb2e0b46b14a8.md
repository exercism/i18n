# Instructions

Tu écris la partie d'un client web qui prépare les requêtes.
Une **requête** est une table avec les champs suivants :

- `method` : la méthode HTTP, par exemple `"GET"`.
- `url` : l'adresse, par exemple `"/search"`.
- `headers` : une table des noms d'en-têtes et de leurs valeurs.
- `query` : une table des noms de paramètres de requête et de leurs valeurs.

Ton module renvoie une table avec les fonctions `new_request`, `json_request`, `paginate`, `search_request` et `login_builder`.
Les exemples ci-dessous les appellent sous la forme `Requests.new_request`, etc.
Il utilise aussi la classe `RequestBuilder`, déjà écrite pour toi dans `builder.moon`.

Utilise des blocs `with` pour les tâches.

## 1. Démarre une requête

Implémente `new_request(method, url)`, qui renvoie une nouvelle requête avec la méthode et l'URL données, et avec des tables `headers` et `query` vides.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Prépare une requête JSON

Implémente `json_request(url, payload)`, qui renvoie une requête pour la méthode `"POST"`.
La requête possède le champ `body`, qui contient `payload`.
Elle possède deux en-têtes : `content-type` et `accept`, qui valent tous les deux `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Ajoute la pagination

Implémente `paginate(request, page, per_page)`, qui définit les paramètres de requête `page` et `per_page` d'une requête existante.
Elle modifie la requête donnée et la renvoie.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Recherche

Implémente `search_request(term, page)`, qui utilise la classe `RequestBuilder` pour créer une requête `"GET"` vers l'URL `/search`.
Elle possède les paramètres de requête `q`, qui vaut `term`, et `page`, ainsi que l'en-tête `accept` avec la valeur `text/html`.
Elle renvoie la requête finalisée, qui est le résultat de la méthode `build`.

Les méthodes `header` et `param` de `RequestBuilder` ne renvoient pas le _builder_, on ne peut donc pas les enchaîner.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Connecte-toi

Implémente `login_builder(user)`, qui renvoie le _builder_ lui-même, pas la requête.
C'est un `RequestBuilder` pour la méthode `"POST"` et l'URL `/login`, avec le paramètre de requête `user` défini à `user`.
L'appelant peut y ajouter d'autres éléments avant de le construire.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
