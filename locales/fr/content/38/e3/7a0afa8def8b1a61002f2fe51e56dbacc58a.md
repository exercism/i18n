# Outils


~~~~exercism/note

Ceci est une collection d'outils populaires dans notre communauté.
Elle n'a pas vocation à être prescriptive ni exhaustive.
Nous pensons que ces outils font bien leur travail, mais il existe très certainement d'autres outils tout aussi bons.
Si tu as une recommandation d'éditeur, d'IDE, d'outil ou de plugin, nous t'encourageons à l'ajouter à ce document.
Tu peux proposer des modifications en ouvrant une discussion sur notre [forum][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Environnements](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Virtual Environment Wrapper](#virtual-environment-wrapper)
- [Éditeurs et IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python pour Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


Avant de commencer à explorer, assure-toi d'avoir installé une version récente de Python.
La plateforme web d'Exercism prend actuellement en charge `Python 3.11 - 3.15.2` (_exercices et tests_) et `Python 3.15.2` (_outillage_).
Notre exécuteur de tests en ligne utilise actuellement `pytest 9.2.0`.
Notre analyseur en ligne utilise `pylint 4.1.5`.
Utiliser localement des versions différentes de `Python`, `pytest` ou `pylint` peut donner des résultats différents de ceux du site web.
Pour plus d'informations, consulte [Installer Python en local][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Environnements virtuels

Les environnements virtuels Python offrent une isolation légère de l'exécution et des paquets.
Ils peuvent t'aider à organiser tes projets en gardant les paquets Python que tu installes regroupés dans un répertoire d'environnement donné.
Différents environnements peuvent contenir différentes versions de l'exécution Python, ainsi que les dépendances d'un projet ou d'une bibliothèque.
Cela aide à éviter les bugs et les incompatibilités causés par la mise à jour d'une bibliothèque pour un projet, qui « casse » une dépendance dans un autre.

Il existe aujourd'hui de nombreux outils de type *environnement virtuel* ou apparentés, et un mouvement croissant en faveur des [métadonnées intégrées au script][PEP723], des [conteneurs de développement][dev containers] ou de [docker][docker] au lieu des environnements virtuels.
Il est important d'essayer différentes stratégies et d'en trouver une qui convienne à ton style de développement et aux besoins de tes projets.
Ne pars pas du principe que les stratégies présentées ici sont universelles, ni qu'elles sont tes seules options.
Pour un panorama plus général des outils non couverts ici, jette un œil à [cet article de blog de Bas Nijholt][bas nihholt] et reste curieux.


Nous couvrons ici trois grands outils d'*environnement virtuel* : la bibliothèque standard de Python [`venv`][venv], l'outil tiers [`conda env`][condaenv], qui s'appuie sur le gestionnaire de paquets [`conda`][conda] et (_généralement_) sur la distribution Python Anaconda, et le remplaçant tiers de `pip` + `venv`, [`uv`][uv].
Tous les trois sont assez simples à utiliser et/ou à installer.

En outre, [`PyEnv`][pyenv], [`Poetry`][poetry] et [virtualenvwrapper][virtualenvwrapper] sont des outils qui peuvent t'aider à gérer plusieurs versions de Python et plusieurs environnements Python sur la même machine.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Crée un environnement virtuel avec `venv`

Pour créer un environnement virtuel avec `venv`, place-toi avec `cd` dans le répertoire où tu veux stocker tes environnements.
Ce répertoire doit être **séparé** du code de ton projet, et tu ne devras **pas** l'ajouter au contrôle de version.
Ensuite, exécute la commande `venv` en précisant le nom du dossier où tu veux stocker cet **environnement** précis.
Par convention, ce dossier s'appelle `<project-name-here>_venv` :

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Pour activer l'environnement virtuel, exécute la commande suivante :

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

Pour activer l'environnement virtuel, exécute la commande suivante :

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Une fois qu'un `venv` est activé, tu peux exécuter des commandes `pip` pour installer des paquets « à l'intérieur » de l'environnement.
Les paquets installés seront associés à la version de Python du `venv` et se trouveront dans `{name_of_virtual_env}/lib`.

_Désactiver_ un environnement virtuel se fait en appelant le script `deactivate`, qui se trouve dans le même répertoire que `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Crée un environnement virtuel avec `conda`

*La dernière version de `conda` peut être installée via [miniconda][miniconda].*
Cet [aide-mémoire `conda`][conda-cheatsheet] est très utile, tout comme la [documentation de `conda`][conda-docs].

Créé à l'origine comme gestionnaire de paquets Python pour la populaire [distribution `Anaconda distribution`][anaconda] du « Python scientifique », `conda` a ensuite été généralisé et étendu.
Les environnements Conda sont similaires aux `venv`, la principale différence étant que conda peut créer des environnements virtuels et installer des paquets pour de nombreux autres langages de programmation en plus de Python.

Parmi les langages pris en charge par Conda figurent `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java`, et bien d'autres.
Pour une comparaison des commandes conda et venv, consulte la [référence des commandes][conda command ref] de conda.

<br>

#### MacOS/Linux

Pour créer un environnement `conda`, tape ce qui suit, en remplaçant `{name of environment}` par le nom de ton choix et `python={version}` par la version de Python que tu souhaites.
Tu peux ensuite ajouter les paquets supplémentaires que tu veux installer dans l'environnement :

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

Créer un environnement `conda` sous Windows utilise les mêmes commandes générales que sous Linux/MacOS.
Il est toutefois recommandé d'utiliser les invites Anaconda `cmd` ou `powershell` plutôt que d'ajouter `conda` à ton `pyenv` :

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

Voici la documentation de `uv` sur les projets : [Travailler sur des projets avec uv][uv-working-on-projects]

`uv` est un outil de gestion de paquets et de projets Python d'[Astral][astral], écrit en [Rust][rust programming language].
Il a été conçu pour remplacer `pip`, `venv`, `poetry` et les autres outils de gestion des paquets et des dépendances Python.
Contrairement à `Conda` ou `Mamba`, `uv` est spécialisé et conçu uniquement pour Python.
`uv` prend toutefois en charge la compilation de modules d'extension Python écrits dans d'autres langages, comme Fortran.
Astral est aussi le développeur du populaire outil d'analyse statique [Ruff][ruff] et de [TY][ty], un vérificateur de types statique pour les annotations de type Python, tous deux écrits en Rust.


Plutôt que d'entrer dans les détails ici, la [documentation d'UV][uv documentation] est ta meilleure source pour l'installation et la configuration.

### <a name="virtual-environment-wrapper">Virtual Environment wrapper

Documents et contexte : [virtualenvwrapper][virtualenvwrapper].

Le paquet `virtualenvwrapper` fonctionne au-dessus de `venv` pour gérer tous tes environnements virtuels au même endroit.
 Tu peux créer, copier, supprimer et passer d'un environnement à l'autre avec des commandes de type Linux telles que `lsvirtualenv` (_pour lister les environnements_) et `mkvirtualenv` (_pour créer un environnement_).
  Il te permet aussi d'ajouter des outils de gestion supplémentaires grâce à des extensions.
  Tu peux même créer tes propres extensions de l'outil grâce à [ce tutoriel][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` est le portage Python des populaires outils `rbenv`/`ruby-build`, modifié pour Python.
Il s'agit essentiellement d'un ensemble de scripts et de shims qui permettent de définir les versions de Python, à la fois globalement et par utilisateur.
Il essaie de respecter la tradition Unix d'un outil à usage unique et discret, qui fait bien une seule chose.

`pyenv` et sa documentation se trouvent sur [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Éditeurs et IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] est un éditeur de code gratuit créé par Microsoft.
Il offre une excellente prise en charge des [environnements virtuels et conda][virtual environments in vscode], ainsi que de [`docker`][docker in vscode] (_via le [plugin Docker][vs code docker plugin]_), et peut être étendu avec de nombreux plugins pour les [tests][python testing in vscode], l'[analyse statique][linting python in vscode], le [formatage][formatting python in vscode] et le [développement web][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python pour VS Code

_Extension-id: ms-python.python_

![En-tête de l'extension Python dans VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

L'extension Python de Microsoft est l'extension Python officielle de Microsoft pour VS Code, et une installation vivement recommandée.
Elle offre un large éventail de fonctionnalités, notamment la gestion des environnements, la gestion des tests, l'analyse statique et le débogage.
Depuis [la dernière version][vs code python latest release], installer l'extension Python de Microsoft télécharge aussi [pylance][vs code pylance] (_un paquet populaire pour l'analyse statique et la validation du code Python_), [Python Debugger][python-debugger] et [Python Environments][python-environments].
(Pour travailler avec les notebooks Jupyter, il faut aussi installer l'extension [Jupyter][vs code jupyter].)

- Un tutoriel d'installation est disponible [ici][python extension setup tutorial] et la [référence des paramètres][vs code python settings reference] est très utile.
- Des informations sur la configuration des versions de Python et l'utilisation des environnements virtuels se trouvent [ici][virtual environments in vscode].
- Des informations sur la configuration et l'utilisation de unittest et pytest dans VS Code se trouvent [ici][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] est un `IDE` (_environnement de développement intégré_) créé par [JetBrains][jetbrains].
 Il est conçu spécialement pour Python et est populaire chez les professionnels .
 Comme VS Code, il peut être étendu avec divers plugins, thèmes et formateurs payants ou gratuits.
 La version payante prend aussi en charge le [développement Django][pycharm django dev], le [développement Docker][pycharm docker] et l'[intégration de bases de données][pycharm database tools].

- Des informations sur la configuration des versions de Python se trouvent dans [configurer un interpréteur Python][pycharm interpreter config] et [configurer un environnement virtuel][pycharm config venv].

#### Pycharm et Pytest

  - Les étapes pour configurer pytest avec Pycharm se trouvent [ici][pycharm pytest docs].
  - Pycharm utilise `unittest` par défaut, tu dois donc avoir installé `pytest` dans l'environnement que tu utilises avec Pycharm (_voir les documents sur l'interpréteur et l'environnement ci-dessus_), puis le signaler à Pycharm.
  - [Exécuter les tests][pycharm gui running tests] directement depuis l'interface graphique est vraiment simple, mais n'oublie pas de bien regarder les [paramètres pytest][extra-arguments-pytest] sous-jacents, pour que tout soit configuré à ton goût.
  - La documentation générale pour exécuter les tests et déboguer dans Pycharm se trouve [ici][pycharm run tests].
  - D'autres outils et conseils de débogage se trouvent [ici][pycharm debugging tools].
    -  **attention** :  le plugin `coverage` de `pytest` casse le débogueur de Pycharm.
       Consulte [configuration d'exécution/débogage : pytest][pycharm debug configuration] pour plus d'informations.

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] est un IDE Python libre, open source et multiplateforme, conçu pour la communauté scientifique.
Il est généralement inclus dans la distribution Anaconda de Python, mais peut aussi être [installé seul][spyder standalone installers] et utilisé avec n'importe quelle version de Python.
Nous recommandons une installation autonome pour garantir une flexibilité maximale et éviter tout conflit de paquets.

Spyder prend entièrement en charge les environnements `venv` et `conda`.
Il inclut un terminal interactif [IPython][ipython] intégré, un débogueur interactif et une riche prise en charge du tracé et de l'exploration de données directement dans l'éditeur.
Les intégrations avec les [notebooks Jupyter][spyder notebook plugin] et les [outils de test][spyder unittest plugin] sont fournies par des plugins développés par la communauté.
Tu peux aussi écrire [tes propres plugins][writing spyder plugins] à l'aide de l'API de Spyder.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">guide d'installation</a></summary>

  - [Installateurs autonomes][spyder standalone installers]
  - [Autres méthodes d'installation][spyder alternate installation]
  - [Notes sur la mise à jour de Spyder][spyder updating install]
  - [Guide de dépannage][spyder troubleshooting guide] de Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">guide de démarrage rapide</a></summary>

  - [Vidéo des premiers pas][spyder first steps]
  - [Lancer via Anaconda][spyder with Anaconda]
  - [Créer un environnement conda juste pour Spyder][spyder conda env]

  </details>

- [FAQ][spyder faq] de Spyder
- Configurer les [versions et environnements virtuels][spyder environments] de Python dans Spyder
- Configurer Spyder pour exécuter les tests `unittest` et `pytest` via le [plugin unittest de Spyder][spyder unittest plugin]
- Autres [plugins Spyder][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] est un éditeur de texte libre, open source et hautement personnalisable, écrit en Lisp.
Un excellent [guide d'installation et de configuration][emacs setup at real python] est disponible sur Real Python.

- Le [wiki Emacs][emacs wiki python programming] propose aussi un bon guide de programmation Python avec Emacs.
- [Full Stack Python][emacs at fullstack python] rassemble également de bonnes informations et des liens utiles pour débuter avec Emacs.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] est une version libre et « améliorée » de l'éditeur de texte standard Unix `vi`.
Il est disponible sur une grande variété de systèmes d'exploitation et de distributions Linux/Unix.
Un excellent [guide d'installation et de configuration][vim setup at real python] est disponible sur Real Python, et des aide-mémoire pratiques sont disponibles sur [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] et [rtorr][rtorr vim cheat sheet].


Même si tu décides que l'édition de code Python dans `vim` n'est pas pour toi, il est recommandé de te familiariser avec un ensemble de commandes de base.
`vim` ou `vi` est souvent l'éditeur de texte « de base » ou « par défaut » des distributions Linux et Unix, et c'est l'éditeur par défaut pour les messages de commit `git` (_entre autres_) sur ces systèmes.
Il y a de bonnes chances que tu te retrouves sur un système *nix avec seulement `vi` disponible pour modifier un fichier de configuration, donc savoir [comment quitter vim][how do I quit vim] est (_au minimum_) une bonne assurance.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[dépôt github][spacemacs github repo]_) est une distribution libre d'Emacs portée par la communauté, qui combine les fonctionnalités d'Emacs et de Vim.

- La documentation officielle se trouve [ici][spacemacs official docs].
- Ce [guide][opensource spacemacs guide] sur opensource donne un rapide aperçu des options d'installation et de configuration.
- La [couche python][spacemacs python layer] de Spacemacs ajoute des fonctionnalités de test, d'analyse statique, de gestion d'environnements et de formatage de code.

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime text][sublime text 4] est un éditeur de texte payant pour le code, créé par *Sublime HQ Pty Ltd*.
Il est similaire à [VS Code](#visual-studio-code), avec de nombreux [paquets et plugins][sublime package control] pour le personnaliser.
Tu peux aussi [développer tes propres plugins][sublime plugin development] pour l'éditeur, en Python.

- [Acheter et installer][sublime purchasing and installing] Sublime.
- [Documentation][sublime official docs] et [documentation de support][sublime support docs] de Sublime.
- [Documentation communautaire][sublime community docs] de Sublime.
- Full Stack Python propose un excellent guide sur [Sublime Text][sublime at fullstack python], avec de nombreux liens vers des tutoriels.
- Real Python propose aussi un excellent guide pour [configurer Sublime Text 3][sublime text at real python].
- Le projet Chromium propose également des instructions de [configuration et d'utilisation][sublime chromium setup].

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