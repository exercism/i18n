# 说明

你要写的是一个 Web 客户端中负责准备请求的部分。
一个**请求**就是一张表，包含下面这些字段：

- `method`：HTTP 方法，例如 `"GET"`。
- `url`：地址，例如 `"/search"`。
- `headers`：一张表，保存各个请求头的名称及其值。
- `query`：一张表，保存各个查询参数的名称及其值。

你的模块会返回一张表，里面有 `new_request`、`json_request`、`paginate`、`search_request` 和 `login_builder` 这几个函数。
下面的例子会以 `Requests.new_request` 这样的形式调用它们。
模块还会使用 `RequestBuilder` 类，它已经在 `builder.moon` 里为你写好了。

这些任务请用 `with` 块来完成。

## 1. 发起一个请求

实现 `new_request(method, url)`，它返回一个新请求，方法和 URL 使用传入的值，`headers` 和 `query` 两张表都是空的。

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. 准备一个 JSON 请求

实现 `json_request(url, payload)`，它返回一个方法为 `"POST"` 的请求。
这个请求有一个 `body` 字段，用来存放 `payload`。
它有两个请求头：`content-type` 和 `accept`，值都是 `application/json`。

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. 添加分页

实现 `paginate(request, page, per_page)`，它会设置一个已有请求的查询参数 `page` 和 `per_page`。
它修改的是传进来的那个请求，并把它返回。

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. 搜索

实现 `search_request(term, page)`，它用 `RequestBuilder` 类为 URL `/search` 构造一个 `"GET"` 请求。
这个请求有查询参数 `q`（值就是 `term`）和 `page`，还有一个请求头 `accept`，值为 `text/html`。
它返回构造完成的请求，也就是 `build` 方法的结果。

`RequestBuilder` 的 `header` 和 `param` 方法不返回 builder 本身，所以无法链式调用。

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. 登录

实现 `login_builder(user)`，它返回的是 builder 本身，而不是请求。
这个 builder 是一个 `RequestBuilder`，方法为 `"POST"`，URL 为 `/login`，查询参数 `user` 的值就是 `user`。
调用者可以在构建之前继续往里添加内容。

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
