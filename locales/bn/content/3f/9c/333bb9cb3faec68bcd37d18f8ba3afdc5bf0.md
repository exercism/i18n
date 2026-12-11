# পরিচিতি

## নেটওয়ার্ক I/O

Tcl-এর `socket` কমান্ড TCP ক্লায়েন্ট ও সার্ভার চ্যানেল তৈরি করে, যেগুলো ফাইল চ্যানেলের মতোই `gets`, `puts`, `chan configure` আর `chan event`-এর সাথে কাজ করে।

### `socket -server` দিয়ে একটি TCP সার্ভার তৈরি করা

কোনো পোর্টে আসা TCP কানেকশন শোনার জন্য `socket`-কে `-server callback` পাস করুন।
পোর্ট `0` পাস করলে অপারেটিং সিস্টেম একটি খালি এফিমারাল পোর্ট বেছে নেয়, আর `-myaddr 127.0.0.1` কানেকশনগুলোকে লোকাল লুপব্যাক ইন্টারফেসে সীমাবদ্ধ রাখে:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` তিনটি এলিমেন্টের একটি লিস্ট `{address hostname port}` রিটার্ন করে, তাই ইনডেক্স `2` দেয় OS কর্তৃক বরাদ্দ করা প্রকৃত পোর্ট নম্বর।

### TCP ক্লায়েন্ট হিসেবে কানেক্ট করা

সার্ভারে ক্লায়েন্ট কানেকশন খোলার জন্য `socket ?-async? host port` ব্যবহার করুন।
সিঙ্গেল-থ্রেডেড ইভেন্ট-ড্রিভেন প্রোগ্রামে (যেমন যখন ক্লায়েন্ট আর সার্ভার একই `tclsh` প্রসেসে চলে) `-async` আর `-blocking 0` পাস করুন, যাতে কোনো পক্ষই ইভেন্ট লুপ আটকে না দেয়:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### বাফারিং ও ইভেন্ট-ড্রিভেন রিকোয়েস্ট/রেসপন্স

ডিফল্টভাবে সকেট `full` বাফারিং ব্যবহার করে, অর্থাৎ `puts $sock "PING"` বাফার পূর্ণ হওয়া বা সকেট বন্ধ হওয়া পর্যন্ত মেমরিতে পড়ে থাকতে পারে।
রিকোয়েস্ট/রেসপন্স সকেটে `-buffering line` সেট করুন (বা সরাসরি `flush $sock` কল করুন), যাতে নিউলাইন দিয়ে শেষ হওয়া প্রতিটি মেসেজ সাথে সাথেই পাঠানো হয়:

```tcl
proc handleClient {sock} {
    if {[gets $sock line] >= 0} {
        puts $sock "ECHO: $line"
    } elseif {[eof $sock]} {
        chan event $sock readable {}
        close $sock
    }
}
```

`vwait` দিয়ে ইভেন্ট লুপে ঢুকুন, যাতে সার্ভারের accept কলব্যাক আর ক্লায়েন্টের `readable` হ্যান্ডলারগুলো চলতে পারে; আর কাজ শেষ হলে ক্লায়েন্ট ও সার্ভার দুটো সকেটই বন্ধ করুন।
