# 工具


~~~~exercism/note

這是我們社群中很受歡迎的一系列工具。
這份清單無意規定你該用什麼，也不求完整。
我們認為這些工具都能把工作做好，但當然還有其他同樣優秀的工具。
如果你有推薦的編輯器、IDE、工具或外掛，歡迎你把它加進這份文件。
你也可以到我們的[論壇][forum]開一則討論串，提出修改建議。

[forum]: https://forum.exercism.org
~~~~

---

- [環境](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [虛擬環境包裝工具](#virtual-environment-wrapper)
- [編輯器與 IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [VS Code 的 Python](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


在開始探索之前，請先確認你已安裝近期版本的 Python。
Exercism 網路平台目前支援`Python 3.11 - 3.15.2`（_練習與測試_）以及`Python 3.15.2`（_工具_）。
我們的線上測試執行器目前使用`pytest 9.2.0`。
我們的線上分析器使用`pylint 4.1.5`。
在本地使用不同版本的`Python`、`pytest`或`pylint`，得到的結果可能與網站不同。
如需更多資訊，請參閱[在本地安裝 Python][Installing Python locally]。

<br>

## <a name="virtual-environments"></a>虛擬環境

Python 虛擬環境提供輕量的執行環境與套件隔離。
它們能把你安裝的 Python 套件集中放在特定的環境目錄裡，藉此幫你整理專案。
不同的環境可以各自保存不同版本的 Python 執行環境，以及專案或函式庫的相依套件。
這能避免因為升級某個專案的函式庫、卻「弄壞」另一個專案的相依套件，而造成的 bug 與不相容問題。

現今有許多*虛擬環境*與*類虛擬環境*工具在使用，也有越來越多人改用[行內指令碼中繼資料][PEP723]、[開發容器][dev containers]或 [docker][docker] 來取代虛擬環境。
嘗試各種不同的策略、找出適合你開發風格與專案需求的作法，是很重要的。
別以為這裡的策略一體適用，也別以為它們是你唯一的選擇。
如果想更全面地了解這裡未涵蓋的工具，可以看看 [Bas Nijholt 的這篇部落格文章][bas nihholt]，並保持好奇心。


這裡會介紹三種主要的*虛擬環境*工具：Python 標準函式庫的 [`venv`][venv]、第三方工具 [`conda env`][condaenv]（使用 [`conda`][conda] 套件管理器，通常搭配 Anaconda Python 發行版），以及第三方工具、`pip` + `venv` 的替代品 [`uv`][uv]。
這三種工具的使用和／或安裝都相當簡單。

此外，[`PyEnv`][pyenv]、[`Poetry`][poetry] 和 [virtualenvwrapper][virtualenvwrapper] 也能協助你在同一台機器上管理多個 Python 版本與多個 Python 環境。

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>使用 `venv` 建立虛擬環境

若要使用`venv`建立虛擬環境，請先`cd`到你想要存放環境的目錄。
這個目錄應該**與**專案程式碼**分開**，而且你**不會**把它納入版本控制。
接著，執行`venv`指令，並帶上你想用來存放這個特定**環境**的資料夾名稱。
常見的慣例是把該資料夾命名為`<project-name-here>_venv`：

#### Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
若要啟用虛擬環境，請執行以下指令：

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

若要啟用虛擬環境，請執行以下指令：

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

一旦啟用了`venv`，你就能在環境「裡面」執行`pip`指令來安裝套件。
安裝的套件會與該`venv`的 Python 版本關聯，並存放在`{name_of_virtual_env}/lib`裡。

_停用_虛擬環境可以透過呼叫`deactivate`指令碼來完成，它與`activate`位於同一個目錄。

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>使用 `conda` 建立虛擬環境

*最新版的`conda`可以透過 [miniconda][miniconda] 安裝。*
這份[`conda`速查表][conda-cheatsheet]非常實用，[`conda`文件][conda-docs]也一樣。

`conda`最初是為了熱門的「科學 Python」[`Anaconda distribution`][anaconda] 而建立的 Python 套件管理器，後來被通用化並擴充。
Conda 環境與`venv`類似，關鍵差異在於 conda 除了 Python 之外，還能為許多其他程式語言建立虛擬環境並安裝套件。

Conda 支援的語言包括`R`、`JavaScript`、`Ruby`、`Fortran`、`C/C++`、`Scala`、`Java` 等。
想比較 conda 與 venv 的指令，請參閱 conda 的[指令參考][conda command ref]。

<br>

#### MacOS/Linux

若要建立`conda`環境，請輸入以下內容，並把`{name of environment}`替換成你選擇的名稱、把`python={version}`替換成你想要的 Python 版本。
後面可以接著列出你希望安裝到該環境裡的任何其他套件：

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

在 Windows 上建立`conda`環境所使用的指令，大致與 Linux/MacOS 相同。
不過，建議你使用 Anaconda 的`cmd`或`powershell`提示字元，而不是把`conda`加進你的路徑：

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

`uv`關於專案的文件在這裡：[使用 uv 開發專案][uv-working-on-projects]

`uv`是 [Astral][astral] 推出、以 [Rust][rust programming language] 撰寫的 Python 套件與專案管理工具。
它的設計目標是取代`pip`、`venv`、`poetry`以及其他 Python 封裝／相依性管理工具。
與`Conda`或`Mamba`不同，`uv`是專門為 Python 量身打造。
不過，`uv`確實支援建置以其他語言（例如 Fortran）撰寫的 Python 擴充模組。
Astral 也是熱門 linter [Ruff][ruff] 與 Python 型別提示靜態型別檢查器 [TY][ty] 的開發者，兩者都以 Rust 撰寫。


這裡就不詳細說明了，安裝與設定的最佳來源是 [UV 文件][uv documentation]。

### <a name="virtual-environment-wrapper">虛擬環境包裝工具

文件與背景資訊：[virtualenvwrapper][virtualenvwrapper]。

`virtualenvwrapper`套件建構在`venv`之上，讓你在一處管理所有的虛擬環境。
你可以用類似 Linux 的指令，例如`lsvirtualenv`（_列出環境_）和`mkvirtualenv`（_建立環境_），來建立、複製、刪除與切換環境。
它也讓你能透過擴充套件加入其他管理工具。
你甚至可以用[這個教學][venv wrapper tutorial]為這個工具建立自己的擴充套件。

<br>

### <a name="pyenv"></a>PyEnv

`pyenv`是熱門工具`rbenv`／`ruby-build`為了 Python 修改而成的 Python 分支。
它基本上是一組指令碼與 shim，讓你能在全域與個別使用者層級設定 Python 版本。
它試著遵循 Unix 的傳統：一個單一用途、低調不擾人的工具，把一件事做好。

`pyenv`與`pyenv`文件可以在 [GitHub][pyenv on github] 上找到。


<br><br>


## <a name="editors-and-ides"></a>編輯器與 IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code（VS Code）][vscode] 是 Microsoft 開發的免費程式碼編輯器。
它同時對[虛擬環境／conda 環境][virtual environments in vscode] 以及 [`docker`][docker in vscode]（_透過 [docker 外掛][vs code docker plugin]_）提供絕佳支援，還能用許多不同的外掛來擴充，涵蓋[測試][python testing in vscode]、[linting][linting python in vscode]、[格式化][formatting python in vscode] 和[網頁開發][python web dev in vscode]。

#### <a name="python-for-vs-code"></a>VS Code 的 Python

_擴充功能 ID：ms-python.python_

![VS Code 上的 Python 擴充功能標頭](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Microsoft 的 Python 擴充功能是 Microsoft 官方推出、適用於 VS Code 的 Python 擴充功能，非常推薦安裝。
它功能廣泛，包括環境管理、測試管理、linting 和除錯。
從[最新版本][vs code python latest release] 開始，安裝 MS Python 擴充功能時也會一併下載 [pylance][vs code pylance]（_用來 linting 與驗證 Python 程式碼的熱門套件_）、[Python Debugger][python-debugger] 和 [Python Environments][python-environments]。
（若要使用 Jupyter Notebooks，還需要一併安裝 [Jupyter][vs code jupyter] 擴充功能。）

- 設定教學在[這裡][python extension setup tutorial]，而[設定參考][vs code python settings reference] 也非常實用。
- 關於設定 Python 版本／使用虛擬環境的資訊，可以在[這裡][virtual environments in vscode] 找到。
- 關於在 VS Code 中設定與使用 unittest 和 pytest 的資訊，可以在[這裡][python testing in vscode] 找到。

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] 是 [JetBrains][jetbrains] 打造的 `IDE`（_整合開發環境_）。
它是專為 Python 打造的，在專業人士之間很受歡迎。
和 VS Code 一樣，它能用各種付費與免費外掛、佈景主題和格式化工具來擴充。
付費版還支援 [Django 開發][pycharm django dev]、[Docker 開發][pycharm docker] 和[資料庫整合][pycharm database tools]。

- 關於設定 Python 版本的資訊，可以在[設定 Python 翻譯員][pycharm interpreter config] 和[設定虛擬環境][pycharm config venv] 中找到。

#### PyCharm 與 Pytest

  - 在 PyCharm 中設定 pytest 的步驟可以在[這裡][pycharm pytest docs] 找到。
  - PyCharm 預設使用`unittest`，所以你必須把`pytest`安裝到與 PyCharm 搭配使用的環境中（_請見上面的翻譯員與環境文件_），然後把 PyCharm 指向它。
  - 直接從圖形介面[執行測試][pycharm gui running tests] 真的很簡單，但別忘了好好看一下底層的 [pytest 參數][extra-arguments-pytest]，把它設定成你喜歡的樣子。
  - 在 PyCharm 中執行測試與除錯的一般文件可以在[這裡][pycharm run tests] 找到。
    - 其他除錯工具與指引可以在[這裡][pycharm debugging tools] 找到。
    -  **警告**：`pytest`的`coverage`外掛會弄壞 PyCharm 的除錯器。
      詳情請參閱[執行／偵錯設定：pytest][pycharm debug configuration]。

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] 是專為科學社群打造、跨平台的免費開源 Python IDE。
它通常隨 Anaconda 的 Python 發行版一起提供，但也可以[單獨安裝][spyder standalone installers] 並搭配任何 Python 版本使用。
我們建議單獨安裝，以確保最大的彈性，並避免套件衝突。

Spyder 完整支援`venv`和`conda`環境。
它內建整合的 [IPython][ipython] 互動式終端機、互動式除錯器，以及豐富的編輯器內繪圖與資料探索支援。
與 [Jupyter Notebooks][spyder notebook plugin] 和[測試工具][spyder unittest plugin] 的整合，則透過社群開發的外掛來提供。
你也可以使用 Spyder API 撰寫[自己的外掛][writing spyder plugins]。


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">安裝指南</a></summary>

  - [獨立安裝程式][spyder standalone installers]
  - [其他安裝方式][spyder alternate installation]
  - [升級 Spyder 的注意事項][spyder updating install]
  - Spyder [疑難排解指南][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">快速入門指南</a></summary>

  - [第一步影片][spyder first steps]
  - [透過 Anaconda 執行][spyder with Anaconda]
  - [為 Spyder 建立專用的 conda 環境][spyder conda env]

  </details>

- Spyder [常見問題][spyder faq]
- 在 Spyder 中設定 Python [版本／虛擬環境][spyder environments]
- 透過 [spyder unittest 外掛][spyder unittest plugin] 設定 Spyder 以執行`unittest`與`pytest`測試
- 其他 [spyder 外掛][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] 是以 Lisp 撰寫、免費且開源、高度可自訂的文字編輯器。
Real Python 上有一份很棒的[安裝與設定指南][emacs setup at real python]。

- [Emacs Wiki][emacs wiki python programming] 也有一份用 Emacs 寫 Python 的優良指南。
- [Full Stack Python][emacs at fullstack python] 也蒐集了一些開始使用 Emacs 的好資訊與連結。

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] 是 Unix 標準`vi`文字編輯器的免費「改良」版。
它可以在各式各樣的作業系統與 Linux/Unix 版本上取得。
Real Python 上有一份很棒的[安裝與設定指南][vim setup at real python]，實用的速查表則可以在 [vimsheet][vim cheat sheet]、[glump][glump vim cheatsheet] 和 [rtorr][rtorr vim cheat sheet] 找到。


即使你決定不用`vim`編輯 Python 程式碼，還是建議你熟悉一組基本指令。
`vim`或`vi`經常是 Linux 與 Unix 發行版中「基本」或「預設」的文字編輯器，在這些系統上也是`git`提交訊息（_以及其他用途_）的預設編輯器。
你很有可能發現自己身處某個 *nix 系統上，只能靠`vi`來編輯設定檔，所以知道如何[離開 vim][how do I quit vim]（_至少_）是很好的自我防衛。

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs]（_[github 儲存庫][spacemacs github repo]_）是由社群驅動的免費 Emacs 發行版，結合了 Emacs 與 Vim 的功能。

- 官方文件可以在[這裡][spacemacs official docs] 找到。
- opensource 上的這篇[指南][opensource spacemacs guide] 簡要介紹了安裝與設定選項。
- spacemacs 的 [python layer][spacemacs python layer] 新增了測試、linting、環境管理與程式碼格式化的功能。

<br>

### <a name="sublime-text"></a>Sublime Text

[Sublime Text][sublime text 4] 是 *Sublime HQ Pty Ltd* 推出、用於寫程式的付費文字編輯器。
它與 [VS Code](#visual-studio-code) 類似，有許多[套件與外掛][sublime package control] 可以用來客製化。
你也可以用 Python 為這個編輯器[開發自己的外掛][sublime plugin development]。

- [購買與安裝][sublime purchasing and installing] Sublime。
- Sublime [文件][sublime official docs] 與[支援文件][sublime support docs]。
- Sublime [社群文件][sublime community docs]。
- Full Stack Python 有一份很棒的 [Sublime Text][sublime at fullstack python] 指南，內含許多教學連結。
- Real Python 也提供了一份很棒的[設定 Sublime Text 3][sublime text at real python] 指南。
- Chromium 專案也有[設定與使用][sublime chromium setup] 的說明。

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
[python-debugger]: https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy
[python-environments]: https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-python-envs
[python web dev in vscode]: https://code.visualstudio.com/docs/python/tutorial-django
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