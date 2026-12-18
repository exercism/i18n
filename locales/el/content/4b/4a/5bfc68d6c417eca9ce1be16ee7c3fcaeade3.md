# Σχετικά

Η Lean είναι μια συναρτησιακή γλώσσα, αλλά μερικοί αλγόριθμοι γράφονται ευκολότερα ως μια λίστα από βήματα. Η Lean σου επιτρέπει να τους γράψεις και με αυτό το στιλ, μέσα σε μια συνηθισμένη συνάρτηση.

## `Id.run do`

Ένα μπλοκ `do` είναι μια ακολουθία βημάτων, ένα σε κάθε γραμμή. Το `Id.run do` εκτελεί αυτά τα βήματα και σου δίνει πίσω το τελικό αποτέλεσμα. Το `return` λέει ποιο είναι αυτό το αποτέλεσμα.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Μεταβλητές που αλλάζουν

Μέσα σε ένα μπλοκ `do`, το `let mut` δηλώνει μια μεταβλητή που μπορεί να πάρει νέα τιμή με `:=`.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

Οι ίδιες οι τιμές παραμένουν αμετάβλητες. Το `n := n - 3` δεν αλλάζει τον αριθμό `10`· κάνει το όνομα `n` να δείχνει σε έναν νέο αριθμό. Τίποτα έξω από το μπλοκ `do` δε βλέπει την αλλαγή.

## Βρόχοι `for`

Το `for x in xs do` εκτελεί το σώμα του μία φορά για κάθε στοιχείο μιας λίστας.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Ένα εύρος δίνει έναν βρόχο πάνω σε αριθμούς. Το `0...n` μετράει από το `0` έως το `n`, χωρίς να το περιλαμβάνει. Το `1...=n` μετράει από το `1` έως και το `n`, συμπεριλαμβάνοντας το `n`.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## Βρόχοι `while`

Το `while` επαναλαμβάνει το σώμα του όσο ισχύει μια συνθήκη.

```lean
def halvings (n : Nat) : Nat := Id.run do
  let mut value := n
  let mut steps := 0
  while value > 1 do
    value := value / 2
    steps := steps + 1
  return steps

#eval halvings 100 -- 6
```

Η Lean δεν ελέγχει αν ένας βρόχος `while` τελειώνει. Αν η συνθήκη δε γίνει ποτέ ψευδής, το πρόγραμμα τρέχει για πάντα.

## Έξοδος από έναν βρόχο νωρίτερα

Μέσα σε έναν βρόχο, το `continue` πηγαίνει στην επόμενη επανάληψη και το `break` βγαίνει από τον βρόχο. Μια εντολή `if` χωρίς `else` επιτρέπεται μέσα σε ένα μπλοκ `do`: όταν η συνθήκη είναι ψευδής, δε συμβαίνει τίποτα.

```lean
def sumUntilZero (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    if x == 0 then break
    if x % 2 == 1 then continue
    total := total + x
  return total

#eval sumUntilZero [2, 3, 4, 0, 6] -- 6
```

Το `return` φεύγει από ολόκληρη τη συνάρτηση αμέσως, ακόμα κι από τη μέση ενός βρόχου.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
