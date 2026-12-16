# 說明

你正在撰寫網路用戶端裡負責準備請求的那一部分。
一個**請求**是一張表格，裡面有這些欄位：

- `method`：HTTP 方法，例如`"GET"`。
- `url`：位址，例如`"/search"`。
- `headers`：一張表格，存放標頭名稱與對應的值。
- `query`：一張表格，存放查詢參數名稱與對應的值。

你的模組會回傳一張表格，裡面有`new_request`、`json_request`、`paginate`、`search_request`和`login_builder`這些函式。
下面的範例會以`Requests.new_request`等方式呼叫它們。
它另外會使用`RequestBuilder`類別，這個類別已經寫在`builder.moon`裡了。

這些任務請使用`with`區塊來完成。

## 1. 開始一個請求

實作`new_request(method, url)`，它會回傳一個新的請求，使用傳入的 HTTP 方法和 URL，而`headers`和`query`都是空的表格。

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. 準備 JSON 請求

實作`json_request(url, payload)`，它會回傳一個方法為`"POST"`的請求。
這個請求有`body`欄位，裡面存放`payload`。
它帶有兩個標頭：`content-type`和`accept`，兩者的值都是`application/json`。

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. 加上分頁

實作`paginate(request, page, per_page)`，它會設定現有請求的查詢參數`page`和`per_page`。
它會直接修改傳入的請求，並把它回傳。

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. 搜尋

實作`search_request(term, page)`，它會使用`RequestBuilder`類別，對網址`/search`發出一個`"GET"`請求。
它帶有查詢參數`q`（值為`term`）和`page`，以及值為`text/html`的標頭`accept`。
它會回傳完成的請求，也就是呼叫`build`方法後的結果。

`RequestBuilder`的`header`和`param`方法不會回傳`RequestBuilder`本身，因此無法串接使用。

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. 登入

實作`login_builder(user)`，它會回傳`RequestBuilder`本身，而不是請求。
這個`RequestBuilder`使用`"POST"`方法和網址`/login`，並把查詢參數`user`設為`user`。
呼叫端可以在建立請求之前，再對它加上更多內容。

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
