# Σχετικά

Μια διαδικασία μπορεί να δεχτεί ως όρισμα μια άλλη διαδικασία και να την καλέσει.
Έτσι, μία διαδικασία μπορεί να κάνει μια δουλειά με πολλούς τρόπους: να εφαρμόσει οποιαδήποτε συνάρτηση σε κάθε στοιχείο ενός πίνακα, να μετρήσει τα στοιχεία που περνούν οποιοδήποτε τεστ ή να βρει το εμβαδόν κάτω από οποιαδήποτε καμπύλη.

Γλώσσες όπως η Python, η JavaScript και η Julia αντιμετωπίζουν τις συναρτήσεις ως τιμές, οι οποίες μπορούν να αποθηκευτούν σε μεταβλητές, να επιστραφούν από άλλες συναρτήσεις και να γραφτούν επί τόπου ως ανώνυμες συναρτήσεις ή συναρτήσεις λάμδα.
Η Fortran είναι πιο περιορισμένη:

- μια διαδικασία μπορεί να περαστεί ως όρισμα, και αυτό καλύπτει αυτή η έννοια·
- δεν υπάρχουν ανώνυμες συναρτήσεις ή συναρτήσεις λάμδα, οπότε κάθε διαδικασία που περνά ως όρισμα πρέπει να γραφτεί και να ονομαστεί με τον συνηθισμένο τρόπο·
- μια διαδικασία δεν μπορεί να επιστρέψει άλλη διαδικασία, και το πιο κοντινό πράγμα σε μια μεταβλητή που περιέχει μια διαδικασία είναι ένας *δείκτης διαδικασίας*, τον οποίο δεν καλύπτει αυτή η διδακτική ύλη.

Έτσι, τα ορίσματα διαδικασίας της Fortran μοιάζουν περισσότερο με δείκτες συνάρτησης στη C παρά με τις συναρτήσεις της Python.

## Πώς περνάς μια διαδικασία

Εδώ είναι μια συνάρτηση που εφαρμόζει μια άλλη συνάρτηση, την `f`, σε κάθε στοιχείο ενός πίνακα, περίπου όπως κάνει η `map` στην Python και την JavaScript:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

Το όρισμα `f` δηλώνεται με ένα μπλοκ `interface`.
Το μπλοκ επαναλαμβάνει την πρώτη γραμμή και τις δηλώσεις μιας συνάρτησης, χωρίς το σώμα της: λέει τι είδους συνάρτηση πρέπει να είναι η `f`, εδώ μια συνάρτηση που δέχεται έναν `integer` και επιστρέφει έναν `integer`.
Μέσα στην `apply_to_all`, η `f` καλείται όπως κάθε άλλη συνάρτηση.

Ο καλών περνά το όνομα μιας συνάρτησης, χωρίς παρενθέσεις ή ορίσματα:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

Ο μεταγλωττιστής ελέγχει ότι η συνάρτηση που περνά ταιριάζει με τη διεπαφή: τα ορίσματά της, τους τύπους και τα intent τους, και τον τύπο του αποτελέσματός της.
Μια αναντιστοιχία είναι σφάλμα μεταγλώττισης, όπως το `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

Οι υπορουτίνες μπορούν να περαστούν με τον ίδιο τρόπο, με ένα `subroutine` μέσα στο μπλοκ interface.

## Αφηρημένες διεπαφές

Το να γράφεις κάθε φορά το μπλοκ interface για κάθε όρισμα διαδικασίας σύντομα γίνεται επαναληπτικό.
Μια *αφηρημένη διεπαφή*, που δηλώνεται μία φορά στο άρθρωμα πριν από το `contains`, δίνει ένα όνομα στη διεπαφή:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

Τα ονόματα `int_function` και `int_test` είναι ονόματα διεπαφών, όχι πραγματικών συναρτήσεων.
Μια δήλωση `procedure` δηλώνει έπειτα ένα όρισμα με αυτή τη διεπαφή:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

Το `procedure(int_test) :: test` σημαίνει το ίδιο με ένα μπλοκ interface για το `test`, αλλά είναι πιο σύντομο, και κάθε διαδικασία που παίρνει ως όρισμα ένα τεστ μπορεί να το μοιραστεί.

## Ένα παράδειγμα: αριθμητική ολοκλήρωση

Τα ορίσματα διαδικασίας είναι ένα παλιό και συνηθισμένο μοτίβο στον επιστημονικό κώδικα, που συχνά χρειάζεται έναν υπολογισμό που λειτουργεί για οποιαδήποτε συνάρτηση.
Ο κανόνας του τραπεζίου βρίσκει κατά προσέγγιση το εμβαδόν κάτω από μια καμπύλη, αθροίζοντας τα εμβαδά λεπτών τραπεζίων:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## Προαιρετικά ορίσματα διαδικασίας

Ένα όρισμα διαδικασίας μπορεί να είναι `optional`, όπως στην [έννοια των προαιρετικών ορισμάτων][concept-optional-arguments], και η `present` λέει αν δόθηκε:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## Ορίσματα καθαρών διαδικασιών

Μια καθαρή διαδικασία, από την [έννοια των στοιχειακών διαδικασιών][concept-elemental-procedures], μπορεί να καλέσει μόνο καθαρές διαδικασίες, και αυτό περιλαμβάνει τα ορίσματα διαδικασίας της.
Άρα η διεπαφή πρέπει να λέει `pure`:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Μια καθαρή διαδικασία με ένα όρισμα που δηλώνεται ως `procedure(int_function)` είναι σφάλμα μεταγλώττισης, `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
Και το πέρασμα μιας συνάρτησης που δεν είναι καθαρή, όταν η διεπαφή λέει `pure`, είναι αναντιστοιχία διεπαφής.

