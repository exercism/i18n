# পরিচিতি

## নেমস্পেস

ডিফল্টভাবে Tcl-এ প্রোসিডিউর আর টপ-লেভেল ভ্যারিয়েবলগুলো গ্লোবাল নেমস্পেসে (`::`) থাকে। প্রোগ্রাম বড় হতে থাকলে সবকিছু `::`-তে রাখলে নামের সংঘর্ষের ঝুঁকি তৈরি হয়। নেমস্পেস সম্পর্কিত কমান্ড আর ভ্যারিয়েবলগুলোকে আলাদা আলাদা স্কোপে দলে ভাগ করে রাখে, অনেকটা অন্য ভাষার মডিউল বা প্যাকেজের মতো।

### একটি নেমস্পেস তৈরি করা (`namespace eval`)

একটি নেমস্পেস তৈরি করতে (যদি আগে থেকে না থাকে) এবং তার ভেতরে `script` ইভ্যালুয়েট করতে `namespace eval name script` ব্যবহার করুন:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

`namespace eval`-এর ভেতরে `proc` কমান্ডগুলোকে `::`-তে নয়, ওই নেমস্পেসেই ডিফাইন করে। নেমস্পেসের বাইরে থেকে কমান্ডটি কল করতে হলে নামের সাথে `::` যোগ করে পুরো নাম লিখতে হয়, যেমন `math::double` বা `::math::double`। একই নাম দিয়ে আবার `namespace eval` কল করলে Tcl আগের নেমস্পেসটিই আবার খোলে এবং নতুন স্ক্রিপ্টটি তার ভেতরেই ইভ্যালুয়েট করে।

### নেমস্পেস ভ্যারিয়েবল (`variable`)

`namespace eval`-এর ভেতরে `variable` দিয়ে নেমস্পেস-স্কোপের একটি ভ্যারিয়েবল ডিক্লেয়ার করুন, আর `proc`-এর ভেতরে `variable` দিয়ে সেই নেমস্পেস ভ্যারিয়েবলের সাথে লিঙ্ক করুন:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

`proc`-এর ভেতরে `variable value` লোকাল নাম `value`-কে `counter::value`-এর সাথে লিঙ্ক করে, অর্থাৎ যে নেমস্পেসে প্রোসিডিউরটি ডিফাইন করা হয়েছে সেই নেমস্পেসের ভ্যারিয়েবলের সাথে, কল করা জায়গার নেমস্পেসের সাথে নয়।

### কমান্ড এক্সপোর্ট করা আর এনসেম্বল

কল করা ব্যক্তিকে `math::double` বা `counter::next` টাইপ করতে বাধ্য না করে, `namespace export` আর `namespace ensemble create` ব্যবহার করে পুরো নেমস্পেসটিকে সাবকমান্ডসহ একটি একক কমান্ড হিসেবে প্রকাশ করতে পারেন (`string` বা `dict`-এর মতো):

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

শুধু এক্সপোর্ট করা কমান্ডগুলোই `math` এনসেম্বলের সাবকমান্ড হয়; `helper` নেমস্পেসের ভেতরেই প্রাইভেট থাকে (`math::helper`)। `namespace export`-এ একাধিক কমান্ডের তালিকা দিতে পারেন, অথবা নেমস্পেসের সব কমান্ড এক্সপোর্ট করতে `*` পাস করতে পারেন।

### ইমপোর্ট করা আর বর্তমান নেমস্পেস

`namespace import` দিয়ে অন্য একটি নেমস্পেসের এক্সপোর্ট করা কমান্ড সরাসরি বর্তমান স্কোপেও আনতে পারেন:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

কোনো নেমস্পেস বা প্রোসিডিউরের ভেতরে `namespace current` বর্তমান নেমস্পেসের পুরো কোয়ালিফাইড নাম রিটার্ন করে (যেমন `::math` বা `::`)।
