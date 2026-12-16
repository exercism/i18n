# دستورالعمل

شما بخشی از یک کلاینت وب را می‌نویسید که درخواست‌ها را آماده می‌کند.
یک **درخواست** جدولی است که این فیلدها را دارد:

- `method`: روش HTTP، مانند `"GET"`.
- `url`: نشانی، مانند `"/search"`.
- `headers`: جدولی از اسم هدرها و مقدارشان.
- `query`: جدولی از اسم پارامترهای کوئری و مقدارشان.

ماژول شما جدولی برمی‌گرداند که شامل توابع `new_request`، `json_request`، `paginate`، `search_request` و `login_builder` است.
مثال‌های زیر آن‌ها را به شکل `Requests.new_request` و مانند آن فراخوانی می‌کنند.
این ماژول همچنین از کلاس `RequestBuilder` استفاده می‌کند که از قبل در `builder.moon` برایتان نوشته شده است.

برای انجام کارها از بلوک‌های `with` استفاده کنید.

## 1. شروع یک درخواست

تابع `new_request(method, url)` را پیاده‌سازی کنید؛ این تابع درخواست تازه‌ای با روش و URL داده‌شده برمی‌گرداند و جدول‌های `headers` و `query` آن خالی‌اند.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. آماده‌سازی یک درخواست JSON

تابع `json_request(url, payload)` را پیاده‌سازی کنید که درخواستی با روش `"POST"` برمی‌گرداند.
این درخواست فیلد `body` را دارد که `payload` را در خود نگه می‌دارد.
دو هدر دارد: `content-type` و `accept` که هر دو `application/json` هستند.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. افزودن صفحه‌بندی

تابع `paginate(request, page, per_page)` را پیاده‌سازی کنید که پارامترهای کوئری `page` و `per_page` یک درخواست موجود را تنظیم می‌کند.
این تابع درخواست داده‌شده را تغییر می‌دهد و همان را برمی‌گرداند.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. جست‌وجو

تابع `search_request(term, page)` را پیاده‌سازی کنید که با استفاده از کلاس `RequestBuilder` یک درخواست `"GET"` برای URL ‏`/search` می‌سازد.
این درخواست پارامترهای کوئری `q`، که همان `term` است، و `page` را دارد و هدر `accept` آن مقدار `text/html` را دارد.
درخواست نهایی را برمی‌گرداند که همان نتیجه‌ی متد `build` است.

متدهای `header` و `param` در `RequestBuilder` خودِ سازنده را برنمی‌گردانند، بنابراین نمی‌توان آن‌ها را زنجیره‌ای فراخوانی کرد.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. ورود

تابع `login_builder(user)` را پیاده‌سازی کنید که خودِ سازنده را برمی‌گرداند، نه درخواست را.
این سازنده یک `RequestBuilder` برای روش `"POST"` و URL ‏`/login` است که پارامتر کوئری `user` آن روی `user` تنظیم شده است.
فراخواننده می‌تواند پیش از ساخته‌شدن، موارد بیشتری به آن اضافه کند.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
