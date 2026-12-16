# Instrucciones

Estás escribiendo la parte de un cliente web que prepara solicitudes.
Una **solicitud** es una tabla con estos campos:

- `method`: el método HTTP, como `"GET"`.
- `url`: la dirección, como `"/search"`.
- `headers`: una tabla de nombres de encabezados y sus valores.
- `query`: una tabla de nombres de parámetros de consulta y sus valores.

Tu módulo devuelve una tabla con las funciones `new_request`, `json_request`, `paginate`, `search_request` y `login_builder`.
Los ejemplos de abajo las llaman como `Requests.new_request` y así sucesivamente.
También usa la clase `RequestBuilder`, que ya viene escrita para ti en `builder.moon`.

Usa bloques `with` para las tareas.

## 1. Iniciar una solicitud

Implementa `new_request(method, url)`, que devuelve una nueva solicitud con el método y la URL dados, y con las tablas `headers` y `query` vacías.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Preparar una solicitud JSON

Implementa `json_request(url, payload)`, que devuelve una solicitud para el método `"POST"`.
La solicitud tiene el campo `body`, que contiene `payload`.
Tiene dos encabezados: `content-type` y `accept`, que son ambos `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Agregar paginación

Implementa `paginate(request, page, per_page)`, que establece los parámetros de consulta `page` y `per_page` de una solicitud existente.
Modifica la solicitud recibida y la devuelve.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Buscar

Implementa `search_request(term, page)`, que usa la clase `RequestBuilder` para hacer una solicitud `"GET"` a la URL `/search`.
Tiene los parámetros de consulta `q`, que es `term`, y `page`, y el encabezado `accept` con el valor `text/html`.
Devuelve la solicitud terminada, que es el resultado del método `build`.

Los métodos `header` y `param` de `RequestBuilder` no devuelven el objeto de construcción, así que no se pueden encadenar.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Iniciar sesión

Implementa `login_builder(user)`, que devuelve el propio objeto de construcción, no la solicitud.
Es un `RequestBuilder` para el método `"POST"` y la URL `/login`, con el parámetro de consulta `user` establecido en `user`.
Quien llama puede agregarle más cosas antes de construir la solicitud.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
