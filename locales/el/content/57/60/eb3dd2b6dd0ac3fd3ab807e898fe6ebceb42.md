# Εισαγωγή

## Σφάλματα

Η Fortran δεν έχει εξαιρέσεις: δεν υπάρχουν `try` και `catch`, όπως στην Python, στη Java και στη JavaScript. Αντίθετα, μια διαδικασία που μπορεί να αποτύχει αναφέρει τι συνέβη μέσω ενός ορίσματος, μιας *κατάστασης*, και ο καλών την ελέγχει μετά την κλήση.

### Ορίσματα κατάστασης

Μια κατάσταση είναι συνήθως ένα όρισμα `integer, intent(out)` μιας υπορουτίνας. Κατά σύμβαση, το `0` σημαίνει ότι όλα πήγαν καλά και κάθε άλλη τιμή αντιπροσωπεύει ένα είδος αποτυχίας.

Οι ονομασμένες σταθερές, που δηλώνονται με `parameter` όπως στην [έννοια Βασικά][concept-basics], δίνουν σε κάθε τιμή ένα όνομα, έτσι ώστε να μη χρειάζεται να θυμούνται τους αριθμούς ούτε η διαδικασία ούτε όσοι την καλούν:

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- Όρισε την κατάσταση σε κάθε μονοπάτι εκτέλεσης της διαδικασίας, ακόμη και στο επιτυχημένο.
- Όταν η διαδικασία αποτυγχάνει, άφησε τα άλλα αποτελέσματά της αμετάβλητα, όπως η υπορουτίνα `withdraw` αφήνει το `balance` ανέγγιχτο.

Ο καλών ελέγχει την κατάσταση μετά την κλήση και αποφασίζει τι θα κάνει:

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

Τίποτα δεν αναγκάζει τον καλούντα να κοιτάξει την κατάσταση, γι' αυτό θυμήσου να την ελέγχεις.

### Μηνύματα

Μια κατάσταση ταιριάζει σε ένα πρόγραμμα, που πρέπει να αποφασίσει τι θα κάνει, αλλά ένας άνθρωπος χρειάζεται λέξεις. Μια συνάρτηση μπορεί να μετατρέψει μια κατάσταση σε μήνυμα, με μια δομή `select case`, από την [έννοια Select Case][concept-select-case], και ένα αποτέλεσμα `character(len=:), allocatable`, από την [έννοια Συμβολοσειρές][concept-strings]:

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

Μια υπορουτίνα μπορεί να επιστρέψει ένα μήνυμα μέσω ενός ορίσματος `character(len=:), allocatable, intent(out)`. Ένα τέτοιο όρισμα δεν έχει τιμή όταν ξεκινά η υπορουτίνα, οπότε δώσ' του μια, για παράδειγμα `""`, πριν το διαβάσεις ή προσθέσεις κάτι σε αυτό.

### Σφάλματα από το `read`

Μια εντολή `read` από μια συμβολοσειρά, από την [έννοια Μορφοποίηση Συμβολοσειρών][concept-string-formatting], σταματά το πρόγραμμα αν το κείμενο δεν είναι αριθμός. Με το `iostat=`, αναφέρει αντίθετα μια κατάσταση, η οποία είναι `0` αν όλα πήγαν καλά:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Τερματισμός του προγράμματος

Το `error stop` τερματίζει αμέσως ολόκληρο το πρόγραμμα και αναφέρει ένα σφάλμα:

```fortran
error stop "the account file is missing"
```

Χρησιμοποίησέ το μόνο για σφάλματα από τα οποία το πρόγραμμα δεν μπορεί να ανακάμψει. Μια διαδικασία που την καλούν άλλοι θα πρέπει να αναφέρει αντίθετα μια κατάσταση και να αφήνει τον καλούντα να αποφασίσει.

Σε αυτή τη διαδρομή, το `error stop` τερματίζει την εκτέλεση των τεστ, οπότε δεν εκτελούνται μεταγενέστερα τεστ. Τα τεστ δεν το περιμένουν ποτέ.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
