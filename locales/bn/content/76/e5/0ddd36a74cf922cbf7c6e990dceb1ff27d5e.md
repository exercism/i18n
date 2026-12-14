# ভূমিকা

একটি নতুন ডেরাইভড টাইপ একটি বিদ্যমান টাইপকে *এক্সটেন্ড* করতে পারে: এটি বিদ্যমান টাইপের সব কম্পোনেন্ট ও টাইপ-বাউন্ড প্রসিডিউর দিয়ে শুরু করে, আর নিজের আরও কিছু যোগ করতে পারে।
Python, Java আর C++ যাকে ইনহেরিটেন্স বলে, এটিই তা।

## একটি টাইপ এক্সটেন্ড করা

`extends` অ্যাট্রিবিউট যে টাইপকে এক্সটেন্ড করা হবে, সেই *প্যারেন্ট টাইপ*ের নাম দেয়:

```fortran
type :: animal
  character(len=:), allocatable :: name
contains
  procedure :: describe
end type animal

type, extends(animal) :: bird
  logical :: can_fly = .true.
end type bird
```

একটি `bird` টাইপে দুটি কম্পোনেন্ট আছে, `animal` থেকে পাওয়া `name` আর নিজের `can_fly`, আর আছে `animal` থেকে পাওয়া বাইন্ডিং:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

`animal` টাইপের সাথে বাউন্ড করা একটি প্রসিডিউর `class(animal)` হিসেবে ঘোষিত একটি পাসড অবজেক্ট নেয়।
যেমন [টাইপ-বাউন্ড প্রসিডিউর ধারণা][concept-type-bound-procedures] বলছে, `class` `animal` থেকে তৈরি টাইপগুলোও গ্রহণ করে, তাই একই `describe` একটি `bird` টাইপের জন্যও কাজ করে।

একটি এক্সটেন্ডেড টাইপ নিজের বাইন্ডিংও যোগ করতে পারে, যেমন `bird` টাইপে `procedure :: fly`.
তখন কেবল একটি `bird` আর তাকে এক্সটেন্ড করা টাইপগুলোরই `fly` থাকে।

## একটি বাইন্ডিং ওভাররাইড করা

একটি এক্সটেন্ডেড টাইপ একই নামে নতুন একটি প্রসিডিউর বাইন্ড করে ইনহেরিটেড প্রসিডিউরের জায়গায় নিজের প্রসিডিউর বসাতে পারে:

```fortran
type, extends(animal) :: bird
  logical :: can_fly = .true.
contains
  procedure :: describe => bird_describe
end type bird

...

function describe(self) result(text)
  class(animal), intent(in) :: self
  character(len=:), allocatable :: text

  text = self%name // " is an animal"
end function describe

function bird_describe(self) result(text)
  class(bird), intent(in) :: self
  character(len=:), allocatable :: text

  if (self%can_fly) then
    text = self%name // " is a bird that flies"
  else
    text = self%name // " is a bird that walks"
  end if
end function bird_describe
```

নতুন প্রসিডিউরটি যে প্রসিডিউরকে ওভাররাইড করছে তার মতো একই আর্গুমেন্ট নিতে হবে, একই নাম, টাইপ ও intent নিয়ে, আর একই টাইপের রেজাল্ট ফেরত দিতে হবে।
শুধু পাসড অবজেক্টটি বদলায়, `class(animal)` থেকে `class(bird)`-এ, যাতে নতুন প্রসিডিউর `bird` যোগ করা কম্পোনেন্টগুলো ব্যবহার করতে পারে।

এখন `polly%describe()` হলো `"Polly is a bird that flies"`, আর অন্য যেকোনো প্রাণীকে এখনো `"... is an animal"` হিসেবে বর্ণনা করা হয়।

## পলিমরফিজম

`class(animal)` হিসেবে ঘোষিত একটি ডামি আর্গুমেন্ট একটি `animal` বা তাকে এক্সটেন্ড করা যেকোনো টাইপ গ্রহণ করে।
যখন একটি প্রসিডিউর এমন একটি আর্গুমেন্টের ওপর বাইন্ডিং কল করে, তখন অ্যাকচুয়াল আর্গুমেন্টের নিজের টাইপের বাইন্ডিংটি চলে:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

`polly` নামের পাখিটি আর রেক্স নামের একটি `animal` দেওয়া হলে, `introduce(polly, rex)` প্রথমটির জন্য `bird_describe` আর দ্বিতীয়টির জন্য `describe` কল করে:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

একই কোড ভিন্ন ভিন্ন টাইপের জন্য ভিন্নভাবে কাজ করে: এটাকেই *পলিমরফিজম* বলা হয়।

## অ্যাবস্ট্রাক্ট টাইপ ও ডিফার্ড বাইন্ডিং

কখনো কখনো প্যারেন্ট টাইপ কেবল একটি টেমপ্লেট, আর প্রতিটি প্রাণীরই নির্দিষ্ট ধরনের প্রাণী হওয়া উচিত, প্রত্যেকের নিজস্ব শব্দ থাকবে।
একটি `abstract` টাইপের নিজের কোনো মান থাকতে পারে না: তখন `type(animal) :: a` একটি কম্পাইল এরর।
এটি একটি `deferred` বাইন্ডিং ঘোষণা করতে পারে, যার কোনো প্রসিডিউর থাকে না, কেবল একটি *ইন্টারফেস* থাকে: প্রতিটি এক্সটেনশনের প্রসিডিউরের যে আর্গুমেন্ট ও রেজাল্ট থাকা আবশ্যক, সেগুলোই।

```fortran
type, abstract :: animal
  character(len=:), allocatable :: name
contains
  procedure(sound_interface), deferred :: sound
end type animal

abstract interface
  function sound_interface(self) result(noise)
    import :: animal
    class(animal), intent(in) :: self
    character(len=:), allocatable :: noise
  end function sound_interface
end interface
```

`abstract interface` ব্লকটি প্রসিডিউরটিকে বর্ণনা করে, কোনো বডি ছাড়াই।
এটি ইন্টারফেসটির নাম দেয়, এখানে `sound_interface`, যাকে বাইন্ডিংয়ের `procedure(...)` নির্দেশ করে।
`import :: animal` লাইনটি ইন্টারফেসকে `animal` টাইপটি ব্যবহার করতে দেয়, যেটি ব্লকের বাইরে সংজ্ঞায়িত।

এরপর `animal` টাইপকে এক্সটেন্ড করা প্রতিটি টাইপকে `sound` ওভাররাইড করতে হবে, নইলে এটি কম্পাইল এরর:

```fortran
type, extends(animal) :: dog
contains
  procedure :: sound => dog_sound
end type dog

...

function dog_sound(self) result(noise)
  class(dog), intent(in) :: self
  character(len=:), allocatable :: noise

  noise = self%name // " says Woof"
end function dog_sound
```

[concept-type-bound-procedures]: https://exercism.org/tracks/fortran/concepts/type-bound-procedures
