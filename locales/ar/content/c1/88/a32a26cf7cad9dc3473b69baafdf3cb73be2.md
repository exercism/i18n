# التعليمات

لدى إيلون مجموعة من السيارات ذات التحكم عن بُعد، وأنت ستصمّم نماذج لها في الكود.
كل سيارة تبدأ ببطارية ممتلئة، وتقطع مسافة ثابتة في كل مرة تضغط فيها الزر، وتستهلك قليلًا من الطاقة أثناء سيرها.

تُرجع وحدتك صنفًا واحدًا هو `RemoteControlCar`.

## 1. ابنِ سيارة

عرّف الصنف `RemoteControlCar`.
تأخذ دالة البناء اسم السيارة.
تحتوي السيارة الجديدة على ما يلي:

- `name`: الاسم المُمرَّر إلى دالة البناء.
- `battery`: القيمة `100`، أي نسبة الطاقة المتبقية.
- `distance`: القيمة `0`، أي عدد الأمتار المقطوعة.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. قُد السيارة

أضف طريقة `drive`.
كل استدعاء يحرّك السيارة `20` مترًا ويستهلك `1` بالمئة من البطارية.

إذا كانت الطاقة المتبقية في البطارية أقل مما تستهلكه قيادة واحدة، فلا تتحرك السيارة ولا تتغير البطارية.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. اقرأ شاشات العرض

أضف طريقة `display_distance` تُرجع `Driven <distance> metres`.

أضف طريقة `display_battery` تُرجع `Battery at <battery>%`، أو `Battery empty` عندما تكون البطارية عند `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. خصّص سيارة

اجعل دالة البناء تقبل وسيطًا ثانيًا اختياريًا: جدولًا يحمل المفتاحين `speed` و`drain`.

- `speed` هو عدد الأمتار التي تقطعها السيارة في كل مرة تقود فيها.
  خزّنه في الحقل `speed`.
  القيمة الافتراضية هي `20`.
- `drain` هو نسبة البطارية التي تستهلكها كل قيادة.
  خزّنه في الحقل `drain`.
  القيمة الافتراضية هي `1`.

يمكن الاستغناء عن أي من المفتاحين، أو عن الجدول بأكمله.
حدّث طريقة `drive` لتستخدم هذه الحقول.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. عُدّ السيارات

تتبّع عدد السيارات التي بُنيت، في خاصية صنف تُسمى `cars_built` تبدأ من `0`.

أعطِ كل سيارة حقلًا اسمه `serial`: أول سيارة تُبنى رقمها التسلسلي `1`، والثانية رقمها `2`، وهكذا.

أضف طريقة `is_newest` تُرجع `true` إذا لم تُبنَ أي سيارة بعد هذه السيارة، و`false` خلاف ذلك.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. احمِ السيارة برمز PIN

أضف طريقة `set_pin` تخزّن رمز PIN للسيارة، وطريقة `unlock` تأخذ تخمينًا وتُرجع `true` إذا طابقه رمز PIN الخاص بالسيارة.
وتُرجع `unlock` القيمة `false` إذا كان التخمين خاطئًا، أو إذا لم يُضبط أي رمز PIN.

يجب أن يكون رمز PIN خاصًا: لا يجوز تخزينه في أي حقل من حقول السيارة أو الصنف.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. أعطِ زر تحكم عن بُعد

أضف طريقة `button` تُرجع دالة.
استدعاء تلك الدالة، دون وسائط، يقود السيارة التي استُدعيت عليها الطريقة.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
