# Strumenti


~~~~exercism/note

Questa è una raccolta di strumenti popolari nella nostra community.
Non vuole essere prescrittiva né esaustiva.
Pensiamo che questi strumenti facciano bene il loro lavoro, ma ci sono sicuramente altri strumenti altrettanto validi.
Se hai un editor, un IDE, uno strumento o un plugin da consigliare, ti invitiamo ad aggiungerlo a questo documento.
Puoi proporre delle modifiche aprendo una discussione nel nostro [forum][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Ambienti](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Wrapper per ambienti virtuali](#virtual-environment-wrapper)
- [Editor e IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python per Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


Prima di iniziare a esplorare, assicurati di avere installata una versione recente di Python.
La piattaforma web di Exercism attualmente supporta `Python 3.11 - 3.15.2` (_esercizi e test_) e `Python 3.15.2` (_strumenti_).
Il nostro test runner online attualmente usa `pytest 9.2.0`.
Il nostro analyzer online usa `pylint 4.1.5`.
Usare versioni diverse di `Python`, `pytest` o `pylint` in locale potrebbe darti risultati diversi da quelli del sito.
Per maggiori informazioni, fai riferimento a [Installare Python in locale][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Ambienti virtuali

Gli ambienti virtuali di Python offrono un isolamento leggero del runtime e dei pacchetti.
 Possono aiutarti a organizzare i progetti, tenendo raggruppati i pacchetti Python che installi dentro la directory di un ambiente specifico.
Ambienti diversi possono contenere versioni diverse del runtime di Python insieme alle dipendenze di un progetto o di una libreria.
Questo aiuta a evitare bug e incompatibilità causati dall'aggiornamento di una libreria per un progetto che «rompe» una dipendenza in un altro.

Oggi esistono molti strumenti di *ambiente virtuale* e *simili agli ambienti virtuali*, e un movimento crescente che preferisce usare i [metadati di script inline][PEP723], i [dev container][dev containers] o [docker][docker] al posto degli ambienti virtuali.
È importante provare strategie diverse e trovarne una adatta al tuo stile di sviluppo e alle esigenze del progetto.
Non dare per scontato che le strategie presentate qui vadano bene per tutti o che siano le tue uniche opzioni.
Per una panoramica più generale degli strumenti non trattati qui, dai un'occhiata a [questo articolo di Bas Nijholt][bas nihholt] e resta curioso.


Qui tratteremo tre importanti strumenti per gli *ambienti virtuali*: [`venv`][venv] della libreria standard di Python, [`conda env`][condaenv] di terze parti, che usa il gestore di pacchetti [`conda`][conda] e (_di solito_) la distribuzione Anaconda di Python, e [`uv`][uv], il sostituto di `pip` + `venv` realizzato da terze parti.
Tutti e tre sono abbastanza semplici da usare e/o installare.

Inoltre, [`PyEnv`][pyenv], [`Poetry`][poetry] e [virtualenvwrapper][virtualenvwrapper] sono strumenti che possono aiutarti a gestire più versioni di Python e più ambienti Python sulla stessa macchina.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Creare un ambiente virtuale con `venv`

Per creare un ambiente virtuale con `venv`, usa `cd` per spostarti nella directory in cui vuoi archiviare i tuoi ambienti.
Dovrebbe essere una directory **separata dal** codice del tuo progetto, e che **non** inserirai nel controllo di versione.
Poi esegui il comando `venv` con il nome della cartella in cui vuoi archiviare questo particolare **ambiente**.
La convenzione comune è chiamare quella cartella `<project-name-here>_venv`:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Per attivare l'ambiente virtuale, esegui il seguente comando:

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

Per attivare l'ambiente virtuale, esegui il seguente comando:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Una volta attivato un `venv`, puoi eseguire i comandi `pip` per installare pacchetti «dentro» l'ambiente.
I pacchetti installati saranno associati alla versione di Python del `venv` e si troveranno dentro `{name_of_virtual_env}/lib`.

_Disattivare_ un ambiente virtuale si fa chiamando lo script `deactivate`, che si trova nella stessa directory di `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Creare un ambiente virtuale con `conda`

*La versione più recente di `conda` si può installare tramite [miniconda][miniconda].*
Questo [cheatsheet di `conda`][conda-cheatsheet] è molto utile, così come la [documentazione di `conda`][conda-docs].

Creato originariamente come gestore di pacchetti Python per la popolare [`Anaconda distribution`][anaconda] di «Python scientifico», `conda` è stato poi generalizzato ed esteso.
Gli ambienti Conda sono simili ai `venv`, con la differenza principale che conda può creare ambienti virtuali e installare pacchetti per molti altri linguaggi di programmazione oltre a Python.

Tra i linguaggi supportati da Conda ci sono `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` e altri ancora.
Per un confronto tra i comandi di conda e quelli di venv, consulta il [riferimento dei comandi][conda command ref] di conda.

<br>

#### MacOS/Linux

Per creare un ambiente `conda`, digita quanto segue, sostituendo `{name of environment}` con il nome che hai scelto e `python={version}` con la versione di Python che desideri.
A questo punto puoi aggiungere eventuali altri pacchetti che vuoi installare nell'ambiente:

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

Creare un ambiente `conda` su Windows richiede gli stessi comandi generali di Linux/MacOS.
Tuttavia, è consigliabile usare il prompt `cmd` o `powershell` di Anaconda invece di aggiungere `conda` al tuo path:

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

Qui trovi la documentazione di `uv` sui progetti: [Lavorare ai progetti con uv][uv-working-on-projects]

`uv` è uno strumento di gestione di pacchetti e progetti Python di [Astral][astral], scritto in [Rust][rust programming language].
È stato progettato per sostituire `pip`, `venv`, `poetry` e altri strumenti di gestione dei pacchetti e delle dipendenze di Python.
A differenza di `Conda` o `Mamba`, `uv` è specializzato solo per Python.
 Tuttavia, `uv` supporta la compilazione di moduli di estensione Python scritti in altri linguaggi, come Fortran.
Astral è anche lo sviluppatore del popolare linter [Ruff][ruff] e di [TY][ty], un controllo statico dei tipi per le annotazioni di tipo di Python, entrambi scritti in Rust.


Invece di entrare nei dettagli qui, la [documentazione di UV][uv documentation] è la tua fonte migliore per l'installazione e la configurazione.

### <a name="virtual-environment-wrapper">Wrapper per ambienti virtuali

Documentazione e contesto: [virtualenvwrapper][virtualenvwrapper].

Il pacchetto `virtualenvwrapper` funziona sopra `venv` per gestire tutti i tuoi ambienti virtuali in un unico posto.
 Puoi creare, copiare, eliminare e cambiare ambiente con comandi simili a quelli di Linux, come `lsvirtualenv` (_per elencare gli ambienti_) e `mkvirtualenv` (_per creare un ambiente_).
  Ti permette anche di aggiungere altri strumenti di gestione tramite estensioni.
  Puoi persino creare le tue estensioni per lo strumento seguendo [questo tutorial][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` è il fork per Python dei popolari strumenti `rbenv`/`ruby-build`, adattato a Python.
In sostanza è un insieme di script e shim che permettono di impostare le versioni di Python sia a livello globale che per singolo utente.
Cerca di rispettare la tradizione Unix dello strumento discreto, con un unico scopo, che fa bene una sola cosa.

`pyenv` e la documentazione di `pyenv` si trovano su [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Editor e IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] è un editor di codice gratuito creato da Microsoft.
Include un ottimo supporto sia per gli [ambienti virtuali e conda][virtual environments in vscode], sia per [`docker`][docker in vscode] (_tramite il [plug-in docker][vs code docker plugin]_), e può essere esteso con molti plugin diversi per il [testing][python testing in vscode], il [linting][linting python in vscode], la [formattazione][formatting python in vscode] e lo [sviluppo web][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python per VS Code

_ID dell'estensione: ms-python.python_

![Intestazione dell'estensione Python su VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

L'estensione Python di Microsoft è l'estensione Python ufficiale di Microsoft per VS Code, e un'installazione altamente consigliata.
Offre un'ampia gamma di funzionalità, tra cui la gestione degli ambienti, la gestione dei test, il linting e il debug.
Dalla [versione più recente][vs code python latest release], installare l'estensione Python di Microsoft scarica anche [pylance][vs code pylance] (_un pacchetto popolare per il linting e la validazione del codice Python_), [Python Debugger][python-debugger] e [Python Environments][python-environments].
(Per lavorare con i Jupyter Notebook, va installata anche l'estensione [Jupyter][vs code jupyter].)

- Un tutorial di configurazione è disponibile [qui][python extension setup tutorial] e il [riferimento delle impostazioni][vs code python settings reference] è molto utile.
- Informazioni su come impostare le versioni di Python e lavorare con gli ambienti virtuali si trovano [qui][virtual environments in vscode].
- Informazioni su come configurare e usare unittest e pytest in VS Code si trovano [qui][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] è un `IDE` (_Integrated Development Environment_, ambiente di sviluppo integrato) creato da [JetBrains][jetbrains].
 È progettato appositamente per Python ed è popolare tra i professionisti .
 Come VS Code, può essere esteso con vari plugin, temi e formattatori gratuiti e a pagamento.
 La versione a pagamento supporta anche lo [sviluppo con Django][pycharm django dev], lo [sviluppo con Docker][pycharm docker] e l'[integrazione con i database][pycharm database tools].

- Informazioni su come impostare le versioni di Python si trovano in [configurare un interprete Python][pycharm interpreter config] e [configurare un ambiente virtuale][pycharm config venv].

#### Pycharm e Pytest

  - I passaggi per configurare pytest con pycharm si trovano [qui][pycharm pytest docs].
  - Pycharm usa `unittest` per impostazione predefinita, quindi devi avere `pytest` installato nell'ambiente che stai usando con pycharm (_vedi i documenti su interprete e ambiente qui sopra_) e poi indicare a pycharm di usarlo.
  - [Eseguire i test][pycharm gui running tests] direttamente dalla GUI è davvero facile, ma non dimenticare di dare una buona occhiata ai [parametri di pytest][extra-arguments-pytest] sottostanti, così che sia configurato come preferisci.
  - La documentazione generale per eseguire i test e fare debug in pycharm si trova [qui][pycharm run tests].
  - Altri strumenti e indicazioni per il debug si trovano [qui][pycharm debugging tools].
    -  **attenzione**:  il plugin `coverage` per `pytest` rompe il debugger di pycharm.
       Per maggiori informazioni, vedi [run/debug configuration: pytest][pycharm debug configuration].

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] è un IDE Python multipiattaforma, gratuito e open source, pensato per la comunità scientifica.
Di solito è incluso nella distribuzione Anaconda di Python, ma può essere [installato da solo][spyder standalone installers] e usato con qualsiasi versione di Python.
Consigliamo un'installazione autonoma per garantire la massima flessibilità ed evitare conflitti tra pacchetti.

Spyder supporta pienamente gli ambienti `venv` e `conda`.
Include un terminale interattivo [IPython][ipython] integrato, un debugger interattivo e un ricco supporto per grafici ed esplorazione dei dati direttamente nell'editor.
Le integrazioni con i [Jupyter Notebook][spyder notebook plugin] e con gli [strumenti di testing][spyder unittest plugin] sono fornite tramite plugin sviluppati dalla community.
Puoi anche scrivere [plugin tuoi][writing spyder plugins], usando l'API di Spyder.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">guida all'installazione</a></summary>

  - [Installer autonomi][spyder standalone installers]
  - [Metodi di installazione alternativi][spyder alternate installation]
  - [Note sull'aggiornamento di Spyder][spyder updating install]
  - [Guida alla risoluzione dei problemi][spyder troubleshooting guide] di Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">guida rapida</a></summary>

  - [Video sui primi passi][spyder first steps]
  - [Esecuzione tramite Anaconda][spyder with Anaconda]
  - [Creare un ambiente conda solo per Spyder][spyder conda env]

  </details>

- [FAQ][spyder faq] di Spyder
- Impostare [versioni/ambienti virtuali][spyder environments] di Python in Spyder
- Configurare Spyder per eseguire test `unittest` e `pytest` tramite [spyder unittest plugin][spyder unittest plugin]
- Altri [plugin di spyder][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] è un editor di testo gratuito, open source e altamente personalizzabile, scritto in Lisp.
Un'ottima [guida all'installazione e alla configurazione][emacs setup at real python] è disponibile su Real Python.

- Anche l'[Emacs Wiki][emacs wiki python programming] ha una buona guida alla programmazione in Python con Emacs.
- Anche [Full Stack Python][emacs at fullstack python] raccoglie alcune buone informazioni e link per iniziare con Emacs.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] è una versione gratuita e «migliorata» dell'editor di testo standard di Unix `vi`.
È disponibile per una grande varietà di sistemi operativi e distribuzioni Linux/Unix.
Un'ottima [guida all'installazione e alla configurazione][vim setup at real python] è disponibile su Real Python, e utili cheat sheet si trovano su [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] e [rtorr][rtorr vim cheat sheet].


Anche se decidi che modificare codice Python in `vim` non fa per te, ti consigliamo di prendere familiarità con un insieme di comandi di base.
`vim` o `vi` è spesso un editor di testo «di base» o «predefinito» nelle distribuzioni Linux e Unix, ed è l'editor predefinito per i messaggi di commit di `git` (_tra le altre cose_) su quei sistemi.
È molto probabile che ti ritrovi su un sistema *nix a dover modificare un file di configurazione con solo `vi` disponibile, quindi sapere come [uscire da vim][how do I quit vim] è (_quantomeno_) una buona autodifesa.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[repository GitHub][spacemacs github repo]_) è una distribuzione gratuita di Emacs guidata dalla community, che combina le funzionalità di Emacs e Vim.

- La documentazione ufficiale si trova [qui][spacemacs official docs].
- Questa [guida][opensource spacemacs guide] su opensource offre una rapida panoramica delle opzioni di installazione e configurazione.
- Il [layer python][spacemacs python layer] di spacemacs aggiunge funzionalità per il testing, il linting, la gestione degli ambienti e la formattazione del codice.

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime text][sublime text 4] è un editor di testo a pagamento per la programmazione, realizzato da *Sublime HQ Pty Ltd*.
È simile a [VS Code](#visual-studio-code), con molti [pacchetti e plugin][sublime package control] per la personalizzazione.
Puoi anche [sviluppare plugin][sublime plugin development] tuoi per l'editor usando Python.

- [Acquistare e installare][sublime purchasing and installing] Sublime.
- [Documentazione][sublime official docs] e [documentazione di supporto][sublime support docs] di Sublime.
- [Documentazione della community][sublime community docs] di Sublime.
- Full Stack Python ha un'ottima guida su [Sublime Text][sublime at fullstack python], con molti link a tutorial.
- Anche Real Python offre un'ottima guida per [configurare Sublime Text 3][sublime text at real python].
- Anche il progetto Chromium ha istruzioni per [configurazione e utilizzo][sublime chromium setup].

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