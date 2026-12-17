# Εισαγωγή

## Select Case

### Η δομή `select case`

Όταν μία τιμή πρέπει να συγκριθεί με πολλές σταθερές, μια δομή `select case` είναι συχνά πιο καθαρή από μια αλυσίδα από μπλοκ `else if`, από την [έννοια των συνθηκών][concept-conditionals]:

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

Η τιμή μετά το `select case` είναι ο *επιλογέας*.
Η Fortran εκτελεί το μπλοκ του `case` του οποίου οι τιμές ταιριάζουν με αυτήν και μετά συνεχίζει μετά το `end select`.

- Ένα `case` μπορεί να απαριθμεί πολλές τιμές, χωρισμένες με κόμματα.
- Το `case default` εκτελείται όταν δεν ταιριάζει κανένα άλλο `case`.
  Χωρίς αυτό, αν δεν ταιριάζει τίποτα, δεν εκτελείται τίποτα.
- Σε αντίθεση με το `switch` της C και της JavaScript, και το παραδοσιακό `switch` της Java, ένα μπλοκ δεν συνεχίζει ποτέ στο επόμενο, οπότε δεν υπάρχει `break`.
- Καμία τιμή δεν μπορεί να εμφανιστεί σε περισσότερα από ένα `case`: ο μεταγλωττιστής αναφέρει ένα σφάλμα.

### Εύρη τιμών

Ένα `case` μπορεί να ταιριάξει ένα εύρος τιμών, γραμμένο με άνω και κάτω τελεία, με τα δύο άκρα να συμπεριλαμβάνονται.
Κάθε άκρο μπορεί να παραλειφθεί:

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### Συμβολοσειρές

Ο επιλογέας πρέπει να είναι `integer`, `character` ή `logical`, όχι αριθμός κινητής υποδιαστολής.
Ένας επιλογέας συμβολοσειράς συγκρίνεται με κάθε τιμή όπως θα τη συνέκρινε το `==`, από την [έννοια των συμβολοσειρών][concept-strings]:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

Οι τιμές σε κάθε `case` πρέπει να είναι σταθερές, όπως οι κυριολεκτικές τιμές: μια μεταβλητή δεν επιτρέπεται.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
