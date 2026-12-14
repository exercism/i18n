# دستورالعمل‌ها

ایلان مجموعه‌ای از خودروهای کنترل از راه دور دارد و قرار است شما آن‌ها را در قالب کد مدل‌سازی کنید.
هر خودرو با باتری پر شروع به کار می‌کند، هر بار که دکمه را فشار می‌دهید مسافت ثابتی را طی می‌کند و در این مسیر کمی از شارژ باتری کم می‌شود.

ماژول شما یک کلاس برمی‌گرداند: `RemoteControlCar`.

## 1. ساختن خودرو

کلاس `RemoteControlCar` را تعریف کنید.
سازنده‌ی آن اسم خودرو را می‌گیرد.
یک خودروی تازه این موارد را دارد:

- `name`: اسمی که به سازنده داده شده است.
- `battery`: `100`، درصد شارژ باقی‌مانده.
- `distance`: `0`، تعداد مترهای طی‌شده.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. راندن خودرو

یک متد `drive` اضافه کنید.
هر فراخوانی خودرو را `20` متر جابه‌جا می‌کند و `1` درصد از باتری را مصرف می‌کند.

اگر شارژ باقی‌مانده‌ی باتری کمتر از مقدار مصرفی یک بار راندن باشد، خودرو حرکت نمی‌کند و باتری تغییری نمی‌کند.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. خواندن نمایشگرها

متد `display_distance` را اضافه کنید که `Driven <distance> metres` را برمی‌گرداند.

متد `display_battery` را اضافه کنید که `Battery at <battery>%` را برمی‌گرداند، یا وقتی باتری روی `0` است `Battery empty` را.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. سفارشی‌سازی خودرو

بگذارید سازنده یک آرگومان دوم اختیاری نیز بگیرد: جدولی با کلیدهای `speed` و `drain`.

- `speed` تعداد متری است که خودرو در هر بار راندن جابه‌جا می‌شود.
  آن را در فیلد `speed` ذخیره کنید.
  مقدار پیش‌فرض `20` است.
- `drain` درصد باتری است که در هر بار راندن مصرف می‌شود.
  آن را در فیلد `drain` ذخیره کنید.
  مقدار پیش‌فرض `1` است.

هر یک از این کلیدها، یا کل جدول، می‌تواند حذف شود.
متد `drive` را به‌روزرسانی کنید تا از این فیلدها استفاده کند.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. شمارش خودروها

تعداد خودروهای ساخته‌شده را در یک ویژگی کلاس به اسم `cars_built` که از `0` شروع می‌شود نگه دارید.

به هر خودرو یک فیلد `serial` بدهید: اولین خودروی ساخته‌شده شماره‌ی `1` را دارد، دومی شماره‌ی `2` و همین‌طور ادامه پیدا می‌کند.

متد `is_newest` را اضافه کنید که اگر هیچ خودرویی بعد از این یکی ساخته نشده باشد `true` را برمی‌گرداند و در غیر این صورت `false` را.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. محافظت از خودرو با PIN

متد `set_pin` را اضافه کنید که یک PIN برای خودرو ذخیره می‌کند، و متد `unlock` را که یک حدس می‌گیرد و اگر با PIN خودرو مطابقت داشته باشد `true` را برمی‌گرداند.
اگر حدس اشتباه باشد، یا اگر هیچ PINی تنظیم نشده باشد، `unlock` مقدار `false` را برمی‌گرداند.

PIN باید خصوصی باشد: نباید در هیچ فیلدی از خودرو یا از کلاس ذخیره شود.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. تحویل دادن یک دکمه‌ی کنترل از راه دور

متد `button` را اضافه کنید که یک تابع برمی‌گرداند.
فراخوانی آن تابع، بدون آرگومان، خودرویی را می‌راند که متد روی آن فراخوانی شده است.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
