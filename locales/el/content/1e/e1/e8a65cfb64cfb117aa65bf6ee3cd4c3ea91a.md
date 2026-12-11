# Εισαγωγή στα here documents

Στον προγραμματισμό με Bash, ένα "here document" (ή "heredoc") ανακατευθύνει πολλές γραμμές εισόδου σε μια εντολή ή ένα πρόγραμμα, σαν να τις πληκτρολογούσες απευθείας στο τερματικό.
Είναι ένα ισχυρό εργαλείο για να ενσωματώνεις πολυγραμμικό κείμενο μέσα στα σενάριά σου χωρίς να χρειάζεσαι εξωτερικά αρχεία ή περίπλοκο χειρισμό συμβολοσειρών.

## Βασικά χαρακτηριστικά και σύνταξη

1. Οριοθέτης: ένα heredoc ξεκινά με τον τελεστή `<<` ακολουθούμενο από μια λέξη-οριοθέτη (που συχνά αποκαλείται "δείκτης" ή "τερματιστής").
   Αυτός ο οριοθέτης μπορεί να είναι οποιαδήποτε λέξη επιλέξεις, αλλά συνηθίζεται να χρησιμοποιείς κάτι όπως `EOF`, `END` ή `TEXT` για σαφήνεια.
   Για πιο ευανάγνωστο κώδικα, μπορείς να χρησιμοποιήσεις κάτι περιγραφικό ως οριοθέτη, για παράδειγμα `END_INSTALLATION_INSTRUCTIONS`.

1. Περιεχόμενο: μετά το αρχικό `<< DELIMITER`, γράφεις το περιεχόμενο που θέλεις να ανακατευθύνεις.
   Αυτό μπορεί να είναι πολλές γραμμές κειμένου, κώδικας ή οτιδήποτε άλλο.

1. Τερματισμός: το heredoc τελειώνει όταν η λέξη-οριοθέτης εμφανιστεί ξανά σε μια γραμμή μόνη της, χωρίς κενά πριν ή μετά.

## Βασική σύνταξη

```bash
command << DELIMITER
  Content line 1
  Content line 2
  ...
  Content line N
DELIMITER
```

## Πώς λειτουργεί

* Το Bash διαβάζει όλες τις γραμμές ανάμεσα στο αρχικό `<< DELIMITER` και στο τελικό `DELIMITER`.
* Το Bash συνδέει αυτό το περιεχόμενο με την τυπική είσοδο της εντολής.
* Η εντολή επεξεργάζεται αυτή την είσοδο σαν να ερχόταν από το πληκτρολόγιο.

### Παράδειγμα 1: Απλή έξοδος κειμένου

```bash
cat << EOF
This is the first line.
This is the second line.
This is the third line.
EOF
```

Έξοδος:

```plaintext
This is the first line.
This is the second line.
This is the third line.
```

Σε αυτό το παράδειγμα:

* Το `cat` είναι η εντολή.
* Το `<< EOF` ξεκινά το heredoc με το `EOF` ως οριοθέτη.
* Οι τρεις γραμμές κειμένου είναι το περιεχόμενο.
* Το `EOF` σε δική του γραμμή τερματίζει το heredoc.
* Στη συνέχεια, το `cat` εμφανίζει το περιεχόμενο που έλαβε.

### Παράδειγμα 2: Χρήση με το wc (μέτρηση λέξεων)

```bash
wc -l << END
Line 1
Line 2
Line 3
END
```

Έξοδος:

```plaintext
3
```

Εδώ, το `wc -l` μετρά τον αριθμό των γραμμών.
Το heredoc παρέχει τις τρεις γραμμές ως είσοδο.

### Παράδειγμα 3: Πέρασμα δεδομένων σε ένα σενάριο

Το σενάριο:

```bash
#!/usr/bin/env bash

# Script to process input
while IFS= read -r line; do
  echo "Processing: $line"
done
```

Κάλεσε το σενάριο από ένα διαδραστικό prompt του bash με ένα heredoc:

```bash
./your_script << MY_DATA
Item 1
Item 2
Item 3
MY_DATA
```

Έξοδος:

```plaintext
Processing: Item 1
Processing: Item 2
Processing: Item 3
```

## Παραλλαγές και προχωρημένες λειτουργίες

### Κυριολεκτικό περιεχόμενο

