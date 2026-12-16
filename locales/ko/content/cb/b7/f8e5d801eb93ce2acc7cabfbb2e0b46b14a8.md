# 지시사항

요청을 준비하는 웹 클라이언트의 일부분을 작성하고 있어요.
**요청**은 다음 필드를 가진 테이블이에요.

- `method`: HTTP 메서드예요. `"GET"` 같은 값이 들어가요.
- `url`: 주소예요. `"/search"` 같은 값이 들어가요.
- `headers`: 헤더 이름과 그 값을 담은 테이블이에요.
- `query`: 쿼리 매개변수 이름과 그 값을 담은 테이블이에요.

여러분의 모듈은 `new_request`, `json_request`, `paginate`, `search_request`, `login_builder` 함수를 담은 테이블을 반환해요.
아래 예제에서는 이 함수들을 `Requests.new_request`처럼 호출해요.
모듈은 `builder.moon`에 이미 작성되어 있는 `RequestBuilder` 클래스도 사용해요.

과제를 풀 때는 `with` 블록을 사용해요.

## 1. 요청 시작하기

`new_request(method, url)`를 구현해요. 이 함수는 주어진 메서드와 URL을 가지고, `headers`와 `query` 테이블이 비어 있는 새 요청을 반환해요.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. JSON 요청 준비하기

`json_request(url, payload)`를 구현해요. 이 함수는 `"POST"` 메서드에 대한 요청을 반환해요.
요청에는 `payload`를 담는 `body` 필드가 있어요.
헤더는 `content-type`과 `accept` 두 개이고, 둘 다 `application/json`이에요.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. 페이지 나누기 추가하기

`paginate(request, page, per_page)`를 구현해요. 이 함수는 기존 요청의 쿼리 매개변수 `page`와 `per_page`를 설정해요.
주어진 요청을 변경하고, 그 요청을 반환해요.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. 검색하기

`search_request(term, page)`를 구현해요. 이 함수는 `RequestBuilder` 클래스를 사용해서 URL `/search`에 대한 `"GET"` 요청을 만들어요.
쿼리 매개변수로는 `term` 값을 가지는 `q`와 `page`가 있고, `accept` 헤더의 값은 `text/html`이에요.
완성된 요청을 반환하는데, 이 요청은 `build` 메서드의 결과예요.

`RequestBuilder`의 `header`와 `param` 메서드는 빌더를 반환하지 않아서 체이닝할 수 없어요.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. 로그인하기

`login_builder(user)`를 구현해요. 이 함수는 요청이 아니라 빌더 자체를 반환해요.
`"POST"` 메서드와 `/login` URL에 대한 `RequestBuilder`이고, 쿼리 매개변수 `user`가 `user`로 설정되어 있어요.
호출하는 쪽에서 빌드하기 전에 얼마든지 더 추가할 수 있어요.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
