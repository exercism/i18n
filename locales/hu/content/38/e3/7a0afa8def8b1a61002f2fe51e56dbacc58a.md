# Eszközök


~~~~exercism/note

Ez egy gyűjtemény azokról az eszközökről, amelyek népszerűek a közösségünkben.
Nem célja, hogy előíró vagy kimerítő legyen.
Úgy gondoljuk, hogy ezek az eszközök jól végzik a dolgukat, de természetesen biztos vannak más jó eszközök is.
Ha van szerkesztő-, IDE-, eszköz- vagy bővítményajánlásod, bátorítunk, hogy add hozzá ezt a dokumentumhoz.
Javasolhatsz változtatásokat, ha egy szálat nyitsz a [fórumunkon][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Környezetek](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Virtuális környezet wrapper](#virtual-environment-wrapper)
- [Szerkesztők és IDE-k](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python a Visual Studio Code-hoz](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


Mielőtt elkezded a felfedezést, győződj meg róla, hogy a Python egy friss verziója telepítve van.
Az Exercism webes platformja jelenleg a `Python 3.11 - 3.15.2` (_feladatok és tesztek_) és a `Python 3.15.2` (_tooling_) verziót támogatja.
Az online tesztfuttatónk jelenleg a `pytest 9.2.0` verziót használja.
Az online elemzőnk a `pylint 4.1.5` verziót használja.
Ha helyben eltérő verziókat használsz a `Python`-ból, `pytest`-ből vagy `pylint`-ből, az eltérő eredményeket adhat a weboldalhoz képest.
További információért lásd a [Python helyi telepítése][Installing Python locally] részt.

<br>

## <a name="virtual-environments"></a>Virtuális környezetek

A Python virtuális környezetek könnyűsúlyú futásidejű és csomagizolációt kínálnak.
 Segíthetnek rendszerezni a projektjeidet azáltal, hogy a telepített Python-csomagokat egy adott környezetkönyvtárban együtt tartják.
A különböző környezetek a Python futásidejének különböző verzióit tárolhatják a projekt- vagy könyvtárfüggőségekkel együtt.
Ez segít elkerülni azokat a hibákat és inkompatibilitásokat, amelyeket az okoz, ha egy könyvtárat az egyik projekthez frissítesz, és az „eltör” egy függőséget egy másikban.

Sok *virtuális környezet* és *virtuális környezet-szerű* eszköz van használatban ma, és egyre növekvő mozgalom, hogy [inline script metaadatokat][PEP723], [dev konténereket][dev containers] vagy a [docker][docker]-t használják a virtuális környezetek helyett.
Fontos kipróbálni a különböző stratégiákat, és megtalálni azt, amelyik illik a fejlesztési stílusodhoz és a projekted igényeihez.
Ne feltételezd, hogy az itt bemutatott stratégiák mindenkire egyformán érvényesek, vagy hogy ezek az egyetlen lehetőségeid.
Az itt nem tárgyalt eszközök általánosabb áttekintéséhez nézd meg [Bas Nijholt blogbejegyzését][bas nihholt], és maradj kíváncsi.


Három jelentős *virtuális környezet* eszközt fogunk itt bemutatni: a Python szabványos könyvtárának [`venv`][venv] eszközét, a harmadik féltől származó [`conda env`][condaenv] eszközt, amely a [`conda`][conda] csomagkezelőt és (_általában_) az Anaconda Python disztribúciót használja, valamint a harmadik féltől származó `pip` + `venv` helyettesítő [`uv`][uv] eszközt.
Mindhárom meglehetősen egyszerűen használható és/vagy telepíthető.

Ezenkívül a [`PyEnv`][pyenv], a [`Poetry`][poetry] és a [virtualenvwrapper][virtualenvwrapper] olyan eszközök, amelyek segíthetnek több Python-verzió és több Python-környezet kezelésében ugyanazon a gépen.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Virtuális környezet létrehozása a `venv`-vel

Virtuális környezet létrehozásához a `venv` használatával lépj be a `cd` paranccsal abba a könyvtárba, ahol a környezeteidet tárolni szeretnéd.
Ennek egy olyan könyvtárnak kell lennie, amely **elkülönül** a projekted kódjától, és amelyet **nem** fogsz verziókezelésbe tenni.
Ezután futtasd a `venv` parancsot annak a mappának a nevével, ahol ezt a konkrét **környezetet** tárolni szeretnéd.
Általános konvenció, hogy ezt a mappát `<project-name-here>_venv`-nek nevezzük:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
A virtuális környezet aktiválásához futtasd a következő parancsot:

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

A virtuális környezet aktiválásához futtasd a következő parancsot:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Miután egy `venv` aktiválva van, `pip` parancsokat futtathatsz csomagtelepítéshez „a környezeten belül”.
A telepített csomagok a `venv` Python-verziójához lesznek társítva, és a `{name_of_virtual_env}/lib` mappában helyezkednek el.

_A deaktiválás_ a `deactivate` szkript meghívásával történhet, amely ugyanabban a könyvtárban található, mint az `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Virtuális környezet létrehozása a `conda` használatával

*A legújabb `conda` verzió a [miniconda][miniconda] segítségével telepíthető.*
Ez a [`conda` csalólap][conda-cheatsheet] nagyon hasznos, akárcsak a [`conda` dokumentáció][conda-docs].

Eredetileg Python csomagkezelőként hozták létre a népszerű [`Anaconda distribution`][anaconda] „tudományos Python” disztribúcióhoz, de a `conda`-t később általánosították és kiterjesztették.
A Conda környezetek hasonlóak a `venv`-ekhez, a fő különbség az, hogy a conda virtuális környezeteket tud létrehozni és csomagokat telepíteni sok más programozási nyelvhez a Python mellett.

A Conda által támogatott nyelvek közé tartozik az `R`, a `JavaScript`, a `Ruby`, a `Fortran`, a `C/C++`, a `Scala`, a `Java` és még sok más.
A conda és venv parancsok összehasonlításáért lásd a conda [parancsreferenciáját][conda command ref].

<br>

#### MacOS/Linux

`conda` környezet létrehozásához írd be a következőt, a `{name of environment}` helyére a választott nevet, a `python={version}` helyére pedig a kívánt Python-verziót írd.
Ezt követően megadhatsz további csomagokat, amelyeket a környezetbe szeretnél telepíteni:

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

A `conda` környezet létrehozása Windows alatt ugyanazokat az általános parancsokat használja, mint Linux/MacOS alatt.
Azonban ajánlott, hogy inkább az Anaconda `cmd` vagy `powershell` parancssorát használd, mintsem a `conda`-t az elérési utadhoz add:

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

Itt találod a `uv` dokumentációját a projektekről: [Projekteken dolgozás az uv-vel][uv-working-on-projects].

`uv` is a Python package + project management tool from [Astral][astral] written in [Rust][rust programming language]ban.
Úgy tervezték, hogy lecserélje a `pip`-et, a `venv`-et, a `poetry`-t és más Python csomagkezelő/függőségkezelő eszközöket.
A `Conda`-val vagy a `Mamba`-val ellentétben az `uv` csak a Pythonra specializálódott.
 Azonban az `uv` támogatja a más nyelveken, például Fortranban írt Python kiterjesztésmodulok építését is.
Az Astral fejleszti a népszerű [Ruff][ruff] lintert és a [TY][ty] eszközt is, amely egy statikus típusellenőrző Python típusannotációkhoz, mindkettő Rustban íródott.


Ahelyett, hogy itt részletekbe mennénk, a [UV dokumentáció][uv documentation] a legjobb forrás a telepítéshez és beállításhoz.

### <a name="virtual-environment-wrapper">Virtuális környezet wrapper

Dokumentumok és háttér: [virtualenvwrapper][virtualenvwrapper].

A `virtualenvwrapper` csomag a `venv` fölött működik, hogy az összes virtuális környezetedet egy helyen kezelje.
 Létrehozhatsz, másolhatsz, törölhetsz és válthatsz a környezetek között linux-szerű parancsokkal, például `lsvirtualenv` (_környezetek listázása_) és `mkvirtualenv` (_környezet létrehozása_).
  Lehetővé teszi további kezelőeszközök hozzáadását kiterjesztések segítségével.
  Sőt, saját kiterjesztéseket is készíthetsz az eszközhöz [ezzel a bemutatóval][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` is the Python fork of the popular `rbenv`/`ruby-build` tools modified for Python.
Lényegében szkriptek és shimek gyűjteménye, amelyek lehetővé teszik a Python-verziók globális és felhasználóspecifikus beállítását.
Igyekszik követni a Unix hagyományát az egyetlen célra szolgáló, diszkrét eszköznek, amely egy dolgot jól csinál.

`pyenv` és a `pyenv` dokumentációja a [GitHubon][pyenv on github] található.


<br><br>


## <a name="editors-and-ides"></a>Szerkesztők és IDE-k
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

A [Visual Studio Code (VS Code)][vscode] egy ingyenes kódszerkesztő, amelyet a Microsoft készített.
Kiváló támogatást nyújt mind a [virtuális/conda környezetekhez][virtual environments in vscode], mind a [`docker`][docker in vscode] eszközhöz (_a [docker bővítményen][vs code docker plugin] keresztül_), és számos különböző bővítménnyel egészíthető ki [teszteléshez][python testing in vscode], [linteléshez][linting python in vscode], [formázáshoz][formatting python in vscode] és [webfejlesztéshez][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python a VS Code-hoz

_Kiterjesztés-azonosító: ms-python.python_

![Python kiterjesztés fejléce a VS Code-ban](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

A Microsoft Python kiterjesztése a hivatalos Microsoft Python kiterjesztés a VS Code-hoz, és erősen ajánlott telepíteni.
Széles funkcióválasztékot kínál, beleértve a környezetkezelést, tesztkezelést, lintelést és debugolást.
A [legutóbbi kiadás][vs code python latest release] óta a MS Python kiterjesztés telepítése letölti a [pylance][vs code pylance] (_népszerű csomag Python kód linteléséhez és validálásához_), a [Python Debugger][python-debugger] és a [Python Environments][python-environments] kiterjesztést is.
(A Jupyter Notebookokkal való munkához a [Jupyter][vs code jupyter] kiterjesztést is telepíteni kell.)

- Egy beállítási útmutató [itt][python extension setup tutorial] érhető el, és a [beállítási referencia][vs code python settings reference] nagyon hasznos.
- A Python-verziók beállításáról/virtuális környezetekkel való munkáról [itt][virtual environments in vscode] találsz információt.
- Az unittest és pytest beállításáról és használatáról VS Code-ban [itt][python testing in vscode] találsz információt.

<br>

### <a name="pycharm"></a>PyCharm

A [PyCharm][pycharm download] egy `IDE` (_integrált fejlesztői környezet_), amelyet a [JetBrains][jetbrains] készített.
 Kifejezetten Pythonra tervezték, és népszerű a szakemberek körében.
 A VS Code-hoz hasonlóan különféle fizetős és ingyenes bővítményekkel, témákkal és formázókkal egészíthető ki.
 A fizetős verzió támogatja a [Django fejlesztést][pycharm django dev], a [Docker fejlesztést][pycharm docker] és az [adatbázis-integrációt][pycharm database tools] is.

- A Python-verziók beállításáról a [Python értelmező konfigurálása][pycharm interpreter config] és a [virtuális környezet konfigurálása][pycharm config venv] részekben találsz információt.

#### Pycharm és Pytest

  - A pytest pycharmmal való beállításának lépései [itt][pycharm pytest docs] találhatók.
  - A Pycharm alapértelmezésben az `unittest`-et használja, ezért telepíteni kell a `pytest`-et abba a környezetbe, amelyet a pycharmmal használsz (_lásd az értelmezőről és környezetről szóló dokumentumokat fentebb_), majd rá kell mutatnod a pycharmot erre.
  - A [tesztek futtatása][pycharm gui running tests] közvetlenül a grafikus felületről nagyon egyszerű, de ne felejtsd el alaposan megnézni a mögöttes [pytest paramétereket][extra-arguments-pytest], hogy a neked tetsző módon legyen beállítva.
  - A pycharmban való tesztfuttatás és debugolás általános dokumentációja [itt][pycharm run tests] található.
  - További debug eszközök és útmutatás [itt][pycharm debugging tools] található.
    -  **figyelmeztetés**:  A `coverage` bővítmény a `pytest`-hez megtöri a pycharm debuggerét.
       További információért lásd a [futtatás/debug konfiguráció: pytest][pycharm debug configuration] részt.

<br>

### <a name="spyder-ide">Spyder IDE

A [Spyder][spyder-ide] egy platformfüggetlen, ingyenes és nyílt forráskódú Python IDE, amelyet a tudományos közösség igényeire szabtak.
Gyakran a Python Anaconda disztribúciójával együtt telepítik, de [önállóan is telepíthető][spyder standalone installers], és bármely Python-verzióval használható.
Az önálló telepítést javasoljuk a maximális rugalmasság és a csomagütközések elkerülése érdekében.

A Spyder teljes mértékben támogatja a `venv` és `conda` környezeteket.
Tartalmaz egy beépített [IPython][ipython] interaktív terminált, egy interaktív debuggert, valamint gazdag támogatást a szerkesztőn belüli grafikonkészítéshez és adatfeltáráshoz.
A [Jupyter Notebookokkal][spyder notebook plugin] és a [tesztelőeszközökkel][spyder unittest plugin] való integrációt közösség által fejlesztett bővítmények biztosítják.
Saját [bővítményeket is írhatsz][writing spyder plugins] a Spyder API használatával.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">telepítési útmutató</a></summary>

  - [Önálló telepítők][spyder standalone installers]
  - [Alternatív telepítési módok][spyder alternate installation]
  - [Megjegyzések a Spyder frissítéséhez][spyder updating install]
  - Spyder [hibaelhárítási útmutató][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">gyorsindítási útmutató</a></summary>

  - [Első lépések videó][spyder first steps]
  - [Futtatás Anacondán keresztül][spyder with Anaconda]
  - [Conda környezet létrehozása kifejezetten a Spyderhez][spyder conda env]

  </details>

- Spyder [GYIK][spyder faq]
- Python [verziók/virtuális környezetek][spyder environments] beállítása a Spyderben
- A Spyder beállítása `unittest` és `pytest` tesztek futtatására a [spyder unittest plugin][spyder unittest plugin] segítségével
- További [spyder bővítmények][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

Az [Emacs][emacs] egy ingyenes, nyílt forráskódú és erősen testreszabható szövegszerkesztő, amelyet Lispben írtak.
Egy remek [telepítési és beállítási útmutató][emacs setup at real python] érhető el a Real Python oldalon.

- Az [Emacs Wiki][emacs wiki python programming] is tartalmaz egy jó útmutatót a Python programozáshoz Emacsszel.
- A [Full Stack Python][emacs at fullstack python] is gyűjtött néhány hasznos információt és linket az Emacs használatának megkezdéséhez.

<br>

### <a name="vim"></a>Vim

A [Vim][vimdotorg] a Unix szabványos `vi` szövegszerkesztőjének ingyenes és „továbbfejlesztett” változata.
Számos operációs rendszeren és Linux/Unix változaton elérhető.
Egy remek [telepítési és beállítási útmutató][vim setup at real python] érhető el a Real Python oldalon, és hasznos csalólapok találhatók a [vimsheet][vim cheat sheet], a [glump][glump vim cheatsheet] és a [rtorr][rtorr vim cheat sheet] oldalakon.


Még ha úgy döntesz is, hogy a Python kód szerkesztése `vim`-ben nem neked való, ajánlott megismerkedni az alapvető parancsokkal.
A `vim` vagy a `vi` gyakran „alap” vagy „alapértelmezett” szövegszerkesztő a Linux és Unix disztribúciókban, és ezeken a rendszereken ez az alapértelmezett szerkesztő a `git` commit üzenetekhez (_többek között_).
Jó eséllyel találod majd magad *nix rendszeren, ahol csak `vi` áll rendelkezésre egy konfigurációs fájl szerkesztéséhez, így ha tudod, hogyan kell [kilépni a vimből][how do I quit vim], az (_legalábbis_) jó önvédelem.

<br>

### <a name="spacemacs"></a>Spacemacs

A [Spacemacs][spacemacs] (_[github repo][spacemacs github repo]_) egy ingyenes, közösségvezérelt Emacs disztribúció, amely egyesíti az Emacs és a Vim funkcionalitását.

- A hivatalos dokumentáció [itt][spacemacs official docs] található.
- Ez a [útmutató][opensource spacemacs guide] az opensource-on gyors áttekintést ad a telepítési és konfigurációs lehetőségekről.
- A spacemacs [python layer][spacemacs python layer] funkciókat ad hozzá a teszteléshez, linteléshez, környezetkezeléshez és kódformázáshoz.

<br>

### <a name="sublime-text"></a>Sublime Text

A [Sublime Text][sublime text 4] egy fizetős szövegszerkesztő kódoláshoz, amelyet a *Sublime HQ Pty Ltd* készített.
Hasonló a [VS Code-hoz](#visual-studio-code), számos [csomaggal és bővítménnyel][sublime package control] a testreszabáshoz.
Saját [bővítményeket is fejleszthetsz][sublime plugin development] a szerkesztőhöz Python használatával.

- Sublime [megvásárlása és telepítése][sublime purchasing and installing].
- Sublime [dokumentáció][sublime official docs] és [támogatási dokumentáció][sublime support docs].
- Sublime [közösségi dokumentáció][sublime community docs].
- A Full Stack Python remek útmutatót kínál a [Sublime Text][sublime at fullstack python] használatához, számos oktatóanyag linkkel.
- A Real Python is kínál egy remek útmutatót a [Sublime Text 3 beállításához][sublime text at real python].
- A Chromium projekt is rendelkezik [beállítási és használati][sublime chromium setup] utasításokkal.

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