Το Bash εκτελεί επέκταση μεταβλητών, αντικατάσταση εντολών και αριθμητική επέκταση μέσα σε ένα heredoc.
Με αυτή την έννοια, τα heredocs συμπεριφέρονται σαν συμβολοσειρές σε διπλά εισαγωγικά.

```bash
cat << EOF
The value of HOME is $HOME
The current date is $(date)
Two plus two is $((2 + 2))
EOF
```

Έξοδος:

```plaintext
The value of HOME is /home/glennj
The current date is Thu Apr 24 13:47:32 EDT 2025
Two plus two is 4
```

Όταν ο οριοθέτης περικλείεται σε εισαγωγικά (μονά ή διπλά), αυτές οι επεκτάσεις απενεργοποιούνται.
Το περιεχόμενο λαμβάνεται κυριολεκτικά.
Αυτό μοιάζει με συμβολοσειρές σε μονά εισαγωγικά.

```bash
cat << 'EOF'
The value of $HOME is not expanded here.
The result of $(date) is not executed.
Two plus two is calculated by $((2 + 2))
EOF
```

Έξοδος:

```plaintext
The value of $HOME is not expanded here.
The result of $(date) is not executed.
Two plus two is calculated by $((2 + 2))
```

### Αφαίρεση αρχικών στηλοθετών

Αν χρησιμοποιήσεις το `<<-` (με παύλα στο τέλος) αντί για το `<<`, το Bash θα αφαιρέσει τυχόν αρχικούς _χαρακτήρες στηλοθέτη_ από κάθε γραμμή του heredoc.
Αυτό είναι χρήσιμο για να εσοχάσεις το περιεχόμενο του heredoc μέσα στο σενάριό σου χωρίς να επηρεάσεις την έξοδο.

```bash
# Note, the leading whitespace is tab characters only, not spaces!
# The ending delimiter can have leading tabs as well.
cat <<- END
	This line has 1 leading tab.
	  This line has a leading tab and some spaces.
		This line has 2 leading tabs.
	END
```

Η έξοδος εκτυπώνεται με όλους τους αρχικούς στηλοθέτες αφαιρεμένους:

```plaintext
This line has 1 leading tab.
  This line has a leading tab and some spaces.
This line has 2 leading tabs.
```

~~~~exercism/caution
Ο συγγραφέας δεν συνιστά αυτή τη χρήση.
Αν και μπορεί να βελτιώσει την αναγνωσιμότητα του σεναρίου,

1. είναι εύκολο να αντικαταστήσεις κατά λάθος τους χαρακτήρες στηλοθέτη με κενά (ο επεξεργαστής σου μπορεί να το κάνει αυτόματα), και 
1. είναι δύσκολο να ξεχωρίσεις τη διαφορά ανάμεσα σε κενά και στηλοθέτες.
~~~~

## Πότε να χρησιμοποιείς here documents

* Πολυγραμμική είσοδος: όταν χρειάζεται να δώσεις πολλές γραμμές κειμένου σε μια εντολή.
* Αρχεία ρυθμίσεων: ενσωμάτωση μικρών αποσπασμάτων ρυθμίσεων μέσα σε ένα σενάριο.
* Παραγωγή κώδικα: δημιουργία κώδικα επί τόπου μέσα σε ένα σενάριο.
* Σενάρια αλληλεπίδρασης: προσομοίωση εισόδου χρήστη για διαδραστικά προγράμματα.
* Αποφυγή εξωτερικών αρχείων: όταν θέλεις να αποφύγεις τη δημιουργία προσωρινών αρχείων.

Μια τυπική χρήση μπορεί να είναι η παροχή κάποιου κειμένου βοήθειας:

```bash
#!/usr/bin/env bash

usage() {
    cat << END_USAGE
Refresh database tables.

usage: ${0##*/} [-h|--help] [-A|--no-archive]

where: --no-archive flag will _skip_ the archive jobs
END_USAGE
}

# ... parsing command line options here ...

if [[ $flag_help == "true" ]]; then
  usage
  exit 0
fi
```

## Πιθανά μειονεκτήματα

* Τα μεγάλα ενσωματωμένα έγγραφα μπορούν να κάνουν τον κώδικά σου δυσανάγνωστο.
  Μπορεί να είναι καλύτερο να κάνεις deploy το σενάριό σου με την τεκμηρίωση σε ξεχωριστά αρχεία.
