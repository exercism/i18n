# Instruções

Estás a escrever a parte de um cliente web que prepara pedidos.
Um **pedido** é uma tabela com estes campos:

- `method`: o método HTTP, como `"GET"`.
- `url`: o endereço, como `"/search"`.
- `headers`: uma tabela com os nomes dos cabeçalhos e os respetivos valores.
- `query`: uma tabela com os nomes dos parâmetros de consulta e os respetivos valores.

O teu módulo devolve uma tabela com as funções `new_request`, `json_request`, `paginate`, `search_request` e `login_builder`.
Os exemplos abaixo chamam-nas como `Requests.new_request` e assim por diante.
Também usa a classe `RequestBuilder`, que já está escrita para ti em `builder.moon`.

Usa blocos `with` para as tarefas.

## 1. Iniciar um pedido

Implementa `new_request(method, url)`, que devolve um novo pedido com o método e a URL indicados, e com as tabelas `headers` e `query` vazias.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Preparar um pedido JSON

Implementa `json_request(url, payload)`, que devolve um pedido para o método `"POST"`.
O pedido tem o campo `body`, que contém `payload`.
Tem dois cabeçalhos: `content-type` e `accept`, ambos com o valor `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Adicionar paginação

Implementa `paginate(request, page, per_page)`, que define os parâmetros de consulta `page` e `per_page` de um pedido existente.
Altera o pedido recebido e devolve-o.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Pesquisar

Implementa `search_request(term, page)`, que usa a classe `RequestBuilder` para fazer um pedido `"GET"` para a URL `/search`.
Tem os parâmetros de consulta `q`, que é `term`, e `page`, e o cabeçalho `accept` com o valor `text/html`.
Devolve o pedido finalizado, que é o resultado do método `build`.

Os métodos `header` e `param` de `RequestBuilder` não devolvem o builder, por isso não podem ser encadeados.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Iniciar sessão

Implementa `login_builder(user)`, que devolve o próprio builder, não o pedido.
É um `RequestBuilder` para o método `"POST"` e a URL `/login`, com o parâmetro de consulta `user` definido como `user`.
Quem chama pode acrescentar-lhe mais coisas antes de ser construído.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
