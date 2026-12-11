# مقدمة

## معالجة الأخطاء

في Tcl، الأخطاء ليست كائنات استثناء خاصة، بل هي **رموز إرجاع** تصاحبها رسالة خطأ وبيانات وصفية.
إلى جانب نتيجتها الطبيعية (القيمة التي ينتجها `return` أو الأمر الأخير)، يُنتج كل أمر أيضًا رمز حالة داخليًا من نوع عدد صحيح: `0` (`ok`) عند الاكتمال الطبيعي، و`1` (`error`) عند حدوث خطأ.
عادةً لا ترى إلا قيمة النتيجة، لأن Tcl يتعامل مع `0` (`ok`) بصمت.
أما عندما يُنتج أمر ما رمز خطأ (`1`)، فإن Tcl يوقف التنفيذ الطبيعي ويفكّ مكدّس الاستدعاء حتى يعترضه معالج `try` أو `catch` أو ينتهي السكربت.

### إثارة الأخطاء (`error` و`throw` و`return -code error`)

يوفر Tcl ثلاث طرق رئيسية للإشارة إلى خطأ:

- `error message` يثير خطأً عامًا بالرسالة المعطاة.
- `throw typeWords message` يثير خطأً برمز خطأ منظّم (كلمات يفصل بينها فراغ داخل الأقواس المعقوفة، مثل `{INPUT INVALID_PORT}`) و`message` مقروءة للبشر.
- `return -code error -errorcode typeWords message` يُرجع خطأً مباشرة من إجراء مع بيانات وصفية اختيارية.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

استخدم `throw` (أو `return -code error -errorcode ...`) كلما احتاج المستدعون إلى التمييز بين فئات أخطاء محددة برمجيًا.

### معالجة منظّمة باستخدام `try`

يقيّم الأمر `try` جسمًا من الكود ثم يوزّع التنفيذ على جمل `trap` و`on` و`finally`:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` يطابق الأخطاء التي يبدأ رمزها `-errorcode` بالنمط `pattern` (مثلًا، `trap {INPUT}` يطابق `{INPUT INVALID_PORT}`).
  تُفحص الجمل بالترتيب، لذا ضع الأنماط الأكثر تحديدًا قبل الأنماط العامة.
- `on code {msgVar}` يطابق حسب رمز الإرجاع (`ok` أو `error` أو `return` أو `break` أو `continue` أو عدد صحيح).
  و`on error` يلتقط أي خطأ بغض النظر عن `-errorcode` الخاص به.
- `finally body` يعمل دائمًا بعد انتهاء `try` (وأي معالج مطابق)، سواء نجح أو أثار خطأً.

يمكن أن تكون قائمة المتغيرات `{msgVar}` هي `{}` إن لم تكن بحاجة إلى الرسالة، أو `{msgVar optsVar}` لالتقاط قاموس خيارات أيضًا (تُناقش القواميس في موضع آخر من مسار التعلم).

### كتم سريع باستخدام `catch`

في الفحوصات البسيطة، يقيّم `catch` سكربتًا ويُرجع رمز الإرجاع الرقمي الخاص به (`0` مقابل `ok`، و`1` مقابل `error`).
كما يخزّن نتيجة السكربت (أو رسالة الخطأ) في متغير اختياري:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

عند الحاجة إلى معالجة أخطاء متعددة الفروع أو إلى ضمانات تنظيف، فضّل `try` على `catch`.
