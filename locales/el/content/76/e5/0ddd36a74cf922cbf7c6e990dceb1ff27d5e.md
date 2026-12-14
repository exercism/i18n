# Εισαγωγή

Ένας νέος παράγωγος τύπος μπορεί να *επεκτείνει* έναν υπάρχοντα: ξεκινά με όλα τα components και τις διαδικασίες δεσμευμένες σε τύπο του υπάρχοντος τύπου και μπορεί να προσθέσει κι άλλα δικά του.
Αυτό είναι αυτό που σε Python, Java και C++ ονομάζεται κληρονομικότητα.

## Επέκταση ενός τύπου

Το χαρακτηριστικό `extends` ονομάζει τον τύπο που επεκτείνεται, τον *γονικό τύπο*:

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

Ένα `bird` έχει δύο components, το `name` από το `animal` και το δικό του `can_fly`, καθώς και τη δέσμευση του `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Μια διαδικασία δεσμευμένη στο `animal` παίρνει ένα περασμένο αντικείμενο που δηλώνεται `class(animal)`.
Όπως λέει η [έννοια Διαδικασίες δεσμευμένες σε τύπο][concept-type-bound-procedures], το `class` δέχεται επίσης τους τύπους που χτίζονται πάνω στο `animal`, οπότε η ίδια `describe` λειτουργεί και για ένα `bird`.

Ένας επεκτεταμένος τύπος μπορεί επίσης να προσθέσει δικές του δεσμεύσεις, όπως το `procedure :: fly` στο `bird`.
Τότε, μόνο ένα `bird` και οι τύποι που το επεκτείνουν έχουν το `fly`.

## Παράκαμψη μιας δέσμευσης

Ένας επεκτεταμένος τύπος μπορεί να αντικαταστήσει μια κληρονομημένη διαδικασία με δική του, δεσμεύοντας μια νέα διαδικασία με το ίδιο όνομα:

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

Η νέα διαδικασία πρέπει να παίρνει τα ίδια ορίσματα με αυτήν που παρακάμπτει, με τα ίδια ονόματα, τύπους και intent, και να επιστρέφει το ίδιο είδος αποτελέσματος.
Αλλάζει μόνο το περασμένο αντικείμενο, από `class(animal)` σε `class(bird)`, ώστε η νέα διαδικασία να μπορεί να χρησιμοποιεί τα components που προσθέτει το `bird`.

Τώρα το `polly%describe()` είναι `"Polly is a bird that flies"`, ενώ οποιοδήποτε άλλο ζώο περιγράφεται ακόμη ως `"... is an animal"`.

## Πολυμορφισμός

Ένα εικονικό όρισμα που δηλώνεται `class(animal)` δέχεται ένα `animal` ή οποιονδήποτε τύπο που το επεκτείνει.
Όταν μια διαδικασία καλεί μια δέσμευση σε ένα τέτοιο όρισμα, εκτελείται η δέσμευση του ίδιου του τύπου του πραγματικού ορίσματος:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Δεδομένου του πουλιού `polly` και ενός `animal` που λέγεται Rex, το `introduce(polly, rex)` καλεί το `bird_describe` για το πρώτο και το `describe` για το δεύτερο:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

Ο ίδιος κώδικας λειτουργεί διαφορετικά για διαφορετικούς τύπους: αυτό ονομάζεται *πολυμορφισμός*.

## Αφηρημένοι τύποι και αναβαλλόμενες δεσμεύσεις

Μερικές φορές ο γονικός τύπος είναι μόνο ένα πρότυπο και κάθε ζώο θα πρέπει να είναι ένα συγκεκριμένο είδος ζώου, το καθένα με τον δικό του ήχο.
Ένας `abstract` τύπος δεν μπορεί να έχει δικές του τιμές: το `type(animal) :: a` είναι τότε σφάλμα μεταγλώττισης.
Μπορεί να δηλώσει μια `deferred` δέσμευση, η οποία δεν έχει διαδικασία, μόνο μια *διεπαφή*: τα ορίσματα και το αποτέλεσμα που πρέπει να έχει η διαδικασία κάθε επέκτασης.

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

Το μπλοκ `abstract interface` περιγράφει τη διαδικασία, χωρίς σώμα.
Ονομάζει τη διεπαφή, εδώ `sound_interface`, στην οποία αναφέρεται το `procedure(...)` της δέσμευσης.
Η γραμμή `import :: animal` επιτρέπει στη διεπαφή να χρησιμοποιεί τον τύπο `animal`, ο οποίος ορίζεται έξω από το μπλοκ.

Κάθε τύπος που επεκτείνει το `animal` πρέπει τότε να παρακάμψει το `sound`, αλλιώς είναι σφάλμα μεταγλώττισης:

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
