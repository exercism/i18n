# নির্দেশনা

এলনের রিমোট-কন্ট্রোলড গাড়ির একটি সংগ্রহ আছে, আর আপনি সেগুলোকে কোডে মডেল করবেন।
প্রতিটি গাড়ি শুরু হয় পুরো ব্যাটারি নিয়ে, প্রতিবার বোতাম চাপলে একটি নির্দিষ্ট দূরত্ব চলে, আর চলার পথে অল্প অল্প করে পাওয়ার খরচ করে।

আপনার মডিউল একটি ক্লাস রিটার্ন করে, `RemoteControlCar`।

## 1. একটি গাড়ি তৈরি করুন

`RemoteControlCar` ক্লাসটি ডিফাইন করুন।
এর কনস্ট্রাক্টর গাড়ির নাম নেয়।
একটি নতুন গাড়িতে থাকে:

- `name`: কনস্ট্রাক্টরে যে নাম দেওয়া হয়েছে।
- `battery`: `100`, অবশিষ্ট পাওয়ারের শতাংশ।
- `distance`: `0`, যত মিটার চালানো হয়েছে।

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. গাড়িটি চালান

একটি `drive` মেথড যোগ করুন।
প্রতিবার কল করলে গাড়িটি `20` মিটার এগোয় এবং ব্যাটারির `1` শতাংশ খরচ হয়।

একবার ড্রাইভে যে পরিমাণ পাওয়ার লাগে, ব্যাটারিতে যদি তার চেয়ে কম পাওয়ার বাকি থাকে, তাহলে গাড়ি নড়ে না এবং ব্যাটারিও বদলায় না।

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. ডিসপ্লেগুলো পড়ুন

একটি `display_distance` মেথড যোগ করুন, যা `Driven <distance> metres` রিটার্ন করে।

একটি `display_battery` মেথড যোগ করুন, যা `Battery at <battery>%` রিটার্ন করে, আর ব্যাটারি `0`-তে থাকলে `Battery empty` রিটার্ন করে।

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. একটি গাড়ি কাস্টমাইজ করুন

কনস্ট্রাক্টরকে একটি ঐচ্ছিক দ্বিতীয় আর্গুমেন্ট নেওয়ার সুযোগ দিন: `speed` ও `drain` কী (key) সহ একটি টেবিল।

- `speed` হলো প্রতিবার ড্রাইভে গাড়িটি যত মিটার এগোয় তার সংখ্যা।
  এটি `speed` ফিল্ডে রাখুন।
  ডিফল্ট `20`।
- `drain` হলো প্রতিবার ড্রাইভে ব্যাটারির যে শতাংশ খরচ হয়।
  এটি `drain` ফিল্ডে রাখুন।
  ডিফল্ট `1`।

যেকোনো একটি কী (key), বা পুরো টেবিলটাই বাদ দেওয়া যেতে পারে।
এই ফিল্ডগুলো ব্যবহার করতে `drive` হালনাগাদ করুন।

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. গাড়িগুলো গুনুন

কতগুলো গাড়ি তৈরি হয়েছে তার হিসাব রাখুন `cars_built` নামের একটি ক্লাস প্রপার্টিতে, যা `0` থেকে শুরু হয়।

প্রতিটি গাড়িকে একটি `serial` ফিল্ড দিন: প্রথম তৈরি গাড়ির সিরিয়াল `1`, দ্বিতীয়টির সিরিয়াল `2`, এভাবেই চলবে।

একটি `is_newest` মেথড যোগ করুন, যা এই গাড়ির পরে আর কোনো গাড়ি তৈরি না হলে `true` এবং অন্যথায় `false` রিটার্ন করে।

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. পিন দিয়ে গাড়িটি সুরক্ষিত করুন

একটি `set_pin` মেথড যোগ করুন, যা গাড়ির জন্য একটি পিন সংরক্ষণ করে, আর একটি `unlock` মেথড যোগ করুন, যা একটি অনুমান নেয় এবং তা গাড়ির পিনের সাথে মিললে `true` রিটার্ন করে।
অনুমানটি ভুল হলে, বা কোনো পিন সেট করা না থাকলে `unlock` `false` রিটার্ন করে।

পিনটি প্রাইভেট হতে হবে: গাড়ির বা ক্লাসের কোনো ফিল্ডে এটি সংরক্ষণ করা যাবে না।

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. একটি রিমোট বোতাম দিন

একটি `button` মেথড যোগ করুন, যা একটি ফাংশন রিটার্ন করে।
কোনো আর্গুমেন্ট ছাড়া সেই ফাংশনটি কল করলে যে গাড়ির উপর মেথডটি কল করা হয়েছিল সেটিই চালিত হয়।

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
