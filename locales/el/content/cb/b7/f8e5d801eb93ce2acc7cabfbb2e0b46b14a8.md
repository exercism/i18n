# Οδηγίες

Γράφεις το κομμάτι ενός web client που ετοιμάζει αιτήματα.
Ένα **αίτημα** είναι ένας πίνακας με τα εξής πεδία:

- `method`: η μέθοδος HTTP, όπως `"GET"`.
- `url`: η διεύθυνση, όπως `"/search"`.
- `headers`: ένας πίνακας με ονόματα header και τις τιμές τους.
- `query`: ένας πίνακας με ονόματα παραμέτρων query και τις τιμές τους.

Το module σου επιστρέφει έναν πίνακα με τις συναρτήσεις `new_request`, `json_request`, `paginate`, `search_request` και `login_builder`.
Τα παραδείγματα παρακάτω τις καλούν ως `Requests.new_request` και ούτω καθεξής.
Χρησιμοποιεί επίσης την κλάση `RequestBuilder`, η οποία είναι ήδη γραμμένη για σένα στο `builder.moon`.

Χρησιμοποίησε μπλοκ `with` για τις εργασίες.

## 1. Ξεκίνα ένα αίτημα

Υλοποίησε τη συνάρτηση `new_request(method, url)`, η οποία επιστρέφει ένα νέο αίτημα με τη μέθοδο και το URL που δίνονται, και με κενούς πίνακες `headers` και `query`.

```moonscript
request = Requests.new_request "GET", "/home"
-- {method: "GET", url: "/home", headers: {}, query: {}}
```

## 2. Ετοίμασε ένα αίτημα JSON

Υλοποίησε τη συνάρτηση `json_request(url, payload)`, η οποία επιστρέφει ένα αίτημα με μέθοδο `"POST"`.
Το αίτημα έχει το πεδίο `body`, που περιέχει το `payload`.
Έχει δύο headers: `content-type` και `accept`, που και τα δύο έχουν την τιμή `application/json`.

```moonscript
request = Requests.json_request "/items", '{"name": "pen"}'
request.body                     -- '{"name": "pen"}'
request.headers["content-type"]  -- "application/json"
request.headers.accept           -- "application/json"
```

## 3. Πρόσθεσε σελιδοποίηση

Υλοποίησε τη συνάρτηση `paginate(request, page, per_page)`, η οποία ορίζει τις παραμέτρους query `page` και `per_page` ενός υπάρχοντος αιτήματος.
Αλλάζει το αίτημα που της δόθηκε και το επιστρέφει.

```moonscript
request = Requests.new_request "GET", "/items"
Requests.paginate request, 2, 50

request.query.page      -- 2
request.query.per_page  -- 50
```

## 4. Αναζήτησε

Υλοποίησε τη συνάρτηση `search_request(term, page)`, η οποία χρησιμοποιεί την κλάση `RequestBuilder` για να φτιάξει ένα αίτημα `"GET"` για το URL `/search`.
Έχει τις παραμέτρους query `q`, που είναι το `term`, και `page`, καθώς και το header `accept` με την τιμή `text/html`.
Επιστρέφει το ολοκληρωμένο αίτημα, που είναι το αποτέλεσμα της μεθόδου `build`.

Οι μέθοδοι `header` και `param` του `RequestBuilder` δεν επιστρέφουν τον builder, οπότε δεν μπορούν να αλυσιδωθούν.

```moonscript
request = Requests.search_request "moon", 3
request.url            -- "/search"
request.query.q        -- "moon"
request.query.page     -- 3
request.headers.accept -- "text/html"
```

## 5. Συνδέσου

Υλοποίησε τη συνάρτηση `login_builder(user)`, η οποία επιστρέφει τον ίδιο τον builder, όχι το αίτημα.
Είναι ένας `RequestBuilder` για τη μέθοδο `"POST"` και το URL `/login`, με την παράμετρο query `user` ορισμένη σε `user`.
Αυτός που το καλεί μπορεί να προσθέσει κι άλλα πριν χτιστεί.

```moonscript
builder = Requests.login_builder "ada"
builder\header "x-client", "cli"
request = builder\build!

request.method         -- "POST"
request.query.user     -- "ada"
request.headers["x-client"]  -- "cli"
```
