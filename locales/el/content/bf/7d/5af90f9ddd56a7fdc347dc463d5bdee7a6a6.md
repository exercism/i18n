# Εισαγωγή

Ένας παράγωγος τύπος, από την έννοια [Παράγωγοι Τύποι][concept-derived-types], μπορεί να περιέχει διαδικασίες καθώς και δεδομένα.
Μια διαδικασία που ανήκει σε έναν τύπο ονομάζεται *διαδικασία δεσμευμένη σε τύπο*, όπως ακριβώς μια μέθοδος στην Python, τη Java ή τη C++.

## Δέσμευση μιας διαδικασίας σε έναν τύπο

Ο τύπος απαριθμεί τις διαδικασίες του μετά από μια γραμμή `contains`, μέσα στον ορισμό του τύπου.
Οι ίδιες οι διαδικασίες γράφονται ως συνήθως, μετά το δικό του `contains` του module:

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

Κάθε γραμμή `procedure` είναι μια *δέσμευση*.
Η `procedure :: increment` δεσμεύει την υπορουτίνα `increment` με το δικό της όνομα.
Η `procedure :: total => counter_total` δεσμεύει τη συνάρτηση `counter_total` με το όνομα `total`.

## Το διαβιβαζόμενο αντικείμενο: `class`

Το πρώτο όρισμα κάθε δεσμευμένης διαδικασίας είναι η τιμή στην οποία καλείται η διαδικασία, το *διαβιβαζόμενο αντικείμενο*.
Δηλώνεται με `class(counter)`, όχι με `type(counter)`: η χρήση του `type` είναι σφάλμα μεταγλώττισης.
Το `class` δέχεται επίσης τύπους που χτίζονται πάνω στον `counter`, κάτι που δεν καλύπτει αυτή η έννοια· για την ώρα, χρησιμοποίησε πάντα `class` για το διαβιβαζόμενο αντικείμενο.

Το όνομα `self` είναι απλώς μια σύμβαση, όπως στην Python· το `this`, όπως στη Java και στη C++, είναι επίσης συνηθισμένο.
Μια υπορουτίνα που αλλάζει το αντικείμενο το δηλώνει `intent(inout)`, και μια που μόνο το διαβάζει το δηλώνει `intent(in)`.

## Κλήση μιας διαδικασίας δεσμευμένης σε τύπο

Μια διαδικασία δεσμευμένη σε τύπο καλείται με `%`, όπως ένα component.
Το διαβιβαζόμενο αντικείμενο δεν βρίσκεται στη λίστα ορισμάτων: είναι η τιμή πριν από το `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Μια συνάρτηση χρειάζεται τις παρενθέσεις της, ακόμη και χωρίς ορίσματα: το `c%total` είναι σφάλμα μεταγλώττισης.

Τα υπόλοιπα ορίσματα ακολουθούν μέσα στις παρενθέσεις, ως συνήθως.
Με τη δέσμευση `procedure :: add` για αυτή την υπορουτίνα:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

Το `call c%add(5)` προσθέτει 5 στο `c%count`.

Ένα όρισμα μπορεί να είναι και μια άλλη τιμή του ίδιου τύπου, που δηλώνεται με `class(counter)` ή `type(counter)`:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

Με τη δέσμευση `procedure :: same_count`, το `a%same_count(b)` συγκρίνει το `a` με το `b`.

## Ιδιωτικά components

Ένα component που δηλώνεται `private` μπορεί να χρησιμοποιηθεί μόνο από κώδικα μέσα στο module του ίδιου του τύπου:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

Έξω από το module, το `c%count` είναι πλέον σφάλμα μεταγλώττισης, οπότε ο μόνος τρόπος να αλλάξεις το count είναι μέσω των `increment` και `add`, και ο μόνος τρόπος να το διαβάσεις είναι το `total`.
Έτσι, οι διαδικασίες του module αποφασίζουν πώς μπορεί να αλλάξει το count: το `add`, για παράδειγμα, θα μπορούσε να αγνοεί έναν αρνητικό αριθμό.

Σε έναν κατασκευαστή δομής δεν μπορεί να δοθεί τιμή για ένα ιδιωτικό component έξω από το module.
Γι' αυτό, ένα module συνήθως παρέχει μια συνάρτηση που φτιάχνει μια νέα τιμή.
Είναι μια συνηθισμένη συνάρτηση του module, όχι δέσμευση, αφού δεν υπάρχει ακόμη τιμή πάνω στην οποία να κληθεί:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
