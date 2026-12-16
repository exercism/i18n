# التعليمات

أنت تكتب الجزء من عميل الويب الذي يُعدّ الطلبات.
**الطلب** جدول يحتوي على هذه الحقول:

- `method`: طريقة HTTP، مثل `"GET"`.
- `url`: العنوان، مثل `"/search"`.
- `headers`: جدول بأسماء الترويسات وقيمها.
- `query`: جدول بأسماء معاملات الاستعلام وقيمها.

تُرجع وحدتك جدولًا يحتوي على الدوال `new_request` و`json_request` و`paginate` و`search_request` و`login_builder`.
تستدعيها الأمثلة أدناه على النحو `Requests.new_request` وما شابه.
وتستخدم أيضًا الصنف `RequestBuilder`، وهو مكتوب لك مسبقًا في `builder.moon`.

استخدم كتل `with` في المهام.

## 1. ابدأ طلبًا

نفّذ `new_request(method, url)`، وهي تُرجع طلبًا جديدًا بالطريقة وعنوان URL المعطيين، وبجدولي `headers` و`query` فارغين.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. جهّز طلب JSON

نفّذ `json_request(url, payload)`، وهي تُرجع طلبًا بطريقة `"POST"`.
يحتوي الطلب على الحقل `body` الذي يحمل `payload`.
وله ترويستان: `content-type` و`accept`، وكلتاهما `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. أضف ترقيم الصفحات

نفّذ `paginate(request, page, per_page)`، وهي تضبط معاملي الاستعلام `page` و`per_page` لطلب موجود.
تُعدّل الطلب المعطى وتُرجعه.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. ابحث

نفّذ `search_request(term, page)`، وهي تستخدم الصنف `RequestBuilder` لإنشاء طلب `"GET"` إلى عنوان URL ‏`/search`.
وله معاملا الاستعلام `q`، وهو `term`، و`page`، والترويسة `accept` بالقيمة `text/html`.
تُرجع الطلب النهائي، وهو ناتج طريقة `build`.

الطريقتان `header` و`param` في `RequestBuilder` لا تُرجعان الباني، لذا لا يمكن تسلسلهما.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. سجّل الدخول

نفّذ `login_builder(user)`، وهي تُرجع الباني نفسه، لا الطلب.
وهو `RequestBuilder` للطريقة `"POST"` وعنوان URL ‏`/login`، مع ضبط معامل الاستعلام `user` على `user`.
يمكن للمستدعي إضافة المزيد إليه قبل بنائه.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
