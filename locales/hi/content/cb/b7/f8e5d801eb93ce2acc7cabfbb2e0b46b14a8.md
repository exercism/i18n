# निर्देश

आप एक वेब क्लाइंट का वह हिस्सा लिख रहे हैं जो रिक्वेस्ट तैयार करता है।
**रिक्वेस्ट** एक टेबल होती है जिसमें ये फील्ड होते हैं:

- `method`: HTTP मेथड, जैसे `"GET"`।
- `url`: पता, जैसे `"/search"`।
- `headers`: हेडर के नाम और उनकी वैल्यू वाली टेबल।
- `query`: क्वेरी पैरामीटर के नाम और उनकी वैल्यू वाली टेबल।

आपका मॉड्यूल एक टेबल लौटाता है जिसमें `new_request`, `json_request`, `paginate`, `search_request` और `login_builder` फंक्शन होते हैं।
नीचे के उदाहरण इन्हें `Requests.new_request` आदि के रूप में कॉल करते हैं।
यह `RequestBuilder` क्लास का भी इस्तेमाल करता है, जो `builder.moon` में आपके लिए पहले से लिखी हुई है।

कामों के लिए `with` ब्लॉक का इस्तेमाल कीजिए।

## 1. रिक्वेस्ट शुरू कीजिए

`new_request(method, url)` लागू कीजिए, जो दिए गए मेथड और URL वाली नई रिक्वेस्ट लौटाता है और जिसमें `headers` और `query` दोनों टेबल खाली होती हैं।

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. JSON रिक्वेस्ट तैयार कीजिए

`json_request(url, payload)` लागू कीजिए, जो मेथड `"POST"` वाली रिक्वेस्ट लौटाता है।
इस रिक्वेस्ट में `body` फील्ड होता है, जिसमें `payload` रखा जाता है।
इसमें दो हेडर होते हैं, `content-type` और `accept`, और दोनों की वैल्यू `application/json` होती है।

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. पेजिंग जोड़िए

`paginate(request, page, per_page)` लागू कीजिए, जो किसी मौजूदा रिक्वेस्ट के क्वेरी पैरामीटर `page` और `per_page` सेट करता है।
यह दी गई रिक्वेस्ट को बदल देता है और वही लौटाता है।

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. खोजिए

`search_request(term, page)` लागू कीजिए, जो `RequestBuilder` क्लास का इस्तेमाल करके URL `/search` के लिए `"GET"` रिक्वेस्ट बनाता है।
इसमें क्वेरी पैरामीटर `q`, जिसकी वैल्यू `term` होती है, और `page` होते हैं, तथा `accept` हेडर की वैल्यू `text/html` होती है।
यह तैयार रिक्वेस्ट लौटाता है, जो `build` मेथड का परिणाम होती है।

`RequestBuilder` के `header` और `param` मेथड बिल्डर नहीं लौटाते, इसलिए इन्हें चेन नहीं किया जा सकता।

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. लॉग इन कीजिए

`login_builder(user)` लागू कीजिए, जो रिक्वेस्ट नहीं, बल्कि खुद बिल्डर लौटाता है।
यह मेथड `"POST"` और URL `/login` वाला `RequestBuilder` है, जिसमें क्वेरी पैरामीटर `user` की वैल्यू `user` सेट होती है।
जो इसे कॉल करता है, वह इसके बनने से पहले इसमें और चीज़ें जोड़ सकता है।

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