* Τα here documents μπορούν να διακόψουν τη ροή του κώδικα.
  Μπορεί να βρίσκεσαι σε ένα βαθιά εμφωλευμένο τμήμα κώδικα όταν θέλεις να περάσεις κάποιο κείμενο σε ένα πρόγραμμα.
  Η εσοχή του heredoc μπορεί να φαίνεται παράταιρη σε σύγκριση με τον κώδικα γύρω του.

## Here strings

Όπως τα here documents, τα _here strings_ (ή "herestrings") παρέχουν είσοδο σε μια εντολή.
Ωστόσο, ενώ τα heredocs δίνονται ως ένα μπλοκ κειμένου, τα herestrings δίνονται ως μία μόνο συμβολοσειρά κειμένου.
Τα here strings χρησιμοποιούν τη σύνταξη `<<< "text"`.

```bash
tr 'a-z' 'A-Z' <<< "upper case this string"
```

Έξοδος:

```plaintext
UPPER CASE THIS STRING
```

Σε αντίθεση με τα heredocs, δεν απαιτείται καταληκτικός οριοθέτης.

### Γιατί να χρησιμοποιήσεις here strings;

Μπορεί να χρησιμοποιηθεί ένα pipeline αντί για ένα here string:

```bash
echo "upper case this string" | tr 'a-z' 'A-Z'
```

Γιατί, λοιπόν, να χρησιμοποιήσεις ένα here string;

Σκέψου την περίπτωση όπου παίρνεις τη συμβολοσειρά ως έξοδο από έναν υπολογισμό που διαρκεί πολύ και θέλεις να τροφοδοτήσεις το αποτέλεσμα σε δύο ξεχωριστές εντολές.
Χρησιμοποιώντας pipelines, πρέπει να εκτελέσεις τον υπολογισμό δύο φορές:

```bash
some_long_running_calculation | first_command
some_long_running_calculation | second_command
```

Μια πιο αποδοτική προσέγγιση είναι να καταγράψεις την έξοδο του υπολογισμού (χρησιμοποιώντας αντικατάσταση εντολών) και να χρησιμοποιήσεις here strings για να δώσεις είσοδο στις δύο επόμενες εντολές:

```bash
result=$( some_long_running_calculation )
first_command <<< "$result"
second_command <<< "$result"
```

Να μια εφαρμογή αυτού του παραδείγματος στον πραγματικό κόσμο:

* καταγραφή της απόκρισης JSON σε ένα ερώτημα REST API (με σελιδοποίηση),
* παροχή των δεδομένων JSON σε ένα πρόγραμμα jq για να αναλύσει τα αποτελέσματα και να τα γράψει σε ένα αρχείο, και στη συνέχεια
* παροχή των δεδομένων JSON σε ένα άλλο πρόγραμμα jq για να προσδιοριστεί το URL του επόμενου ερωτήματος.

```bash
# initialize the output CSV file
echo "ID,VALUE" > data.csv

url='https://example.com/api/query?page=1'

while true; do
  json=$( curl "$url" )

  # convert the results part of the response into CSV
  jq -r '.results[] | [.id, .value] | @csv' <<< "$json"

  # get the URL for the next page
  url=$( jq -r '.next_url // ""' <<< "$json" )
  if [[ "$url" == "" ]]; then
    break
  fi
done >> data.csv
```

Πρόσεξε τη θέση της ανακατεύθυνσης εξόδου.
Όλη η έξοδος από τον βρόχο `while` θα προστεθεί στο αρχείο `data.csv`.

## Heredocs και herestrings ως ανακατεύθυνση

Επειδή αυτά είναι απλώς μορφές ανακατεύθυνσης, μπορούν να συνδυαστούν με άλλες πράξεις ανακατεύθυνσης:

```bash
cat << END_OF_TEXT > output.txt
This is my important text.
END_OF_TEXT

awk '...' <<< "$my_var" >> result.csv
```

## Σύνοψη

Τα here documents (ή "heredocs") είναι ένας ευέλικτος και βολικός τρόπος να διαχειρίζεσαι πολυγραμμική είσοδο σε σενάρια Bash.
Απλοποιούν τη διαδικασία ενσωμάτωσης κειμένου και δεδομένων απευθείας μέσα στα σενάριά σου, κάνοντάς τα πιο αυτόνομα και πιο ευανάγνωστα.

Τα here strings (ή "herestrings") μοιάζουν με τα here documents, αλλά προσφέρουν απλούστερη και πιο δυναμική σύνταξη.