## Τι μπορεί να περαστεί

- Οποιαδήποτε διαδικασία σε ένα άρθρωμα, είτε συνάρτηση είτε υπορουτίνα, αρκεί να ταιριάζει με τη διεπαφή.
- Μια στοιχειακή διαδικασία που γράφεις δεν μπορεί να περαστεί: είναι σφάλμα μεταγλώττισης, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  Γράψε μια συνάρτηση που δεν είναι στοιχειακή, ή μια καθαρή, για να περάσεις στη θέση της.
- Μόνο μερικές ενσωματωμένες συναρτήσεις μπορούν να περαστούν, και μόνο μετά από μια δήλωση `intrinsic`, όπως η `intrinsic :: dsqrt` στη διαδικασία που καλεί.
  Το όνομα που περνάς πρέπει να είναι ένα *συγκεκριμένο* όνομα, για έναν τύπο: η `sqrt` περνά την τετραγωνική ρίζα ενός προεπιλεγμένου `real`, οπότε για `double precision` είναι η `dsqrt`, και για την απόλυτη τιμή ενός `integer` είναι η `iabs`.
  Πολλές ενσωματωμένες συναρτήσεις, όπως οι `max` και `min`, δεν μπορούν να περαστούν καθόλου: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Συνήθως είναι πιο απλό να τυλίξεις την ενσωματωμένη συνάρτηση σε μια δική σου συνάρτηση και να περάσεις εκείνη.

### Εσωτερικές διαδικασίες

Μια διαδικασία μπορεί να περιέχει δικές της διαδικασίες, ανάμεσα σε μια εντολή `contains` και τη δική της εντολή `end`.
Αυτές οι *εσωτερικές διαδικασίες* μπορούν να χρησιμοποιούν τις μεταβλητές της διαδικασίας που τις περιέχει, και από την Fortran 2008 μπορούν να περαστούν ως ορίσματα:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

Η `times_factor` χρησιμοποιεί το `factor`, ένα όρισμα της `scaled_sum`, και αυτό είναι όσο πιο κοντά έρχεται η Fortran σε μια κλειστότητα.
Όμως η GFortran φτιάχνει τέτοιες κλήσεις με μικρά κομμάτια κώδικα στη στοίβα, και ο συνδέτης προειδοποιεί ότι το πρόγραμμα `requires executable stack`.
Κάποια συστήματα αρνούνται να τρέξουν τέτοια προγράμματα, γι' αυτό χρησιμοποίησε εσωτερικές διαδικασίες ως ορίσματα με προσοχή.

## Περαιτέρω ανάγνωση

- [Fortran-lang: Διαδικασίες][ref-fortran-organising-code]
- [Intel Fortran: Αφηρημένες διεπαφές][web-intel-abstract-interface]
- [Intel Fortran: δήλωση `PROCEDURE`][web-intel-procedure]
- [Wikipedia: Συνάρτηση υψηλότερης τάξης][wiki-higher-order-function]
- [Wikipedia: Κανόνας του τραπεζίου][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
