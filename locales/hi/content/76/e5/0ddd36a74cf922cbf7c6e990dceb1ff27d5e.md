# परिचय

एक नया डिराइव्ड टाइप किसी मौजूदा टाइप का विस्तार कर सकता है: यह मौजूदा टाइप के सभी कंपोनेंट और टाइप-बाउंड प्रोसीजर से शुरू होता है, और अपने कुछ नए भी जोड़ सकता है।
Python, Java और C++ में इसे इनहेरिटेंस कहा जाता है।

## किसी टाइप का विस्तार करना

`extends` एट्रिब्यूट उस टाइप का नाम देता है जिसका विस्तार किया जा रहा है, यानी *पैरेंट टाइप*:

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

एक `bird` में दो कंपोनेंट होते हैं: `animal` से मिला `name`, और `bird` का अपना `can_fly`। इसमें `animal` की बाइंडिंग भी मिलती है:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

`animal` से जुड़ा एक प्रोसीजर एक पास्ड ऑब्जेक्ट लेता है जिसे `class(animal)` घोषित किया जाता है।
जैसा कि [टाइप-बाउंड प्रोसीजर की अवधारणा][concept-type-bound-procedures] में कहा गया है, `class` उन टाइपों को भी स्वीकार करता है जो `animal` पर बने हैं, इसलिए वही `describe` एक `bird` के लिए भी काम करता है।

एक विस्तारित टाइप अपनी नई बाइंडिंग भी जोड़ सकता है, जैसे `bird` में `procedure :: fly`।
तब केवल `bird` और उसका विस्तार करने वाले टाइपों में ही `fly` होता है।

## बाइंडिंग को बदलना

एक विस्तारित टाइप किसी विरासत में मिले प्रोसीजर को अपने नए प्रोसीजर से बदल सकता है, उसी नाम से नए प्रोसीजर की बाइंडिंग बनाकर:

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

नए प्रोसीजर को वही आर्गुमेंट लेने होंगे जो यह बदल रहा है: वही नाम, टाइप और इंटेंट, और उसी टाइप का परिणाम लौटाना होगा।
सिर्फ़ पास्ड ऑब्जेक्ट बदलता है, `class(animal)` से `class(bird)` में, ताकि नया प्रोसीजर उन कंपोनेंट का उपयोग कर सके जो `bird` जोड़ता है।

अब `polly%describe()` का परिणाम `"Polly is a bird that flies"` है, जबकि किसी भी अन्य जानवर का वर्णन अब भी `"... is an animal"` ही रहता है।

## पॉलिमॉर्फिज़्म

`class(animal)` घोषित एक डमी आर्गुमेंट एक `animal` या उसे विस्तारित करने वाला कोई भी टाइप स्वीकार करता है।
जब कोई प्रोसीजर ऐसे आर्गुमेंट पर कोई बाइंडिंग कॉल करता है, तो वास्तविक आर्गुमेंट के अपने टाइप की बाइंडिंग चलती है:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

अगर `polly` एक `bird` है और Rex नाम का एक `animal` है, तो `introduce(polly, rex)` पहले के लिए `bird_describe` और दूसरे के लिए `describe` कॉल करता है:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

वही कोड अलग-अलग टाइप के लिए अलग-अलग तरह से काम करता है: इसे *पॉलिमॉर्फिज़्म* कहा जाता है।

## एब्स्ट्रैक्ट टाइप और डिफर्ड बाइंडिंग

कभी-कभी पैरेंट टाइप सिर्फ़ एक टेम्पलेट होता है, और हर जानवर को किसी खास तरह का जानवर होना चाहिए, जिसकी अपनी आवाज़ हो।
एक `abstract` टाइप की अपनी कोई वैल्यू नहीं हो सकती: तब `type(animal) :: a` एक कंपाइल एरर है।
यह एक `deferred` बाइंडिंग घोषित कर सकता है, जिसमें कोई प्रोसीजर नहीं, सिर्फ़ एक *इंटरफ़ेस* होता है: वे आर्गुमेंट और परिणाम जो हर विस्तार के प्रोसीजर में होने चाहिए।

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

`abstract interface` ब्लॉक प्रोसीजर का वर्णन करता है, बिना किसी बॉडी के।
यह इंटरफ़ेस का नाम देता है, यहाँ `sound_interface`, और बाइंडिंग का `procedure(...)` इसी की ओर इशारा करता है।
`import :: animal` लाइन इंटरफ़ेस को `animal` टाइप उपयोग करने देती है, जो ब्लॉक के बाहर परिभाषित है।

जो भी टाइप `animal` का विस्तार करता है, उसे `sound` को बदलना ही होगा, वरना कंपाइल एरर आएगी:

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
