# পরিচিতি

## এরর হ্যান্ডলিং

Tcl-এ এরর কোনো বিশেষ এক্সেপশন অবজেক্ট নয়; এগুলো হলো **রিটার্ন কোড**, যার সাথে থাকে একটি এরর মেসেজ ও মেটাডেটা।
স্বাভাবিক ফলাফলের (যে মান `return` বা শেষ কমান্ডটি তৈরি করে) পাশাপাশি প্রতিটি কমান্ড একটি অভ্যন্তরীণ ইন্টিজার স্ট্যাটাস কোডও তৈরি করে: স্বাভাবিকভাবে শেষ হলে `0` (`ok`), আর এরর হলে `1` (`error`)।
সাধারণত আপনি কেবল ফলাফলের মানটিই দেখতে পান, কারণ Tcl `0` (`ok`) নিয়ে নীরবে কাজ সেরে ফেলে।
তবে কোনো কমান্ড এরর কোড (`1`) তৈরি করলে Tcl স্বাভাবিক এক্সিকিউশন থামিয়ে দেয় এবং কল স্ট্যাক গুটিয়ে নিতে থাকে, যতক্ষণ না কোনো `try` বা `catch` হ্যান্ডলার সেটি ধরে ফেলে বা স্ক্রিপ্টটি শেষ হয়ে যায়।

### এরর রেইজ করা (`error`, `throw` এবং `return -code error`)

Tcl-এ এরর বোঝানোর তিনটি প্রধান উপায় আছে:

- `error message` প্রদত্ত মেসেজ দিয়ে একটি সাধারণ এরর রেইজ করে।
- `throw typeWords message` একটি স্ট্রাকচার্ড এরর কোড (ব্রেসের ভেতরে স্পেস দিয়ে আলাদা করা শব্দ, যেমন `{INPUT INVALID_PORT}`) ও মানুষের পড়ার উপযোগী একটি `message` নিয়ে এরর রেইজ করে।
- `return -code error -errorcode typeWords message` একটি প্রোসিডিউর থেকে ঐচ্ছিক মেটাডেটাসহ সরাসরি এরর রিটার্ন করে।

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

কলারদের যখন প্রোগ্রামের মাধ্যমেই নির্দিষ্ট এরর ক্যাটাগরি আলাদা করতে হয়, তখন `throw` (বা `return -code error -errorcode ...`) ব্যবহার করুন।

### `try` দিয়ে স্ট্রাকচার্ড হ্যান্ডলিং

`try` কমান্ড একটি বডি ইভালুয়েট করে এবং `trap`, `on` ও `finally` ক্লজে ডিসপ্যাচ করে:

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

- `trap pattern {msgVar}` এমন এরর মেলায় যার `-errorcode` `pattern` দিয়ে শুরু হয় (যেমন, `trap {INPUT}` দিয়ে `{INPUT INVALID_PORT}` ধরা পড়ে)।
  ক্লজগুলো ক্রম অনুসারে যাচাই করা হয়, তাই বেশি নির্দিষ্ট প্যাটার্ন আগে রাখুন, সাধারণগুলো পরে।
- `on code {msgVar}` রিটার্ন কোড দিয়ে মেলায় (`ok`, `error`, `return`, `break`, `continue`, অথবা একটি ইন্টিজার)।
  `on error` যেকোনো এরর ধরে ফেলে, তার `-errorcode` যা-ই হোক।
- `finally body` সবসময় `try` (এবং মিলে যাওয়া যেকোনো হ্যান্ডলার) শেষ হওয়ার পর চলে, সেটি সফল হোক বা এরর রেইজ করুক।

মেসেজটির দরকার না থাকলে ভ্যারিয়েবল লিস্ট `{msgVar}` না দিয়ে ফাঁকা `{}` দিলেও চলে; আর `{msgVar optsVar}` লিখলে ঐচ্ছিক অপশন ডিকশনারিও ধরা পড়ে (ডিকশনারি নিয়ে লার্নিং পাথে অন্য জায়গায় আলোচনা করা হয়েছে)।

### `catch` দিয়ে দ্রুত এরর চেপে রাখা

সাধারণ যাচাইয়ের জন্য `catch` একটি স্ক্রিপ্ট ইভালুয়েট করে এবং তার সংখ্যাসূচক রিটার্ন কোড ফেরত দেয় (`ok` হলে `0`, `error` হলে `1`)।
এটি স্ক্রিপ্টের ফলাফল (বা এরর মেসেজ) একটি ঐচ্ছিক ভ্যারিয়েবলেও রেখে দেয়:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

একাধিক শাখার এরর হ্যান্ডলিং বা ক্লিনআপের নিশ্চয়তা দরকার হলে `catch` নয়, `try` ব্যবহার করাই ভালো।
