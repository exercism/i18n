# ভূমিকা

[ডেরাইভড টাইপের ধারণা][concept-derived-types] থেকে জানা যায়, একটি ডেরাইভড টাইপ ডেটার পাশাপাশি প্রোসিডিউরও ধারণ করতে পারে।
কোনো টাইপের সঙ্গে যুক্ত প্রোসিডিউরকে *টাইপ-বাউন্ড প্রোসিডিউর* বলা হয়, অনেকটা Python, Java বা C++-এর মেথডের মতো।

## টাইপের সঙ্গে প্রোসিডিউর বাইন্ড করা

টাইপটি তার প্রোসিডিউরগুলোর তালিকা দেয় টাইপ ডেফিনিশনের ভেতরে একটি `contains` লাইনের পরে।
প্রোসিডিউরগুলো নিজেরা স্বাভাবিকভাবেই লেখা হয়, মডিউলের নিজের `contains`-এর পরে:

```fortran
module counters
  implicit none

  type :: counter
    integer :: count = 0
  contains
    procedure :: increment
    procedure :: total => counter_total
  end type counter

contains

  subroutine increment(self)
    class(counter), intent(inout) :: self

    self%count = self%count + 1
  end subroutine increment

  integer function counter_total(self)
    class(counter), intent(in) :: self

    counter_total = self%count
  end function counter_total

end module counters
```

প্রতিটি `procedure` লাইন একটি *বাইন্ডিং*।
`procedure :: increment` সাবরুটিন `increment`-কে তার নিজের নামেই বাইন্ড করে।
`procedure :: total => counter_total` ফাংশন `counter_total`-কে `total` নামে বাইন্ড করে।

## পাস করা অবজেক্ট: `class`

প্রতিটি বাউন্ড প্রোসিডিউরের প্রথম আর্গুমেন্ট হলো যে মানের উপর প্রোসিডিউরটি কল করা হয়, অর্থাৎ *পাসড অবজেক্ট*।
এটি `class(counter)` দিয়ে ডিক্লেয়ার করা হয়, `type(counter)` দিয়ে নয়: `type` ব্যবহার করলে কম্পাইল এরর হয়।
`class` `counter`-এর উপর ভিত্তি করে তৈরি টাইপও গ্রহণ করে, যা এই ধারণায় আলোচনা করা হয়নি; আপাতত পাসড অবজেক্টের জন্য সবসময় `class` ব্যবহার করুন।

`self` নামটি শুধু একটি প্রচলিত রীতি, Python-এর মতোই; Java ও C++-এর মতো `this`-ও কমন।
যে সাবরুটিন অবজেক্টটি পরিবর্তন করে, সেটি এটিকে `intent(inout)` হিসেবে ডিক্লেয়ার করে, আর যে সাবরুটিন শুধু পড়ে, সেটি `intent(in)` ডিক্লেয়ার করে।

## টাইপ-বাউন্ড প্রোসিডিউর কল করা

টাইপ-বাউন্ড প্রোসিডিউর `%` দিয়ে কল করা হয়, কম্পোনেন্টের মতোই।
পাসড অবজেক্ট আর্গুমেন্ট লিস্টে থাকে না: এটি `%`-এর আগের মান।

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

ফাংশনের ক্ষেত্রে বন্ধনী লাগবেই, আর্গুমেন্ট না থাকলেও: `c%total` একটি কম্পাইল এরর।

বাকি আর্গুমেন্টগুলো স্বাভাবিকভাবেই বন্ধনীর ভেতরে বসে।
এই সাবরুটিনের জন্য `procedure :: add` বাইন্ডিং থাকলে:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` `c%count`-এ ৫ যোগ করে।

আর্গুমেন্ট একই টাইপের আরেকটি মানও হতে পারে, যা `class(counter)` বা `type(counter)` দিয়ে ডিক্লেয়ার করা হয়:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

`procedure :: same_count` বাইন্ডিং থাকলে `a%same_count(b)` `a`-কে `b`-এর সঙ্গে তুলনা করে।

## প্রাইভেট কম্পোনেন্ট

`private` হিসেবে ডিক্লেয়ার করা কম্পোনেন্ট কেবল টাইপের নিজের মডিউলের কোডেই ব্যবহার করা যায়:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

মডিউলের বাইরে `c%count` এখন একটি কম্পাইল এরর, তাই কাউন্ট বদলানোর একমাত্র উপায় `increment` ও `add`, আর এটি পড়ার একমাত্র উপায় `total`।
এতে মডিউলের প্রোসিডিউরগুলোই ঠিক করে দেয় কাউন্ট কীভাবে বদলাতে পারবে: যেমন `add` চাইলে একটি ঋণাত্মক সংখ্যা উপেক্ষা করতে পারে।

মডিউলের বাইরে স্ট্রাকচার কনস্ট্রাক্টরে প্রাইভেট কম্পোনেন্টের কোনো মান দেওয়া যায় না।
তাই মডিউল সাধারণত একটি ফাংশন দেয়, যা নতুন একটি মান তৈরি করে।
এটি একটি সাধারণ মডিউল ফাংশন, বাইন্ডিং নয়, কারণ এখনো এমন কোনো মান নেই যার উপর এটিকে কল করা যায়:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
