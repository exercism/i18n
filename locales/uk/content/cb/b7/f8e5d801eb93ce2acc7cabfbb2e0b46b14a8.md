# Вказівки

Ми пишемо частину вебклієнта, яка готує запити.
**Запит** - це таблиця з такими полями:

- `method`: метод HTTP, наприклад `"GET"`.
- `url`: адреса, наприклад `"/search"`.
- `headers`: таблиця назв заголовків та їхніх значень.
- `query`: таблиця назв параметрів запиту та їхніх значень.

Наш модуль повертає таблицю з функціями `new_request`, `json_request`, `paginate`, `search_request` і `login_builder`.
У прикладах нижче вони викликаються як `Requests.new_request` тощо.
Модуль також використовує клас `RequestBuilder`, який уже написано за нас у `builder.moon`.

У завданнях використовуймо блоки `with`.

## 1. Почати запит

Реалізуймо `new_request(method, url)`: вона повертає новий запит із заданими методом і URL та з порожніми таблицями `headers` і `query`.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Підготувати JSON-запит

Реалізуймо `json_request(url, payload)`: вона повертає запит із методом `"POST"`.
Запит має поле `body`, у якому зберігається `payload`.
Він має два заголовки, `content-type` і `accept`, і обидва мають значення `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Додати розбиття на сторінки

Реалізуймо `paginate(request, page, per_page)`: вона задає параметри запиту `page` і `per_page` в наявного запиту.
Вона змінює переданий їй запит і повертає його.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Пошук

Реалізуймо `search_request(term, page)`: вона за допомогою класу `RequestBuilder` створює запит `"GET"` на адресу `/search`.
Він має параметри запиту `q`, що дорівнює `term`, і `page`, а також заголовок `accept` зі значенням `text/html`.
Вона повертає готовий запит, тобто результат методу `build`.

Методи `header` і `param` класу `RequestBuilder` не повертають сам білдер, тому їх не можна обʼєднувати в ланцюжок.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Увійти

Реалізуймо `login_builder(user)`: вона повертає сам білдер, а не запит.
Це `RequestBuilder` для методу `"POST"` і адреси `/login` з параметром запиту `user`, що дорівнює `user`.
Той, хто викликає, може додати до нього більше перед побудовою.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
