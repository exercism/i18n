# Instruções

Você está escrevendo a parte de um cliente web que prepara requisições.
Uma **requisição** é uma tabela com estes campos:

- `method`: o método HTTP, como `"GET"`.
- `url`: o endereço, como `"/search"`.
- `headers`: uma tabela com nomes de cabeçalho e seus valores.
- `query`: uma tabela com nomes de parâmetros de consulta e seus valores.

Seu módulo retorna uma tabela com as funções `new_request`, `json_request`, `paginate`, `search_request` e `login_builder`.
Os exemplos abaixo as chamam como `Requests.new_request` e assim por diante.
Ele também usa a classe `RequestBuilder`, que já está escrita para você em `builder.moon`.

Use blocos `with` para as tarefas.

## 1. Inicie uma requisição

Implemente `new_request(method, url)`, que retorna uma nova requisição com o método e a URL informados, e com as tabelas `headers` e `query` vazias.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Prepare uma requisição JSON

Implemente `json_request(url, payload)`, que retorna uma requisição com o método `"POST"`.
A requisição tem o campo `body`, que guarda o `payload`.
Ela tem dois cabeçalhos, `content-type` e `accept`, ambos com o valor `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Adicione a paginação

Implemente `paginate(request, page, per_page)`, que define os parâmetros de consulta `page` e `per_page` de uma requisição existente.
Ela altera a requisição recebida e a retorna.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Pesquise

Implemente `search_request(term, page)`, que usa a classe `RequestBuilder` para fazer uma requisição `"GET"` para a URL `/search`.
Ela tem os parâmetros de consulta `q`, que é `term`, e `page`, e o cabeçalho `accept` com o valor `text/html`.
Ela retorna a requisição finalizada, que é o resultado do método `build`.

Os métodos `header` e `param` de `RequestBuilder` não retornam o builder, então não dá para encadeá-los.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Faça login

Implemente `login_builder(user)`, que retorna o próprio builder, e não a requisição.
É um `RequestBuilder` para o método `"POST"` e a URL `/login`, com o parâmetro de consulta `user` definido como `user`.
Quem chama pode acrescentar mais coisas antes de ele ser construído.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
