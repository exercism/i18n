# تلميحات

## عام

- عرّف الصنف باستخدام `oo::class create RemoteControlCar { ... }`.
- لكل كائن فضاء أسماء خاص به، لذا فإن استخدام `variable` داخل أجسام `constructor` و`method` يُبقي حالة كل سيارة منفصلة.
- راجع [دليل Tcl لـ `oo::class`][class-man]، و[دليل Tcl لـ `my`][my-man]، و[دليل Tcl لـ `self`][self-man] للاطلاع على التفاصيل الكاملة.

## 1. إنشاء سيارة تحكم عن بُعد جديدة تمامًا

- عرّف `constructor {} { ... }` داخل جسم صنف `RemoteControlCar`؛ فهو يُنفَّذ تلقائيًا عند إنشاء سيارة باستخدام `new` أو `create`.
- يقبل `variable` قيمة أولية اختيارية (`variable name value`)، لذا يمكنك تعريف كل متغير نسخة وتهيئته بأمر واحد داخل المُنشئ.

## 2. عرض المسافة المقطوعة

- لا ترى الطرق تلقائيًا متغيرات النسخة المعرّفة في المُنشئ؛ استخدم `variable` داخل `distanceDisplay` لربط `distance` بنطاق الطريقة.
- بعد الربط، أدرجه في السلسلة النصية المعروضة الموصوفة في التعليمات.

## 3. عرض نسبة شحن البطارية

- اربط `battery` بـ `batteryDisplay` باستخدام `variable`، كما فعلت مع `distance`.
- تعامل مع حالة البطارية الفارغة أولًا بفحص شرطي، وإلا فنسّق النسبة المتبقية (الأقواس المعقوفة مثل `${battery}` تُبقي اسم المتغير منفصلًا بوضوح عن علامة `%` اللاحقة).

## 4. قيادة السيارة

- اربط كلًّا من `battery` و`distance` داخل `method drive {}` باستخدام `variable`.
- احمِ التحديثات بـ `if {$battery > 0}` واستخدم `incr` لتحديث `distance` و`battery`.

## 5. الإبلاغ عن الحالة وهوية الكائن

- داخل الطريقة، يستدعي `my` طريقة أخرى على الكائن الحالي، لذا يمكن لـ `status` إعادة استخدام `distanceDisplay` و`batteryDisplay` ودمج نتائجهما.
- عند استدعائه بدون وسائط، يُرجع `self` اسم أمر الكائن الحالي، ويمكن لـ `carName` إرجاعه مباشرة.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
