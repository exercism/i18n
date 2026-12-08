# Tools


~~~~exercism/note

Dies ist eine Sammlung von Tools, die in unserer Community beliebt sind.
Sie soll weder als Vorschrift noch als vollständig gelten.
Wir finden, dass diese Tools ihre Aufgabe gut erfüllen, aber es gibt ganz sicher auch andere gute Tools.
Wenn du eine Empfehlung für einen Editor, eine IDE, ein Tool oder ein Plug-in hast, füge sie diesem Dokument hinzu.
Du kannst Änderungen vorschlagen, indem du einen Thread in unserem [Forum][forum] eröffnest.

[forum]: https://forum.exercism.org
~~~~

---

- [Umgebungen](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Wrapper für virtuelle Umgebungen](#virtual-environment-wrapper)
- [Editoren und IDEs](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python für Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


Bevor du loslegst, stelle sicher, dass du eine aktuelle Version von Python installiert hast.
Die Exercism-Webplattform unterstützt derzeit `Python 3.11 - 3.15.2` (_Übungen und Tests_) und `Python 3.15.2` (_Tooling_).
Unser Online-Test-Runner verwendet derzeit `pytest 9.2.0`.
Unser Online-Analyzer verwendet `pylint 4.1.5`.
Wenn du lokal andere Versionen von `Python`, `pytest` oder `pylint` verwendest, kann das zu anderen Ergebnissen führen als auf der Website.
Weitere Informationen findest du unter [Python lokal installieren][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Virtuelle Umgebungen

Virtuelle Umgebungen in Python bieten eine leichtgewichtige Isolierung von Laufzeitumgebung und Paketen.
 Sie helfen dir, deine Projekte zu organisieren, indem sie die von dir installierten Python-Pakete in einem bestimmten Umgebungsverzeichnis bündeln.
Verschiedene Umgebungen können unterschiedliche Versionen der Python-Laufzeit samt der Abhängigkeiten eines Projekts oder einer Bibliothek enthalten.
So vermeidest du Fehler und Inkompatibilitäten, die entstehen, wenn du eine Bibliothek für ein Projekt aktualisierst und dadurch eine Abhängigkeit in einem anderen Projekt „kaputt machst“.

Es gibt heute viele Tools für *virtuelle Umgebungen* und *ähnliche Tools*, und eine wachsende Bewegung, statt virtueller Umgebungen lieber [Inline-Skript-Metadaten][PEP723], [Dev-Container][dev containers] oder [Docker][docker] zu verwenden.
Es ist wichtig, verschiedene Strategien auszuprobieren und eine zu finden, die zu deinem Entwicklungsstil und den Anforderungen deines Projekts passt.
Geh nicht davon aus, dass die hier vorgestellten Strategien für alle passen oder deine einzigen Optionen sind.
Einen allgemeineren Überblick über Tools, die hier nicht behandelt werden, findest du in [diesem Blogbeitrag von Bas Nijholt][bas nihholt]. Bleib neugierig.


Wir behandeln hier drei wichtige Tools für *virtuelle Umgebungen*: die [`venv`][venv] aus der Python-Standardbibliothek, die [`conda env`][condaenv] von Drittanbietern, die den Paketmanager [`conda`][conda] und (_normalerweise_) die Anaconda-Python-Distribution verwendet, sowie [`uv`][uv], einen Ersatz für `pip` + `venv` von Drittanbietern.
Alle drei sind recht einfach zu benutzen und/oder zu installieren.

Darüber hinaus können [`PyEnv`][pyenv], [`Poetry`][poetry] und [virtualenvwrapper][virtualenvwrapper] dir dabei helfen, mehrere Python-Versionen und mehrere Python-Umgebungen auf demselben Rechner zu verwalten.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Eine virtuelle Umgebung mit `venv` erstellen

Um mit `venv` eine virtuelle Umgebung zu erstellen, wechsle mit `cd` in das Verzeichnis, in dem du deine Umgebungen speichern möchtest.
Dies sollte ein Verzeichnis **außerhalb** des Codes deines Projekts sein, und eines, das du **nicht** in die Versionsverwaltung eincheckst.
Führe als Nächstes den Befehl `venv` mit dem Namen eines Ordners aus, in dem du diese spezielle **Umgebung** speichern möchtest.
Üblich ist es, diesen Ordner `<project-name-here>_venv` zu nennen:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Um die virtuelle Umgebung zu aktivieren, führe den folgenden Befehl aus:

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

Um die virtuelle Umgebung zu aktivieren, führe den folgenden Befehl aus:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Sobald ein `venv` aktiviert ist, kannst du `pip`-Befehle zur Paketinstallation „innerhalb“ der Umgebung ausführen.
Installierte Pakete werden mit der Python-Version der `venv` verknüpft und liegen in `{name_of_virtual_env}/lib`.

Eine virtuelle Umgebung _deaktivierst_ du, indem du das Skript `deactivate` aufrufst, das im selben Verzeichnis wie `activate` liegt.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Eine virtuelle Umgebung mit `conda` erstellen

*Die neueste `conda`-Version kannst du über [miniconda][miniconda] installieren.*
Dieses [`conda`-Cheatsheet][conda-cheatsheet] ist sehr hilfreich, ebenso wie die [`conda`-Dokumentation][conda-docs].

Ursprünglich als Python-Paketmanager für die beliebte [`Anaconda distribution`][anaconda] des „wissenschaftlichen Python“ entwickelt, wurde `conda` später verallgemeinert und erweitert.
Conda-Umgebungen ähneln `venv`s, mit dem entscheidenden Unterschied, dass conda neben Python auch für viele andere Programmiersprachen virtuelle Umgebungen erstellen und Pakete installieren kann.

Zu den von conda unterstützten Sprachen gehören `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` und weitere.
Einen Vergleich der Befehle von conda und venv findest du in der conda-[Befehlsreferenz][conda command ref].

<br>

#### MacOS/Linux

Um eine `conda`-Umgebung zu erstellen, gib Folgendes ein und ersetze `{name of environment}` durch den von dir gewählten Namen und `python={version}` durch die gewünschte Python-Version.
Danach kannst du alle weiteren Pakete angeben, die du in der Umgebung installieren möchtest:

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

Zum Erstellen einer `conda`-Umgebung unter Windows verwendest du im Wesentlichen dieselben Befehle wie unter Linux/MacOS.
Es wird jedoch empfohlen, die `cmd`- oder `powershell`-Eingabeaufforderungen von Anaconda zu verwenden, statt `conda` zu deinem PATH hinzuzufügen:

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

Hier ist die `uv`-Dokumentation zu Projekten: [Mit uv an Projekten arbeiten][uv-working-on-projects]

`uv` ist ein Python-Paket- und Projektmanagement-Tool von [Astral][astral], geschrieben in [Rust][rust programming language].
Es wurde entwickelt, um `pip`, `venv`, `poetry` und andere Tools zur Verwaltung von Python-Paketen und Abhängigkeiten zu ersetzen.
Anders als `Conda` oder `Mamba` ist `uv` ausschließlich auf Python zugeschnitten.
 `uv` unterstützt jedoch das Bauen von Python-Erweiterungsmodulen, die in anderen Sprachen wie Fortran geschrieben sind.
Astral ist außerdem der Entwickler des beliebten Linters [Ruff][ruff] und von [TY][ty], einem statischen Typprüfer für Python-Type-Hints, die beide in Rust geschrieben sind.


Statt hier ins Detail zu gehen: Die [UV-Dokumentation][uv documentation] ist deine beste Quelle für Installation und Einrichtung.

### <a name="virtual-environment-wrapper">Wrapper für virtuelle Umgebungen

Dokumentation und Hintergrund: [virtualenvwrapper][virtualenvwrapper].

Das Paket `virtualenvwrapper` arbeitet auf Basis von `venv` und verwaltet alle deine virtuellen Umgebungen an einem Ort.
 Du kannst Umgebungen mit Linux-ähnlichen Befehlen wie `lsvirtualenv` (_um Umgebungen aufzulisten_) und `mkvirtualenv` (_um eine Umgebung zu erstellen_) anlegen, kopieren, löschen und zwischen ihnen wechseln.
  Außerdem kannst du mit Erweiterungen zusätzliche Verwaltungswerkzeuge hinzufügen.
  Du kannst sogar deine eigenen Erweiterungen für das Tool erstellen, wie in [diesem Tutorial][venv wrapper tutorial] beschrieben.

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` ist der Python-Ableger der beliebten Tools `rbenv`/`ruby-build`, angepasst für Python.
Im Wesentlichen ist es eine Sammlung von Skripten und Shims, mit denen du Python-Versionen sowohl global als auch benutzerspezifisch festlegen kannst.
Es folgt der Unix-Tradition eines zweckgebundenen, unaufdringlichen Tools, das eine Sache gut macht.

`pyenv` und die `pyenv`-Dokumentation findest du auf [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Editoren und IDEs
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] ist ein kostenloser Code-Editor von Microsoft.
Er bietet großartige Unterstützung für [virtuelle Umgebungen und conda-Umgebungen][virtual environments in vscode] sowie für [`docker`][docker in vscode] (_über das [Docker-Plug-in][vs code docker plugin]_) und lässt sich mit vielen verschiedenen Plug-ins für [Tests][python testing in vscode], [Linting][linting python in vscode], [Formatierung][formatting python in vscode] und [Webentwicklung][python web dev in vscode] erweitern.

#### <a name="python-for-vs-code"></a>Python für VS Code

_Erweiterungs-ID: ms-python.python_

![Python-Erweiterung: Kopfzeile in VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Die Python-Erweiterung von Microsoft ist die offizielle Microsoft-Python-Erweiterung für VS Code und eine sehr empfehlenswerte Installation.
Sie bietet eine Vielzahl von Funktionen, darunter Umgebungsverwaltung, Testverwaltung, Linting und Debugging.
Seit [dem neuesten Release][vs code python latest release] lädt die Installation der MS-Python-Erweiterung auch [pylance][vs code pylance] (_ein beliebtes Paket zum Linting und Validieren von Python-Code_), [Python Debugger][python-debugger] und [Python Environments][python-environments] herunter.
(Für die Arbeit mit Jupyter Notebooks muss zusätzlich die [Jupyter][vs code jupyter]-Erweiterung installiert werden.)

- Ein Einrichtungs-Tutorial findest du [hier][python extension setup tutorial], und die [Einstellungsreferenz][vs code python settings reference] ist sehr hilfreich.
- Informationen zum Einrichten von Python-Versionen und zur Arbeit mit virtuellen Umgebungen findest du [hier][virtual environments in vscode].
- Informationen zum Einrichten und Arbeiten mit unittest und pytest in VS Code findest du [hier][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] ist eine `IDE` (_integrierte Entwicklungsumgebung_) von [JetBrains][jetbrains].
 Sie ist speziell für Python gemacht und bei Profis beliebt.
 Wie VS Code lässt sie sich mit verschiedenen kostenpflichtigen und kostenlosen Plug-ins, Themes und Formatierern erweitern.
 Die kostenpflichtige Version unterstützt außerdem [Django-Entwicklung][pycharm django dev], [Docker-Entwicklung][pycharm docker] und [Datenbankintegration][pycharm database tools].

- Informationen zum Einrichten von Python-Versionen findest du unter [Konfigurieren eines Python-Interpreters][pycharm interpreter config] und [Konfigurieren einer virtuellen Umgebung][pycharm config venv].

#### PyCharm und Pytest

  - Die Schritte zum Einrichten von pytest mit PyCharm findest du [hier][pycharm pytest docs].
  - PyCharm verwendet standardmäßig `unittest`. Du musst also `pytest` in der Umgebung installiert haben, die du mit PyCharm verwendest (_siehe die Dokumente zu Interpreter und Umgebung oben_), und PyCharm dann darauf verweisen.
  - [Tests direkt aus der GUI auszuführen][pycharm gui running tests] ist wirklich einfach, aber vergiss nicht, dir die zugrunde liegenden [pytest-Parameter][extra-arguments-pytest] genau anzusehen, damit alles so eingerichtet ist, wie du es magst.
  - Allgemeine Dokumentation zum Ausführen von Tests und zum Debuggen in PyCharm findest du [hier][pycharm run tests].

  - Zusätzliche Debugging-Tools und Anleitungen findest du [hier][pycharm debugging tools].
    -  **Warnung**:  Das `coverage`-Plug-in für `pytest` führt dazu, dass der Debugger von PyCharm nicht mehr funktioniert.
       Weitere Informationen findest du unter [Ausführen/Debuggen-Konfiguration: pytest][pycharm debug configuration].

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] ist eine plattformübergreifende, kostenlose und quelloffene Python-IDE, die auf die wissenschaftliche Community zugeschnitten ist.
Sie ist häufig in der Anaconda-Distribution von Python enthalten, kann aber auch [eigenständig installiert][spyder standalone installers] und mit jeder Python-Version verwendet werden.
Wir empfehlen eine eigenständige Installation, um maximale Flexibilität zu gewährleisten und Paketkonflikte zu vermeiden.

Spyder unterstützt `venv`- und `conda`-Umgebungen vollständig.
Sie enthält ein integriertes interaktives [IPython][ipython]-Terminal, einen interaktiven Debugger und umfangreiche Unterstützung für Diagramme und Datenexploration direkt im Editor.
Integrationen mit [Jupyter Notebooks][spyder notebook plugin] und [Testwerkzeugen][spyder unittest plugin] werden über von der Community entwickelte Plug-ins bereitgestellt.
Du kannst mit der Spyder-API auch [eigene Plug-ins schreiben][writing spyder plugins].


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">Installationsanleitung</a></summary>

  - [Eigenständige Installer][spyder standalone installers]
  - [Alternative Installationsmethoden][spyder alternate installation]
  - [Hinweise zum Aktualisieren von Spyder][spyder updating install]
  - Spyder-[Anleitung zur Fehlerbehebung][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">Schnellstartanleitung</a></summary>

  - [Video: Erste Schritte][spyder first steps]
  - [Ausführen über Anaconda][spyder with Anaconda]
  - [Eine conda-Umgebung nur für Spyder erstellen][spyder conda env]

  </details>

- Spyder-[FAQ][spyder faq]
- Python-[Versionen/virtuelle Umgebungen][spyder environments] in Spyder einstellen
- Spyder einrichten, um `unittest`- und `pytest`-Tests über das [spyder-unittest-Plugin][spyder unittest plugin] auszuführen
- Weitere [Spyder-Plug-ins][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] ist ein kostenloser, quelloffener und hochgradig anpassbarer Texteditor, der in Lisp geschrieben ist.
Eine großartige [Anleitung zur Installation und Einrichtung][emacs setup at real python] gibt es bei Real Python.

- Das [Emacs Wiki][emacs wiki python programming] hat ebenfalls eine gute Anleitung zum Programmieren in Python mit Emacs.
- [Full Stack Python][emacs at fullstack python] sammelt ebenfalls einige gute Informationen und Links für den Einstieg in Emacs.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] ist eine kostenlose und „verbesserte“ Version des Unix-Standard-Texteditors `vi`.
Es gibt sie für eine Vielzahl von Betriebssystemen und Linux-/Unix-Varianten.
Eine großartige [Anleitung zur Installation und Einrichtung][vim setup at real python] gibt es bei Real Python, und praktische Cheat Sheets findest du bei [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] und [rtorr][rtorr vim cheat sheet].


Auch wenn du entscheidest, dass das Bearbeiten von Python-Code in `vim` nichts für dich ist, solltest du dich mit einer grundlegenden Auswahl an Befehlen vertraut machen.
`vim` oder `vi` ist in Linux- und Unix-Distributionen oft der „Basis“- oder „Standard“-Texteditor und auf diesen Systemen der Standardeditor für `git`-Commit-Nachrichten (_unter anderem_).
Es ist gut möglich, dass du auf einem *nix-System landest und eine Konfigurationsdatei bearbeiten musst, wobei nur `vi` verfügbar ist. Zu wissen, wie man [vim beendet][how do I quit vim], ist (_zumindest_) gute Selbstverteidigung.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[GitHub-Repo][spacemacs github repo]_) ist eine kostenlose, community-getriebene Emacs-Distribution, die Funktionen von Emacs und Vim kombiniert.

- Die offizielle Dokumentation findest du [hier][spacemacs official docs].
- Diese [Anleitung][opensource spacemacs guide] bei opensource gibt einen kurzen Überblick über Installations- und Konfigurationsoptionen.
- Der Spacemacs-[Python-Layer][spacemacs python layer] ergänzt Funktionen für Tests, Linting, Umgebungsverwaltung und Codeformatierung.

<br>

### <a name="sublime-text"></a>Sublime Text

[Sublime Text][sublime text 4] ist ein kostenpflichtiger Texteditor zum Programmieren von *Sublime HQ Pty Ltd*.
Er ähnelt [VS Code](#visual-studio-code) und bietet viele [Pakete und Plug-ins][sublime package control] zur Anpassung.
Du kannst mit Python auch [eigene Plug-ins][sublime plugin development] für den Editor entwickeln.

- [Sublime kaufen und installieren][sublime purchasing and installing].
- Sublime-[Dokumentation][sublime official docs] und [Support-Dokumentation][sublime support docs].
- Sublime-[Community-Dokumentation][sublime community docs].
- Full Stack Python hat eine großartige Anleitung zu [Sublime Text][sublime at fullstack python] mit vielen Links zu Tutorials.
- Real Python bietet außerdem eine großartige Anleitung zum [Einrichten von Sublime Text 3][sublime text at real python].
- Das Chromium-Projekt hat ebenfalls [Anweisungen zu Einrichtung und Verwendung][sublime chromium setup].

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