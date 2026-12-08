# Інструменти


~~~~exercism/note

Це зібрання інструментів, популярних у нашій спільноті.
Воно не претендує на роль припису чи вичерпного переліку.
Ми вважаємо, що ці інструменти добре справляються зі своїм завданням, але, безперечно, є й інші хороші інструменти.
Якщо є рекомендація щодо редактора, IDE, інструменту чи плагіна, додайте її до цього документа.
Зміни можна запропонувати, відкривши тему на нашому [форумі][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Середовища](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Обгортка віртуального середовища](#virtual-environment-wrapper)
- [Редактори та IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python для Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


Перш ніж вирушити далі, переконаймося, що в нас встановлено свіжу версію Python.
Вебплатформа Exercism наразі підтримує `Python 3.11 - 3.15.2` (_вправи та тести_) і `Python 3.15.2` (_інструментарій_).
Наш онлайн-засіб запуску тестів наразі використовує `pytest 9.2.0`.
Наш онлайн-аналізатор використовує `pylint 4.1.5`.
Використання інших версій `Python`, `pytest` чи `pylint` локально може дати інші результати, ніж на сайті.
Докладніше дивіться в розділі [Встановлення Python локально][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Віртуальні середовища

Віртуальні середовища Python забезпечують легке середовище виконання та ізоляцію пакетів.
 Вони допомагають упорядковувати проєкти, тримаючи всі встановлені пакети Python разом в одному каталозі середовища.
Різні середовища можуть містити різні версії середовища виконання Python разом із залежностями проєкту чи бібліотеки.
Це допомагає уникати помилок і несумісностей, спричинених оновленням бібліотеки для одного проєкту, яке «ламає» залежність в іншому.

Сьогодні використовують багато інструментів *віртуальних середовищ* і *подібних до них*, а також дедалі більше поширюється рух за використання [вбудованих метаданих скриптів][PEP723], [dev-контейнерів][dev containers] чи [docker][docker] замість віртуальних середовищ.
Важливо спробувати різні стратегії й знайти ту, що відповідає стилю розробки та потребам проєкту.
Не варто вважати, що описані тут стратегії підходять усім або що це єдині варіанти.
Щоб отримати загальніший огляд інструментів, не згаданих тут, зазирнімо до [цього допису в блозі Баса Нійголта][bas nihholt] і не втрачаймо цікавості.


Тут ми розглянемо три основні інструменти *віртуальних середовищ*: [`venv`][venv] зі стандартної бібліотеки Python, сторонній [`conda env`][condaenv], що використовує менеджер пакунків [`conda`][conda] і (_зазвичай_) дистрибутив Python Anaconda, та сторонній інструмент [`uv`][uv], який замінює `pip` + `venv`.
Усі три досить прості у використанні та/або встановленні.

Крім того, [`PyEnv`][pyenv], [`Poetry`][poetry] і [virtualenvwrapper][virtualenvwrapper] допомагають керувати кількома версіями Python та кількома середовищами Python на одній машині.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Створення віртуального середовища за допомогою `venv`

Щоб створити віртуальне середовище за допомогою `venv`, перейдімо командою `cd` до каталогу, у якому зберігатимемо середовища.
Це має бути каталог, **окремий від** коду проєкту, і такий, який ми **не** додаватимемо до системи контролю версій.
Далі виконаймо команду `venv`, вказавши назву теки, у якій зберігатимемо це конкретне **середовище**.
Заведено називати цю теку `<project-name-here>_venv`:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Щоб активувати віртуальне середовище, виконаймо таку команду:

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

Щоб активувати віртуальне середовище, виконаймо таку команду:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Коли `venv` активовано, ми можемо виконувати команди `pip`, щоб встановлювати пакети «всередині» середовища.
Встановлені пакети буде повʼязано з версією Python цього `venv` і розміщено всередині `{name_of_virtual_env}/lib`.

Щоб _деактивувати_ віртуальне середовище, треба викликати скрипт `deactivate`, розташований у тому самому каталозі, що й `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Створення віртуального середовища за допомогою `conda`

*Найновішу версію `conda` можна встановити через [miniconda][miniconda].*
Ця [шпаргалка з `conda`][conda-cheatsheet] дуже допомагає, як і [документація `conda`][conda-docs].

Спочатку `conda` створили як менеджер пакетів Python для популярного [`Anaconda distribution`][anaconda] «наукового Python», а згодом узагальнили й розширили.
Середовища Conda схожі на `venv`, але ключова відмінність у тому, що conda вміє створювати віртуальні середовища й встановлювати пакети для багатьох інших мов програмування, крім Python.

Серед мов, які підтримує Conda, є `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` та інші.
Щоб порівняти команди conda й venv, дивіться [довідник команд][conda command ref] conda.

<br>

#### MacOS/Linux

Щоб створити середовище `conda`, введімо таку команду, замінивши `{name of environment}` на вибрану назву, а `python={version}` на потрібну версію Python.
Після цього можна вказати будь-які додаткові пакети, які хочемо встановити в середовищі:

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

Створення середовища `conda` у Windows використовує ті самі загальні команди, що й у Linux/MacOS.
Однак радимо використовувати командні рядки `cmd` або `powershell` з Anaconda замість додавання `conda` до PATH:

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

Ось документація `uv` про проєкти: [Робота над проєктами з uv][uv-working-on-projects]

`uv` - це інструмент керування пакунками й проєктами Python від [Astral][astral], написаний мовою [Rust][rust programming language].
Його створили як заміну `pip`, `venv`, `poetry` та іншим інструментам керування пакунками й залежностями Python.
На відміну від `Conda` чи `Mamba`, `uv` спеціалізовано лише на Python.
 Утім, `uv` підтримує збирання модулів-розширень Python, написаних іншими мовами, як-от Fortran.
Astral також розробила популярний лінтер [Ruff][ruff] і статичний аналізатор типів [TY][ty] для підказок типів Python, обидва написані мовою Rust.


Не вдаючись тут у подробиці, найкращим джерелом щодо встановлення й налаштування буде [документація UV][uv documentation].

### <a name="virtual-environment-wrapper">Обгортка віртуального середовища

Документація й передісторія: [virtualenvwrapper][virtualenvwrapper].

Пакунок `virtualenvwrapper` працює поверх `venv`, щоб керувати всіма віртуальними середовищами в одному місці.
 Ми можемо створювати, копіювати, видаляти й перемикати середовища командами, схожими на Linux, як-от `lsvirtualenv` (_щоб перелічити середовища_) і `mkvirtualenv` (_щоб створити середовище_).
  Також він дає змогу додавати додаткові інструменти керування через розширення.
  Можна навіть створити власні розширення для цього інструменту за [цим туторіалом][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` - це форк популярних інструментів `rbenv`/`ruby-build`, адаптований для Python.
По суті, це набір скриптів і проміжних обгорток, які дають змогу задавати версії Python як глобально, так і для окремого користувача.
Він намагається дотримуватися уніксової традиції інструменту з єдиним призначенням, ненавʼязливого й такого, що добре робить одну справу.

`pyenv` і документацію `pyenv` можна знайти на [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Редактори та IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual studio code (VS Code)][vscode] - це безкоштовний редактор коду, створений Microsoft.
Він має чудову підтримку як [віртуальних середовищ і середовищ conda][virtual environments in vscode], так і [`docker`][docker in vscode] (_через [плагін docker][vs code docker plugin]_), а також його можна розширювати багатьма різними плагінами для [тестування][python testing in vscode], [лінтингу][linting python in vscode], [форматування][formatting python in vscode] і [веброзробки][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python для VS Code

_Ідентифікатор розширення: ms-python.python_

![Заголовок розширення Python у VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Розширення Python від Microsoft - це офіційне розширення Python для VS Code, яке ми дуже радимо встановити.
Воно має широкий набір можливостей, зокрема керування середовищами, керування тестами, лінтинг і налагодження.
Починаючи з [останнього випуску][vs code python latest release], встановлення розширення MS Python також завантажить [pylance][vs code pylance] (_популярний пакунок для лінтингу й перевірки коду Python_), [Python Debugger][python-debugger] і [Python Environments][python-environments].
(Щоб працювати з Jupyter Notebooks, треба також встановити розширення [Jupyter][vs code jupyter].)

- Посібник із налаштування доступний [тут][python extension setup tutorial], а [довідник налаштувань][vs code python settings reference] дуже допомагає.
- Інформацію про налаштування версій Python і роботу з віртуальними середовищами можна знайти [тут][virtual environments in vscode].
- Інформацію про налаштування й роботу з unittest і pytest у VS Code можна знайти [тут][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] - це `IDE` (_інтегроване середовище розробки_) від [JetBrains][jetbrains].
 Його створено спеціально для Python, і він популярний серед професіоналів .
 Як і VS Code, його можна розширювати різними платними й безкоштовними плагінами, темами та форматувальниками.
 Платна версія також підтримує [розробку з Django][pycharm django dev], [розробку з Docker][pycharm docker] і [інтеграцію з базами даних][pycharm database tools].

- Інформацію про налаштування версій Python можна знайти в розділах [налаштування інтерпретатора Python][pycharm interpreter config] і [налаштування віртуального середовища][pycharm config venv].

#### PyCharm і Pytest

  - Кроки з налаштування pytest у PyCharm можна знайти [тут][pycharm pytest docs].
  - PyCharm типово використовує `unittest`, тому треба мати `pytest`, встановлений у середовищі, яке використовуємо разом із PyCharm (_див. документи про інтерпретатор і середовище вище_), а потім вказати PyCharm на нього.
  - [Запуск тестів][pycharm gui running tests] безпосередньо із графічного інтерфейсу дуже простий, але не забуваймо добре роздивитися відповідні [параметри pytest][extra-arguments-pytest], щоб налаштувати все на свій смак.
  - Загальну документацію про запуск тестів і налагодження в PyCharm можна знайти [тут][pycharm run tests].
  - Додаткові інструменти й поради з налагодження можна знайти [тут][pycharm debugging tools].
    -  **попередження**:  Плагін `coverage` для `pytest` зламає налагоджувач PyCharm.
       Докладніше дивіться в [конфігурації запуску й налагодження: pytest][pycharm debug configuration].

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] - це кросплатформне безкоштовне IDE з відкритим кодом для Python, створене для наукової спільноти.
Його зазвичай включають до дистрибутива Python Anaconda, але його можна [встановити окремо][spyder standalone installers] і використовувати з будь-якою версією Python.
Радимо окреме встановлення, щоб забезпечити максимальну гнучкість і уникнути конфліктів пакетів.

Spyder повністю підтримує середовища `venv` і `conda`.
Він містить вбудований інтерактивний термінал [IPython][ipython], інтерактивний налагоджувач і багату підтримку побудови графіків та дослідження даних у редакторі.
Інтеграцію з [Jupyter Notebooks][spyder notebook plugin] і [інструментами тестування][spyder unittest plugin] забезпечують плагіни, розроблені спільнотою.
Можна також писати [власні плагіни][writing spyder plugins], використовуючи API Spyder.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">посібник із встановлення</a></summary>

  - [Окремі інсталятори][spyder standalone installers]
  - [Альтернативні способи встановлення][spyder alternate installation]
  - [Нотатки про оновлення Spyder][spyder updating install]
  - [Посібник із усунення проблем][spyder troubleshooting guide] для Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">посібник зі швидкого старту</a></summary>

  - [Відео з перших кроків][spyder first steps]
  - [Запуск через Anaconda][spyder with Anaconda]
  - [Створення середовища conda лише для Spyder][spyder conda env]

  </details>

- [Часті запитання][spyder faq] про Spyder
- Налаштування [версій і віртуальних середовищ][spyder environments] Python у Spyder
- Налаштування Spyder для запуску тестів `unittest` і `pytest` через [плагін spyder unittest][spyder unittest plugin]
- Додаткові [плагіни Spyder][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] - це безкоштовний текстовий редактор з відкритим кодом, який легко налаштовувати, написаний мовою Lisp.
Чудовий [посібник із встановлення й налаштування][emacs setup at real python] є на Real Python.

- В [Emacs Wiki][emacs wiki python programming] також є хороший посібник із програмування Python в Emacs.
- [Full Stack Python][emacs at fullstack python] також зібрав корисну інформацію й посилання для початку роботи з Emacs.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] - це безкоштовна та «покращена» версія стандартного текстового редактора Unix `vi`.
Він доступний для багатьох операційних систем і різновидів Linux/Unix.
Чудовий [посібник із встановлення й налаштування][vim setup at real python] є на Real Python, а зручні шпаргалки доступні на [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] і [rtorr][rtorr vim cheat sheet].


Навіть якщо вирішимо, що редагування коду Python у `vim` не для нас, радимо ознайомитися з базовим набором команд.
`vim` або `vi` часто є «базовим» чи «типовим» текстовим редактором у дистрибутивах Linux і Unix, а також типовим редактором для повідомлень комітів `git` (_серед іншого_) у цих системах.
Цілком імовірно, що ми опинимося в *nix-системі й муситимемо відредагувати файл конфігурації, маючи під рукою лише `vi`, тож уміння [вийти з vim][how do I quit vim] (_принаймні_) стане непоганим самозахистом.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[репозиторій на github][spacemacs github repo]_) - це безкоштовний дистрибутив Emacs, який розвиває спільнота і який поєднує функціональність Emacs і Vim.

- Офіційну документацію можна знайти [тут][spacemacs official docs].
- Цей [посібник][opensource spacemacs guide] на opensource дає короткий огляд встановлення й параметрів налаштування.
- [Шар python][spacemacs python layer] у Spacemacs додає функціональність для тестування, лінтингу, керування середовищами й форматування коду.

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime text][sublime text 4] - це платний текстовий редактор для програмування від *Sublime HQ Pty Ltd*.
Він схожий на [VS Code](#visual-studio-code) і має багато [пакунків і плагінів][sublime package control] для персоналізації.
Можна також [розробляти власні плагіни][sublime plugin development] для цього редактора мовою Python.

- [Придбання та встановлення][sublime purchasing and installing] Sublime.
- [Документація][sublime official docs] і [документація з підтримки][sublime support docs] Sublime.
- [Документація від спільноти][sublime community docs] Sublime.
- Full Stack Python має чудовий посібник із [Sublime Text][sublime at fullstack python] із багатьма посиланнями на туторіали.
- Real Python також пропонує чудовий посібник із [налаштування Sublime Text 3][sublime text at real python].
- Проєкт Chromium також має [інструкції зі встановлення й використання][sublime chromium setup].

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