# নির্দেশনা

আপনি একটি ওয়েব ক্লায়েন্টের সেই অংশটি লিখছেন যা রিকোয়েস্ট তৈরি করে।
একটি **রিকোয়েস্ট** হলো এমন একটি টেবিল, যার এই ফিল্ডগুলো থাকে:

- `method`: HTTP মেথড, যেমন `"GET"`.
- `url`: ঠিকানা, যেমন `"/search"`.
- `headers`: হেডারের নাম ও তাদের মানের একটি টেবিল।
- `query`: কোয়েরি প্যারামিটারের নাম ও তাদের মানের একটি টেবিল।

আপনার মডিউলটি একটি টেবিল রিটার্ন করে, যাতে `new_request`, `json_request`, `paginate`, `search_request` এবং `login_builder` ফাংশনগুলো থাকে।
নিচের উদাহরণগুলোতে এগুলোকে `Requests.new_request` ইত্যাদি হিসেবে কল করা হয়েছে।
এটি `RequestBuilder` ক্লাসটিও ব্যবহার করে, যা `builder.moon` ফাইলে আপনার জন্য আগেই লেখা রয়েছে।

কাজগুলো `with` ব্লক দিয়ে করুন।

## 1. একটি রিকোয়েস্ট শুরু করুন

`new_request(method, url)` ইমপ্লিমেন্ট করুন, যা প্রদত্ত মেথড ও URL নিয়ে একটি নতুন রিকোয়েস্ট রিটার্ন করে, আর তার `headers` ও `query` টেবিল দুটি খালি থাকে।

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. একটি JSON রিকোয়েস্ট প্রস্তুত করুন

`json_request(url, payload)` ইমপ্লিমেন্ট করুন, যা `"POST"` মেথডের জন্য একটি রিকোয়েস্ট রিটার্ন করে।
রিকোয়েস্টটিতে `body` ফিল্ড থাকে, যেখানে `payload` রাখা হয়।
এতে দুটি হেডার থাকে: `content-type` ও `accept`, দুটিরই মান `application/json`।

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. পেজিং যোগ করুন

`paginate(request, page, per_page)` ইমপ্লিমেন্ট করুন, যা একটি বিদ্যমান রিকোয়েস্টের `page` ও `per_page` কোয়েরি প্যারামিটার সেট করে।
এটি যে রিকোয়েস্টটি দেওয়া হয়েছে সেটিই পরিবর্তন করে এবং সেটিই রিটার্ন করে।

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. সার্চ করুন

`search_request(term, page)` ইমপ্লিমেন্ট করুন, যা `RequestBuilder` ক্লাস ব্যবহার করে `/search` URL-এর জন্য একটি `"GET"` রিকোয়েস্ট তৈরি করে।
এতে `q` ও `page` কোয়েরি প্যারামিটার থাকে, যেখানে `q` হলো `term`, আর `accept` হেডারের মান `text/html`।
এটি সম্পূর্ণ হওয়া রিকোয়েস্টটি রিটার্ন করে, যা `build` মেথডের ফলাফল।

`RequestBuilder`-এর `header` ও `param` মেথড বিল্ডারটি রিটার্ন করে না, তাই এগুলো চেইন করা যায় না।

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. লগ ইন করুন

`login_builder(user)` ইমপ্লিমেন্ট করুন, যা রিকোয়েস্ট নয়, বিল্ডারটিকেই রিটার্ন করে।
এটি `"POST"` মেথড ও `/login` URL-এর জন্য একটি `RequestBuilder`, যার `user` কোয়েরি প্যারামিটারের মান `user`।
বিল্ড হওয়ার আগে কলার এতে আরও কিছু যোগ করতে পারে।

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
