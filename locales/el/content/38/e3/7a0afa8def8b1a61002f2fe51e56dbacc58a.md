# Εργαλεία


~~~~exercism/note

Αυτή είναι μια συλλογή εργαλείων που είναι δημοφιλή στην κοινότητά μας.
Δεν έχει σκοπό να είναι δεσμευτική ούτε εξαντλητική.
Πιστεύουμε ότι αυτά τα εργαλεία κάνουν καλά τη δουλειά τους, αλλά σίγουρα υπάρχουν και άλλα που είναι εξίσου καλά.
Αν έχεις να προτείνεις κάποιον επεξεργαστή, IDE, εργαλείο ή πρόσθετο, σε ενθαρρύνουμε να το προσθέσεις σε αυτό το έγγραφο.
Μπορείς να προτείνεις αλλαγές ανοίγοντας ένα νήμα στο [forum][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Περιβάλλοντα](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Περιτύλιγμα εικονικού περιβάλλοντος](#virtual-environment-wrapper)
- [Επεξεργαστές κειμένου και IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python για Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


Πριν ξεκινήσεις να εξερευνάς, βεβαιώσου ότι έχεις εγκαταστήσει μια πρόσφατη έκδοση της Python.
Η διαδικτυακή πλατφόρμα του Exercism υποστηρίζει αυτή τη στιγμή `Python 3.11 - 3.15.2` (_ασκήσεις και τεστ_) και `Python 3.15.2` (_εργαλεία_).
Ο διαδικτυακός μας test runner χρησιμοποιεί αυτή τη στιγμή `pytest 9.2.0`.
Ο διαδικτυακός μας analyzer χρησιμοποιεί `pylint 4.1.5`.
Αν χρησιμοποιήσεις διαφορετικές εκδόσεις των `Python`, `pytest` ή `pylint` τοπικά, μπορεί να πάρεις διαφορετικά αποτελέσματα από ό,τι στην ιστοσελίδα.
Για περισσότερες πληροφορίες, δες το [Installing Python locally][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Εικονικά Περιβάλλοντα

Τα εικονικά περιβάλλοντα της Python προσφέρουν ελαφριά απομόνωση χρόνου εκτέλεσης και πακέτων.
 Μπορούν να σε βοηθήσουν να οργανώσεις τα έργα σου, κρατώντας τα πακέτα Python που εγκαθιστάς συγκεντρωμένα μέσα σε έναν συγκεκριμένο κατάλογο περιβάλλοντος.
Διαφορετικά περιβάλλοντα μπορούν να περιέχουν διαφορετικές εκδόσεις του χρόνου εκτέλεσης της Python μαζί με τις εξαρτήσεις κάποιου έργου ή βιβλιοθήκης.
Αυτό βοηθά να αποφύγεις bugs και ασυμβατότητες που προκαλούνται όταν αναβαθμίζεις μια βιβλιοθήκη για ένα έργο και αυτό "σπάει" μια εξάρτηση σε ένα άλλο.

Υπάρχουν πολλά εργαλεία *εικονικών περιβαλλόντων* και *παρόμοια με εικονικά περιβάλλοντα* σε χρήση σήμερα, καθώς και ένα αυξανόμενο κίνημα που προτιμά τα [inline script metadata][PEP723], τα [dev containers][dev containers] ή το [docker][docker] αντί για εικονικά περιβάλλοντα.
Είναι σημαντικό να δοκιμάσεις διαφορετικές στρατηγικές και να βρεις αυτή που ταιριάζει στο στυλ ανάπτυξης και στις ανάγκες του έργου σου.
Μην υποθέσεις ότι οι στρατηγικές εδώ ταιριάζουν σε όλους ή ότι είναι οι μόνες επιλογές σου.
Για μια πιο γενική επισκόπηση εργαλείων που δεν καλύπτονται εδώ, ρίξε μια ματιά σε [αυτή την ανάρτηση ιστολογίου του Bas Nijholt][bas nihholt] και μείνε περίεργος.


Υπάρχουν τρία βασικά εργαλεία *εικονικών περιβαλλόντων* που θα καλύψουμε εδώ: η [`venv`][venv] της βασικής βιβλιοθήκης της Python, το [`conda env`][condaenv] τρίτου κατασκευαστή, που χρησιμοποιεί τον διαχειριστή πακέτων [`conda`][conda] και (_συνήθως_) τη διανομή Anaconda της Python, και το [`uv`][uv], ο αντικαταστάτης των `pip` + `venv` τρίτου κατασκευαστή.
Και τα τρία είναι αρκετά απλά στη χρήση ή/και την εγκατάσταση.

Επιπλέον, τα [`PyEnv`][pyenv], [`Poetry`][poetry] και [virtualenvwrapper][virtualenvwrapper] είναι εργαλεία που μπορούν να σε βοηθήσουν να διαχειρίζεσαι πολλαπλές εκδόσεις της Python και πολλαπλά περιβάλλοντα Python στον ίδιο υπολογιστή.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Δημιουργία εικονικού περιβάλλοντος με `venv`

Για να δημιουργήσεις ένα εικονικό περιβάλλον με τη `venv`, κάνε `cd` στον κατάλογο όπου θέλεις να αποθηκεύεις τα περιβάλλοντά σου.
Αυτός θα πρέπει να είναι ένας κατάλογος **ξεχωριστός από** τον κώδικα του έργου σου και ένας που **δεν** θα προσθέσεις στον έλεγχο εκδόσεων.
Στη συνέχεια, τρέξε την εντολή `venv` με το όνομα του φακέλου όπου θέλεις να αποθηκεύσεις αυτό το συγκεκριμένο **περιβάλλον**.
Η συνηθισμένη σύμβαση είναι να ονομάζεις αυτόν τον φάκελο `<project-name-here>_venv`:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Για να ενεργοποιήσεις το εικονικό περιβάλλον, τρέξε την παρακάτω εντολή:

```powershell
PS> .\{name_of_virtual_env}\Scripts\activate.bat
(venv) PS> _
```

<br>

#### Linux/MacOS

```bash
$ python3 -m venv {name_of_virtualenv}
created virtual environment ... in 8568ms
```

Για να ενεργοποιήσεις το εικονικό περιβάλλον, τρέξε την παρακάτω εντολή:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Μόλις ενεργοποιηθεί μια `venv`, μπορείς να τρέξεις εντολές `pip` για εγκατάσταση πακέτων "μέσα" στο περιβάλλον.
Τα εγκατεστημένα πακέτα θα συσχετιστούν με την έκδοση Python της `venv` και θα βρίσκονται μέσα στο `{name_of_virtual_env}/lib`.

Η _απενεργοποίηση_ ενός εικονικού περιβάλλοντος γίνεται καλώντας το σενάριο `deactivate`, που βρίσκεται στον ίδιο κατάλογο με το `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Δημιουργία εικονικού περιβάλλοντος με `conda`

*Η τελευταία έκδοση της `conda` μπορεί να εγκατασταθεί μέσω του [miniconda][miniconda].*
Αυτό το [cheatsheet της `conda`][conda-cheatsheet] είναι πολύ χρήσιμο, όπως και τα [έγγραφα της `conda`][conda-docs].

Αρχικά δημιουργήθηκε ως διαχειριστής πακέτων Python για τη δημοφιλή [`Anaconda distribution`][anaconda] της "επιστημονικής Python", αλλά αργότερα η `conda` γενικεύτηκε και επεκτάθηκε.
Τα περιβάλλοντα conda είναι παρόμοια με τις `venv`, με βασική διαφορά ότι η conda μπορεί να δημιουργήσει εικονικά περιβάλλοντα και να εγκαταστήσει πακέτα για πολλές άλλες γλώσσες προγραμματισμού εκτός από την Python.

Οι γλώσσες που υποστηρίζει η conda περιλαμβάνουν τις `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` και άλλες.
Για μια σύγκριση των εντολών της conda έναντι της venv, δες την [αναφορά εντολών][conda command ref] της conda.

<br>

#### MacOS/Linux

Για να δημιουργήσεις ένα περιβάλλον `conda`, πληκτρολόγησε τα παρακάτω, αντικαθιστώντας το `{name of environment}` με το όνομα που θέλεις και το `python={version}` με την έκδοση Python που θέλεις.
Μπορείς να προσθέσεις μετά όποια επιπλέον πακέτα θέλεις να εγκαταστήσεις μέσα στο περιβάλλον:

```bash
$ conda create --name {name of environment} python={version} "pytest>9.0" pylint
...

## Package Plan ##

  environment location: /usr/local/anaconda3/envs/test_env

  added / updated specs:
    - pylint
    - pytest[version='>9.0']
    - python=3.15.2


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    astroid-4.4.1             |  py315h2ec42d9_0           364 KB  conda-forge
    dill-0.4.1                 |     pyhd8ed1ab_0          62 KB  conda-forge
    ....
    additional packages here
    ....
    ------------------------------------------------------------
                                           Total:        21.8 MB

Proceed ([y]/n)? y

Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use
#
#     $ conda activate test_env
#
# To deactivate an active environment, use
#
#     $ conda deactivate
```

<br>

#### Windows

Η δημιουργία ενός περιβάλλοντος `conda` στα Windows χρησιμοποιεί τις ίδιες γενικές εντολές με το Linux/MacOS.
Ωστόσο, συνιστάται να χρησιμοποιήσεις τα τερματικά `cmd` ή `powershell` της Anaconda αντί να προσθέσεις την `conda` στη διαδρομή σου:

```powershell
(base) PS C:\Users\foobar> conda create --name {name_of_environment} python={version} "pytest>6" pylint
...

Collecting package metadata (current_repodata.json): done
Solving environment: done

## Package Plan ##

  environment location: C:\ProgramData\Anaconda3\envs\test_env

  added / updated specs:
    - pylint
    - pytest[version='>9.0']
    - python=3.15.2


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    astroid-4.4.1              |  py315h5588dad_0         364 KB  conda-forge
    attrs-21.4.0               |     pyhd8ed1ab_0          49 KB  conda-forge
    bzip2-1.0.8                |       h8ffe710_4         149 KB  conda-forge
    ...
    additional packages here
    ...
    ------------------------------------------------------------
                                           Total:        37.5 MB

Proceed ([y]/n)? y
...
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use
#
#     $ conda activate test_env
#
# To deactivate an active environment, use
#
#     $ conda deactivate
```

<br>

### <a name="uv">UV

Αυτή είναι η τεκμηρίωση του `uv` για τα έργα: [Εργασία σε έργα με το uv][uv-working-on-projects]

Το `uv` είναι ένα εργαλείο διαχείρισης πακέτων και έργων Python από την [Astral][astral], γραμμένο σε [Rust][rust programming language].
Σχεδιάστηκε για να αντικαταστήσει τα `pip`, `venv`, `poetry` και άλλα εργαλεία συσκευασίας/διαχείρισης εξαρτήσεων της Python.
Σε αντίθεση με τη `Conda` ή τη `Mamba`, το `uv` είναι ειδικευμένο/προσαρμοσμένο μόνο στην Python.
 Ωστόσο, το `uv` υποστηρίζει τη δημιουργία αρθρωμάτων επέκτασης της Python γραμμένων σε άλλες γλώσσες, όπως η Fortran.
Η Astral είναι επίσης η εταιρεία πίσω από το δημοφιλές linter [Ruff][ruff] και το [TY][ty], έναν στατικό ελεγκτή τύπων για τα type hints της Python, και τα δύο γραμμένα σε Rust.


Αντί να μπούμε σε λεπτομέρειες εδώ, η [τεκμηρίωση του UV][uv documentation] είναι η καλύτερη πηγή σου για εγκατάσταση και ρύθμιση.

### <a name="virtual-environment-wrapper">Περιτύλιγμα εικονικού περιβάλλοντος

Έγγραφα και υπόβαθρο: [virtualenvwrapper][virtualenvwrapper].

Το πακέτο `virtualenvwrapper` λειτουργεί πάνω από τη `venv` για να διαχειρίζεται όλα τα εικονικά περιβάλλοντά σου σε ένα σημείο.
 Μπορείς να δημιουργείς, να αντιγράφεις, να διαγράφεις και να εναλλάσσεσαι μεταξύ περιβαλλόντων με εντολές τύπου Linux, όπως `lsvirtualenv` (_για να εμφανίσεις τα περιβάλλοντα_) και `mkvirtualenv` (_για να δημιουργήσεις ένα περιβάλλον_).
  Επιτρέπει επίσης να προσθέτεις επιπλέον εργαλεία διαχείρισης μέσω επεκτάσεων.
  Μπορείς ακόμη και να δημιουργήσεις τις δικές σου επεκτάσεις για το εργαλείο, ακολουθώντας [αυτό το σεμινάριο][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

Το `pyenv` είναι το fork για Python των δημοφιλών εργαλείων `rbenv`/`ruby-build`, τροποποιημένο για την Python.
Είναι ουσιαστικά ένα σύνολο σεναρίων και shims που επιτρέπουν τον ορισμό εκδόσεων Python τόσο σε καθολικό επίπεδο όσο και σε επίπεδο χρήστη.
Προσπαθεί να ακολουθεί την παράδοση του Unix: ένα εργαλείο ενός σκοπού, διακριτικό, που κάνει καλά ένα πράγμα.

Το `pyenv` και τα έγγραφά του βρίσκονται στο [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Επεξεργαστές κειμένου και IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

Το [Visual studio code (VS Code)][vscode] είναι ένας δωρεάν επεξεργαστής κώδικα από τη Microsoft.
Περιλαμβάνει εξαιρετική υποστήριξη τόσο για [εικονικά περιβάλλοντα/περιβάλλοντα conda][virtual environments in vscode] όσο και για το [`docker`][docker in vscode] (_μέσω του [πρόσθετου docker][vs code docker plugin]_) και μπορεί να επεκταθεί με πολλά διαφορετικά πρόσθετα για [τεστ][python testing in vscode], [linting][linting python in vscode], [μορφοποίηση][formatting python in vscode] και [ανάπτυξη ιστού][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python για VS Code

_Αναγνωριστικό επέκτασης: ms-python.python_

![Κεφαλίδα επέκτασης Python στο VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Η επέκταση Python της Microsoft είναι η επίσημη επέκταση Python της Microsoft για το VS Code και συνιστάται ανεπιφύλακτα.
Έχει ένα ευρύ φάσμα δυνατοτήτων, όπως διαχείριση περιβαλλόντων, διαχείριση τεστ, linting και debugging.
Από [την τελευταία έκδοση][vs code python latest release] και μετά, η εγκατάσταση της επέκτασης MS Python κατεβάζει επίσης το [pylance][vs code pylance] (_ένα δημοφιλές πακέτο για linting και επικύρωση κώδικα Python_), τον [Python Debugger][python-debugger] και τα [Python Environments][python-environments].
(Για εργασία με Jupyter Notebooks, πρέπει να εγκατασταθεί και η επέκταση [Jupyter][vs code jupyter].)

- Ένα σεμινάριο εγκατάστασης είναι διαθέσιμο [εδώ][python extension setup tutorial] και η [αναφορά ρυθμίσεων][vs code python settings reference] είναι πολύ χρήσιμη.
- Πληροφορίες για τη ρύθμιση εκδόσεων Python και την εργασία με εικονικά περιβάλλοντα υπάρχουν [εδώ][virtual environments in vscode].
- Πληροφορίες για τη ρύθμιση και τη χρήση των unittest και pytest στο VS Code υπάρχουν [εδώ][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

Το [PyCharm][pycharm download] είναι ένα `IDE` (_Ολοκληρωμένο Περιβάλλον Ανάπτυξης_) που έχει φτιάξει η [JetBrains][jetbrains].
 Είναι φτιαγμένο ειδικά για την Python και είναι δημοφιλές στους επαγγελματίες .
 Όπως το VS Code, μπορεί να επεκταθεί με διάφορα επί πληρωμή και δωρεάν πρόσθετα, θέματα και μορφοποιητές.
 Η επί πληρωμή έκδοση υποστηρίζει επίσης [ανάπτυξη Django][pycharm django dev], [ανάπτυξη με Docker][pycharm docker] και [ενσωμάτωση βάσεων δεδομένων][pycharm database tools].

- Πληροφορίες για τη ρύθμιση εκδόσεων Python υπάρχουν στη [διαμόρφωση ενός Python Interpreter][pycharm interpreter config] και στη [διαμόρφωση εικονικού περιβάλλοντος][pycharm config venv].

#### Pycharm και Pytest

  - Τα βήματα για τη ρύθμιση του pytest με το pycharm υπάρχουν [εδώ][pycharm pytest docs].
  - Το Pycharm χρησιμοποιεί από προεπιλογή το `unittest`, οπότε πρέπει να έχεις εγκαταστήσει το `pytest` στο περιβάλλον που χρησιμοποιείς με το pycharm (_δες τα έγγραφα για τον interpreter και το περιβάλλον παραπάνω_) και μετά να δείξεις στο pycharm πού βρίσκεται.
  - Η [εκτέλεση τεστ][pycharm gui running tests] απευθείας από το GUI είναι πραγματικά εύκολη, αλλά μην ξεχάσεις να ρίξεις μια καλή ματιά στις υποκείμενες [παραμέτρους του pytest][extra-arguments-pytest], ώστε να το ρυθμίσεις όπως θέλεις.
  - Γενική τεκμηρίωση για την εκτέλεση τεστ και το debugging στο pycharm υπάρχει [εδώ][pycharm run tests].
  - Πρόσθετα εργαλεία και οδηγίες για το debugging υπάρχουν [εδώ][pycharm debugging tools].
    -  **προειδοποίηση**:  Το πρόσθετο `coverage` για το `pytest` θα χαλάσει τον debugger του pycharm.
       Δες το [run/debug configuration: pytest][pycharm debug configuration] για περισσότερες πληροφορίες.

<br>

### <a name="spyder-ide">Spyder IDE

Το [Spyder][spyder-ide] είναι ένα δωρεάν IDE Python ανοιχτού κώδικα, cross-platform, φτιαγμένο για την επιστημονική κοινότητα.
Συνήθως περιλαμβάνεται στη διανομή Anaconda της Python, αλλά μπορεί να [εγκατασταθεί μόνο του][spyder standalone installers] και να χρησιμοποιηθεί με οποιαδήποτε έκδοση Python.
Συνιστούμε μια αυτόνομη εγκατάσταση για μέγιστη ευελιξία και για να μην υπάρχουν συγκρούσεις πακέτων.

Το Spyder υποστηρίζει πλήρως περιβάλλοντα `venv` και `conda`.
Περιλαμβάνει ένα ενσωματωμένο διαδραστικό τερματικό [IPython][ipython], έναν διαδραστικό debugger και πλούσια υποστήριξη για γραφήματα και εξερεύνηση δεδομένων μέσα στον επεξεργαστή.
Ενσωματώσεις με [Jupyter Notebooks][spyder notebook plugin] και [εργαλεία για τεστ][spyder unittest plugin] παρέχονται μέσω πρόσθετων που αναπτύσσει η κοινότητα.
Μπορείς επίσης να γράψεις [δικά σου πρόσθετα][writing spyder plugins], χρησιμοποιώντας το API του Spyder.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">οδηγός εγκατάστασης</a></summary>

  - [Αυτόνομοι εγκαταστάτες][spyder standalone installers]
  - [Εναλλακτικές μέθοδοι εγκατάστασης][spyder alternate installation]
  - [Σημειώσεις για την αναβάθμιση του Spyder][spyder updating install]
  - [Οδηγός αντιμετώπισης προβλημάτων][spyder troubleshooting guide] του Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">οδηγός γρήγορης εκκίνησης</a></summary>

  - [Βίντεο με τα πρώτα βήματα][spyder first steps]
  - [Εκτέλεση μέσω Anaconda][spyder with Anaconda]
  - [Δημιουργία περιβάλλοντος conda μόνο για το Spyder][spyder conda env]

  </details>

- [Συχνές ερωτήσεις][spyder faq] του Spyder
- Ρύθμιση [εκδόσεων/εικονικών περιβαλλόντων][spyder environments] Python στο Spyder
- Ρύθμιση του Spyder για την εκτέλεση τεστ `unittest` και `pytest` μέσω του [spyder unittest plugin][spyder unittest plugin]
- Επιπλέον [πρόσθετα του spyder][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

Το [Emacs][emacs] είναι ένα δωρεάν, ανοιχτού κώδικα και εξαιρετικά προσαρμόσιμο πρόγραμμα επεξεργασίας κειμένου, γραμμένο σε Lisp.
Ένας εξαιρετικός [οδηγός εγκατάστασης και ρύθμισης][emacs setup at real python] είναι διαθέσιμος στο Real Python.

- Το [Emacs Wiki][emacs wiki python programming] έχει επίσης έναν καλό οδηγό για προγραμματισμό σε Python με το Emacs.
- Το [Full Stack Python][emacs at fullstack python] συγκεντρώνει επίσης χρήσιμες πληροφορίες και συνδέσμους για να ξεκινήσεις με το Emacs.

<br>

### <a name="vim"></a>Vim

Το [Vim][vimdotorg] είναι μια δωρεάν και "βελτιωμένη" έκδοση του τυπικού επεξεργαστή κειμένου `vi` του Unix.
Είναι διαθέσιμο σε μεγάλη ποικιλία λειτουργικών συστημάτων και εκδόσεων Linux/Unix.
Ένας εξαιρετικός [οδηγός εγκατάστασης και ρύθμισης][vim setup at real python] είναι διαθέσιμος στο Real Python, και βολικά cheat sheets υπάρχουν στα [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] και [rtorr][rtorr vim cheat sheet].


Ακόμη κι αν αποφασίσεις ότι η επεξεργασία κώδικα Python στο `vim` δεν είναι για σένα, συνιστάται να εξοικειωθείς με ένα βασικό σύνολο εντολών.
Το `vim` ή το `vi` είναι συχνά ο "βασικός" ή "προεπιλεγμένος" επεξεργαστής κειμένου σε διανομές Linux και Unix και είναι ο προεπιλεγμένος επεξεργαστής για τα μηνύματα commit του `git` (_μεταξύ άλλων_) σε αυτά τα συστήματα.
Είναι πολύ πιθανό να βρεθείς σε ένα σύστημα *nix να χρειάζεται να επεξεργαστείς ένα αρχείο ρυθμίσεων με μόνο το `vi` διαθέσιμο, οπότε το να ξέρεις πώς να [βγεις από το vim][how do I quit vim] είναι (_τουλάχιστον_) καλή αυτοάμυνα.

<br>

### <a name="spacemacs"></a>Spacemacs

Το [Spacemacs][spacemacs] (_[αποθετήριο στο github][spacemacs github repo]_) είναι μια δωρεάν διανομή του Emacs, καθοδηγούμενη από την κοινότητα, που συνδυάζει λειτουργίες τόσο του Emacs όσο και του Vim.

- Η επίσημη τεκμηρίωση βρίσκεται [εδώ][spacemacs official docs].
- Αυτός ο [οδηγός][opensource spacemacs guide] στο opensource δίνει μια γρήγορη επισκόπηση των επιλογών εγκατάστασης και ρύθμισης.
- Το [python layer][spacemacs python layer] του spacemacs προσθέτει λειτουργίες για τεστ, linting, διαχείριση περιβαλλόντων και μορφοποίηση κώδικα.

<br>

### <a name="sublime-text"></a>Sublime text

Το [Sublime text][sublime text 4] είναι ένας επί πληρωμή επεξεργαστής κειμένου για προγραμματισμό, από τη *Sublime HQ Pty Ltd*.
Μοιάζει με το [VS Code](#visual-studio-code), με πολλά [πακέτα και πρόσθετα][sublime package control] για προσαρμογή.
Μπορείς επίσης να [αναπτύξεις δικά σου πρόσθετα][sublime plugin development] για τον επεξεργαστή, χρησιμοποιώντας Python.

- [Αγορά και εγκατάσταση][sublime purchasing and installing] του Sublime.
- [Τεκμηρίωση][sublime official docs] και [τεκμηρίωση υποστήριξης][sublime support docs] του Sublime.
- [Τεκμηρίωση της κοινότητας][sublime community docs] του Sublime.
- Το Full Stack Python έχει έναν εξαιρετικό οδηγό για το [Sublime Text][sublime at fullstack python], με πολλούς συνδέσμους προς σεμινάρια.
- Το Real Python προσφέρει επίσης έναν εξαιρετικό οδηγό για τη [ρύθμιση του Sublime Text 3][sublime text at real python].
- Το έργο Chromium έχει επίσης οδηγίες [ρύθμισης και χρήσης][sublime chromium setup].

[Installing Python locally]: https://exercism.org/docs/tracks/Python/installation
[PEP723]: https://packaging.python.org/en/latest/specifications/inline-script-metadata/#inline-script-metadata
[anaconda]: https://www.anaconda.com/products/individual
[astral]: https://astral.sh/about
[bas nihholt]: https://www.nijho.lt/post/python-environments/
[conda command ref]: https://docs.conda.io/projects/conda/en/stable/commands/index.html#conda-vs-pip-vs-virtualenv-commands
[conda-cheatsheet]:  https://docs.conda.io/projects/conda/en/stable/user-guide/cheatsheet.html
[conda-docs]: https://docs.conda.io/projects/conda/en/stable/user-guide/
[conda]: https://docs.conda.io/projects/conda/en/stable/index.html
[condaenv]: https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-environments.html
[dev containers]: https://andypickup.com/developing-in-python-with-dev-containers-part-1-setup-f1aeb89cbfed
[docker in vscode]: https://code.visualstudio.com/docs/containers/overview
[docker]: https://www.docker.com/blog/containerized-python-development-part-1/
[emacs at fullstack python]: https://www.fullstackpython.com/emacs.html
[emacs setup at real python]: https://realpython.com/emacs-the-best-python-editor
[emacs wiki python programming]: https://www.emacswiki.org/emacs/PythonProgrammingInEmacs
[emacs]: https://www.gnu.org/software/emacs/
[extra-arguments-pytest]: https://exercism.org/docs/tracks/python/tests#h-extra-arguments
[formatting python in vscode]: https://code.visualstudio.com/docs/python/formatting
[glump vim cheatsheet]: https://www.glump.net/_media/howto/desktop/vim-graphical-cheat-sheet-and-tutorial/vi-vim-cheat-sheet-and-tutorial.pdf
[how do I quit vim]: https://stackoverflow.com/questions/11828270/how-do-i-exit-vim
[ipython]: https://ipython.org/
[jetbrains]: https://www.jetbrains.com/
[linting python in vscode]: https://code.visualstudio.com/docs/python/linting
[miniconda]: https://www.anaconda.com/docs/getting-started/miniconda/system-requirements
[opensource spacemacs guide]: https://opensource.com/article/19/12/spacemacs
[poetry]: https://github.com/python-poetry/poetry
[pycharm config venv]: https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html
[pycharm database tools]: https://www.jetbrains.com/help/pycharm/relational-databases.html
[pycharm debug configuration]: https://www.jetbrains.com/help/pycharm/run-debug-configuration-py-test.html
[pycharm debugging tools]: https://www.jetbrains.com/help/pycharm/debugging-code.html
[pycharm django dev]: https://www.jetbrains.com/help/pycharm/django-support7.html
[pycharm docker]: https://www.jetbrains.com/help/pycharm/docker.html
[pycharm download]: https://www.jetbrains.com/pycharm/download/
[pycharm gui running tests]: https://www.jetbrains.com/help/pycharm/pytest.html#run-pytest-test
[pycharm interpreter config]: https://www.jetbrains.com/help/pycharm/configuring-python-interpreter.html
[pycharm pytest docs]: https://www.jetbrains.com/help/pycharm/pytest.html
[pycharm run tests]: https://www.jetbrains.com/help/pycharm/performing-tests.html
[pyenv on github]: https://github.com/pyenv/pyenv
[pyenv]: https://github.com/pyenv/pyenv
[python extension setup tutorial]: https://code.visualstudio.com/docs/python/python-tutorial
[python testing in vscode]: https://code.visualstudio.com/docs/python/testing
[python web dev in vscode]: https://code.visualstudio.com/docs/python/tutorial-django
[python-debugger]: https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy
[python-environments]: https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-python-envs
[rtorr vim cheat sheet]: https://vim.rtorr.com/
[ruff]: https://docs.astral.sh/ruff/
[rust programming language]: https://rust-lang.org/
[spacemacs github repo]: https://github.com/syl20bnr/spacemacs
[spacemacs official docs]: https://github.com/syl20bnr/spacemacs#documentation
[spacemacs python layer]: https://www.spacemacs.org/layers/+lang/python/README.html
[spacemacs]: https://www.spacemacs.org/
[spyder alternate installation]: https://docs.spyder-ide.org/current/installation.html#alternative-methods
[spyder conda env]: https://docs.spyder-ide.org/current/installation.html#new-conda-environment
[spyder environments]: https://docs.spyder-ide.org/6/faq.html#using-existing-environment
[spyder faq]: https://docs.spyder-ide.org/6/faq.html
[spyder first steps]: https://docs.spyder-ide.org/current/videos/first-steps-with-spyder.html
[spyder notebook plugin]: https://github.com/spyder-ide/spyder-notebook
[spyder plugins list]: https://docs.spyder-ide.org/6/faq.html#using-plugins
[spyder standalone installers]: https://docs.spyder-ide.org/current/installation.html#standalone-installers
[spyder troubleshooting guide]: https://github.com/spyder-ide/spyder/wiki/Troubleshooting-Guide-and-FAQ
[spyder unittest plugin]: https://github.com/spyder-ide/spyder-unittest
[spyder updating install]: https://docs.spyder-ide.org/current/installation.html#updating-spyder
[spyder with Anaconda]: https://docs.spyder-ide.org/current/installation.html#anaconda
[spyder-ide]: https://www.spyder-ide.org/
[sublime at fullstack python]: https://www.fullstackpython.com/sublime-text.html
[sublime chromium setup]: https://chromium.googlesource.com/chromium/src.git/+/HEAD/docs/sublime_ide.md
[sublime community docs]: https://docs.sublimetext.io/
[sublime official docs]: https://www.sublimetext.com/docs/index.html
[sublime package control]: https://packagecontrol.io/
[sublime plugin development]: https://docs.sublimetext.io/guide/extensibility/plugins/
[sublime purchasing and installing]: https://www.sublimetext.com/download
[sublime support docs]: https://www.sublimetext.com/support
[sublime text 4]: https://www.sublimetext.com/
[sublime text at real python]: https://realpython.com/setting-up-sublime-text-3-for-full-stack-python-development/
[ty]: https://docs.astral.sh/ty/
[uv documentation]: https://docs.astral.sh/uv/getting-started/
[uv-working-on-projects]: https://docs.astral.sh/uv/guides/projects/#working-on-projects
[uv]: https://github.com/astral-sh/uv
[venv wrapper tutorial]: https://virtualenvwrapper.readthedocs.io/en/stable/plugins.html#extending-virtualenvwrapper
[venv]: https://docs.python.org/3/tutorial/venv.html
[vim cheat sheet]: https://vimsheet.com/
[vim setup at real python]: https://realpython.com/vim-and-python-a-match-made-in-heaven/
[vimdotorg]: https://glump.net/howto/desktop/vim-graphical-cheat-sheet-and-tutorial/vi-vim-cheat-sheet-and-tutorial.pdf
[virtual environments in vscode]: https://code.visualstudio.com/docs/python/environments
[virtualenvwrapper]: https://virtualenvwrapper.readthedocs.io/en/stable/
[vs code docker plugin]: https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
[vs code jupyter]: https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter
[vs code pylance]: https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance
[vs code python latest release]: https://marketplace.visualstudio.com/items?itemName=ms-python.python
[vs code python settings reference]: https://code.visualstudio.com/docs/python/settings-reference
[vscode]: https://code.visualstudio.com/
[writing spyder plugins]: https://docs.spyder-ide.org/current/workshops/plugin-development.html