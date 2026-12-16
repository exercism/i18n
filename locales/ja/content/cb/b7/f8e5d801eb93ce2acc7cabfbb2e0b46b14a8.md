# 説明

ここでは、リクエストを準備するウェブクライアントの一部分を書きます。
**リクエスト**とは、次のフィールドを持つテーブルです。

- `method`: HTTPメソッド（`"GET"`など）。
- `url`: アドレス（`"/search"`など）。
- `headers`: ヘッダー名とその値をまとめたテーブル。
- `query`: クエリパラメーター名とその値をまとめたテーブル。

作成するモジュールは、関数`new_request`、`json_request`、`paginate`、`search_request`、`login_builder`を持つテーブルを返します。
以下の例では、これらを`Requests.new_request`のように呼び出します。
また、クラス`RequestBuilder`も使います。これは`builder.moon`にすでに書かれています。

各タスクでは`with`ブロックを使ってください。

## 1. リクエストを開始する

`new_request(method, url)`を実装してください。与えられたメソッドとURLを持ち、`headers`と`query`のテーブルが空の、新しいリクエストを返します。

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. JSONリクエストを準備する

`json_request(url, payload)`を実装してください。メソッド`"POST"`のリクエストを返します。
このリクエストにはフィールド`body`があり、ここに`payload`が入ります。
ヘッダーは`content-type`と`accept`の2つで、どちらも`application/json`です。

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. ページングを追加する

`paginate(request, page, per_page)`を実装してください。既存のリクエストのクエリパラメーター`page`と`per_page`を設定します。
渡されたリクエストをそのまま変更し、それを返します。

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. 検索する

`search_request(term, page)`を実装してください。クラス`RequestBuilder`を使って、URL`/search`に対する`"GET"`リクエストを作ります。
クエリパラメーターは`q`（`term`の値）と`page`で、ヘッダー`accept`の値は`text/html`です。
完成したリクエスト、つまり`build`メソッドの結果を返します。

`RequestBuilder`のメソッド`header`と`param`はビルダーを返さないため、チェーンできません。

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. ログインする

`login_builder(user)`を実装してください。リクエストではなく、ビルダー自体を返します。
メソッド`"POST"`、URL`/login`の`RequestBuilder`で、クエリパラメーター`user`に`user`を設定したものです。
呼び出し側は、ビルドする前にさらに設定を追加できます。

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
