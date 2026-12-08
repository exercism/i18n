# ツール


~~~~exercism/note

これは、コミュニティで人気のあるツールを集めたものです。
特定のツールを推奨したり、すべてを網羅したりすることを目的としたものではありません。
これらのツールはそれぞれの役割をしっかり果たしていると思いますが、ほかにも優れたツールがきっとあるはずです。
おすすめのエディター、IDE、ツール、プラグインがあれば、このドキュメントに追加してみてください。
変更を提案するには、[フォーラム][forum]でスレッドを立ててください。

[forum]: https://forum.exercism.org

~~~~

---

- [環境](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [仮想環境ラッパー](#virtual-environment-wrapper)
- [エディターとIDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Visual Studio Code用のPython](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


探検を始める前に、最近のバージョンのPythonがインストールされていることを確認してください。
ExercismのWebプラットフォームは現在、`Python 3.11 - 3.15.2`（_演習とテスト_）と`Python 3.15.2`（_ツール_）をサポートしています。
オンラインのテストランナーは現在、`pytest 9.2.0`を使用しています。
オンラインのアナライザーは`pylint 4.1.5`を使用しています。
ローカルで別のバージョンの`Python`、`pytest`、`pylint`を使うと、ウェブサイトとは異なる結果になることがあります。
詳しくは、[Pythonのローカルへのインストール][Installing Python locally]を参照してください。

<br>

## <a name="virtual-environments"></a>仮想環境

Pythonの仮想環境は、軽量なランタイムとパッケージの分離を提供します。
特定の環境ディレクトリの中にインストールしたPythonパッケージをまとめておくことで、プロジェクトを整理するのに役立ちます。
環境ごとに、Pythonランタイムの異なるバージョンと、プロジェクトやライブラリの依存関係を一緒に保持できます。
これは、あるプロジェクトのためにライブラリをアップグレードしたことで別のプロジェクトの依存関係が「壊れる」ことによるバグや非互換性を避けるのに役立ちます。

現在、多くの*仮想環境*や*仮想環境に似た*ツールが使われており、仮想環境の代わりに[インラインスクリプトメタデータ][PEP723]、[開発コンテナー][dev containers]、[Docker][docker]を使おうという動きが高まっています。
さまざまな戦略を試して、自分の開発スタイルやプロジェクトのニーズに合うものを見つけることが大切です。
ここで紹介する戦略が万能だったり、唯一の選択肢だったりすると考えないでください。
ここで取り上げていないツールのより一般的な概要については、[Bas Nijholtによるこのブログ記事][bas nihholt]をチェックして、好奇心を持ち続けてください。


ここでは、3つの主要な*仮想環境*ツールを取り上げます。Python標準ライブラリの[`venv`][venv]、サードパーティの[`conda env`][condaenv]（[`conda`][conda]パッケージマネージャーと、_通常は_Anaconda Pythonディストリビューションを使います）、そしてサードパーティの`pip` + `venv`の代替である[`uv`][uv]です。
どれも、使い方もインストールもかなり簡単です。

さらに、[`PyEnv`][pyenv]、[`Poetry`][poetry]、[virtualenvwrapper][virtualenvwrapper]は、同じマシン上で複数のバージョンのPythonと複数のPython環境を管理するのに役立つツールです。

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>`venv`で仮想環境を作成する

`venv`を使って仮想環境を作成するには、環境を保存したいディレクトリに`cd`します。
これは、プロジェクトのコードとは**別の**ディレクトリであるべきで、ソース管理に**チェックインしない**ディレクトリにします。
次に、この特定の**環境**を保存したいフォルダーの名前を付けて`venv`コマンドを実行します。
一般的な慣習では、そのフォルダーを`<project-name-here>_venv`と呼びます。

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
仮想環境を有効化するには、次のコマンドを実行します。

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

仮想環境を有効化するには、次のコマンドを実行します。

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

`venv`を有効化すると、環境の「内側」でパッケージをインストールするための`pip`コマンドを実行できます。
インストールされたパッケージは、`venv`のPythonのバージョンに関連付けられ、`{name_of_virtual_env}/lib`の中に配置されます。

仮想環境の_無効化_は、`activate`と同じディレクトリにある`deactivate`スクリプトを呼び出すことで行えます。

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>`conda`を使って仮想環境を作成する

*最新の`conda`バージョンは[miniconda][miniconda]からインストールできます。*
この[`conda`チートシート][conda-cheatsheet]はとても役立ちます。 [`conda`ドキュメント][conda-docs]も同様です。

もともとは「科学的なPython」として人気のある[`Anaconda distribution`][anaconda]のためのPythonパッケージマネージャーとして作られた`conda`は、後に一般化され拡張されました。
Conda環境は`venv`に似ていますが、大きな違いは、condaはPythonに加えて多くのプログラミング言語の仮想環境を作成し、パッケージをインストールできることです。

Condaがサポートする言語には、`R`、`JavaScript`、`Ruby`、`Fortran`、`C/C++`、`Scala`、`Java`などがあります。
condaとvenvのコマンドの比較については、condaの[コマンドリファレンス][conda command ref]を参照してください。

<br>

#### MacOS/Linux

`conda`環境を作成するには、`{name of environment}`を任意の名前に、`python={version}`を希望するPythonのバージョンに置き換えて、次のように入力します。
この後に、環境内にインストールしたい追加のパッケージを続けて指定できます。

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

Windowsで`conda`環境を作成するには、Linux/MacOSと同じ一般的なコマンドを使います。
ただし、`conda`をパスに追加するよりも、Anacondaの`cmd`または`powershell`プロンプトを使うことをおすすめします。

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

`uv`のプロジェクトについてのドキュメントは、[Working on Projects with uv][uv-working-on-projects]にあります。

`uv`は、[Rust][rust programming language]で書かれた[Astral][astral]製の、Pythonのパッケージおよびプロジェクト管理ツールです。
`pip`、`venv`、`poetry`、その他のPythonのパッケージ／依存関係管理ツールを置き換えるために設計されました。
`Conda`や`Mamba`とは違い、`uv`はPythonだけに特化しています。ただし`uv`は、Fortranなど他の言語で書かれたPython拡張モジュールのビルドには対応しています。
Astralはまた、人気のある[Ruff][ruff]リンターと、Pythonの型ヒントのための静的型チェッカー[TY][ty]の開発元でもあり、どちらもRustで書かれています。


ここで詳しく説明するよりも、インストールとセットアップについては[UVドキュメント][uv documentation]が最良の情報源です。

### <a name="virtual-environment-wrapper">仮想環境ラッパー

ドキュメントと背景: [virtualenvwrapper][virtualenvwrapper]。

`virtualenvwrapper`パッケージは`venv`の上で動作し、すべての仮想環境を1か所で管理します。
`lsvirtualenv`（_環境を一覧表示する_）や`mkvirtualenv`（_環境を作成する_）のようなLinux風のコマンドで、環境の作成、コピー、削除、切り替えができます。
また、拡張機能を使って追加の管理ツールを追加することもできます。
[このチュートリアル][venv wrapper tutorial]を使って、ツールの独自の拡張機能を作成することもできます。

<br>

### <a name="pyenv"></a>PyEnv

`pyenv`は、人気のある`rbenv`／`ruby-build`ツールをPython用に改変したPythonフォークです。
本質的には、グローバルおよびユーザーごとの両方の単位でPythonのバージョンを設定できるようにする、スクリプトとシムの集合です。
一つのことをうまくこなす、単一目的で控えめなツールというUnixの伝統に従おうとしています。

`pyenv`と`pyenv`のドキュメントは[GitHub][pyenv on github]にあります。


<br><br>


## <a name="editors-and-ides"></a>エディターとIDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code（VS Code）][vscode]は、Microsoftが作った無料のコードエディターです。
[仮想環境／conda環境][virtual environments in vscode]と、[`docker`][docker in vscode]（_[dockerプラグイン][vs code docker plugin]経由_）の両方をしっかりサポートしており、[テスト][python testing in vscode]、[リンティング][linting python in vscode]、[フォーマット][formatting python in vscode]、[Web開発][python web dev in vscode]のためのさまざまなプラグインで拡張できます。

#### <a name="python-for-vs-code"></a>VS Code用のPython

_拡張機能ID: ms-python.python_

![VS CodeのPython拡張機能のヘッダー](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

MicrosoftのPython拡張機能は、VS Code向けのMicrosoft公式Python拡張機能で、インストールを強くおすすめします。
環境管理、テスト管理、リンティング、デバッグなど、幅広い機能を備えています。
[最新リリース][vs code python latest release]の時点では、MS Python拡張機能をインストールすると、[pylance][vs code pylance]（_Pythonコードのリンティングと検証のための人気パッケージ_）、[Python Debugger][python-debugger]、[Python Environments][python-environments]もダウンロードされます。
（Jupyter Notebookを扱う場合は、[Jupyter][vs code jupyter]拡張機能もあわせてインストールする必要があります。）

- セットアップのチュートリアルは[こちら][python extension setup tutorial]にあり、[設定リファレンス][vs code python settings reference]もとても役立ちます。
- Pythonのバージョンの設定や仮想環境の扱い方については、[こちら][virtual environments in vscode]をご覧ください。
- VS Codeでunittestとpytestを設定して扱う方法については、[こちら][python testing in vscode]をご覧ください。

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download]は、[JetBrains][jetbrains]が作った`IDE`（_統合開発環境_）です。
Pythonのために作られており、プロの間で人気があります。
VS Codeと同様に、有料・無料のさまざまなプラグイン、テーマ、フォーマッターで拡張できます。
有料版では、[Django開発][pycharm django dev]、[Docker開発][pycharm docker]、[データベース連携][pycharm database tools]もサポートしています。

- Pythonのバージョンの設定方法については、[Pythonインタープリターの設定][pycharm interpreter config]と[仮想環境の設定][pycharm config venv]にあります。

#### PyCharmとPytest

  - PyCharmでpytestを設定する手順は[こちら][pycharm pytest docs]にあります。
  - PyCharmはデフォルトで`unittest`を使うので、PyCharmで使っている環境に`pytest`をインストールし（_上記のインタープリターと環境のドキュメントを参照_）、PyCharmにその場所を指定する必要があります。
  - GUIから直接[テストを実行する][pycharm gui running tests]のはとても簡単ですが、好みに合わせて設定できるよう、基になる[pytestパラメーター][extra-arguments-pytest]をよく確認するのを忘れないでください。
  - PyCharmでテストを実行しデバッグするための一般的なドキュメントは[こちら][pycharm run tests]にあります。

  - 追加のデバッグツールとガイダンスは[こちら][pycharm debugging tools]にあります。
    -  **警告**:  `pytest`の`coverage`プラグインはPyCharmのデバッガーを壊します。
       詳しくは[実行／デバッグ構成: pytest][pycharm debug configuration]を参照してください。

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide]は、科学コミュニティ向けに作られた、クロスプラットフォームの無料かつオープンソースのPython IDEです。
通常はAnacondaのPythonディストリビューションに含まれていますが、[単体でインストール][spyder standalone installers]して、どのバージョンのPythonでも使えます。
最大限の柔軟性を確保し、パッケージの競合が起きないようにするために、単体でのインストールをおすすめします。

Spyderは`venv`と`conda`の環境を完全にサポートしています。
統合された[IPython][ipython]対話型ターミナル、対話型デバッガー、エディター内でのグラフ作成とデータ探索のための豊富なサポートを備えています。
[Jupyter Notebook][spyder notebook plugin]や[テストツール][spyder unittest plugin]との連携は、コミュニティが開発したプラグインによって提供されます。
Spyder APIを使って、[独自のプラグイン][writing spyder plugins]を書くこともできます。


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">インストールガイド</a></summary>

  - [単体インストーラー][spyder standalone installers]
  - [その他のインストール方法][spyder alternate installation]
  - [Spyderのアップグレードに関する注意][spyder updating install]
  - Spyder [トラブルシューティングガイド][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">クイックスタートガイド</a></summary>

  - [はじめの一歩の動画][spyder first steps]
  - [Anaconda経由での実行][spyder with Anaconda]
  - [Spyder専用のconda環境の作成][spyder conda env]

  </details>

- Spyderの[よくある質問][spyder faq]
- SpyderでPythonの[バージョン／仮想環境][spyder environments]を設定する
- [spyder unittestプラグイン][spyder unittest plugin]経由で`unittest`と`pytest`のテストを実行するようにSpyderを設定する
- その他の[spyderプラグイン][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs]は、Lispで書かれた、無料でオープンソースの高度にカスタマイズ可能なテキストエディターです。
優れた[インストールとセットアップのガイド][emacs setup at real python]がReal Pythonにあります。

- [Emacs Wiki][emacs wiki python programming]にも、EmacsでPythonプログラミングを行うための良いガイドがあります。
- [Full Stack Python][emacs at fullstack python]にも、Emacsを始めるための良い情報とリンクがまとめられています。

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg]は、Unix標準の`vi`テキストエディターの無料の「改良版」です。
さまざまなオペレーティングシステムやLinux／Unix系で利用できます。
優れた[インストールとセットアップのガイド][vim setup at real python]がReal Pythonにあり、便利なチートシートが[vimsheet][vim cheat sheet]、[glump][glump vim cheatsheet]、[rtorr][rtorr vim cheat sheet]にあります。


`vim`でPythonコードを編集するのは自分には合わないと判断したとしても、基本的なコマンドのセットに慣れておくことをおすすめします。
`vim`や`vi`は、LinuxやUnixのディストリビューションで「基本」または「デフォルト」のテキストエディターであることが多く、そうしたシステムでは`git`のコミットメッセージ（_ほかにもいろいろありますが_）のデフォルトエディターです。
*nixシステムで、`vi`しか使えない状態で設定ファイルを編集しなければならなくなる可能性は十分にあります。ですから、[vimを終了する][how do I quit vim]方法を知っておくことは、（_少なくとも_）良い自己防衛になります。

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs]（_[GitHubリポジトリ][spacemacs github repo]_）は、EmacsとVim両方の機能を組み合わせた、無料のコミュニティ主導のEmacsディストリビューションです。

- 公式ドキュメントは[こちら][spacemacs official docs]にあります。
- opensourceのこの[ガイド][opensource spacemacs guide]では、インストールと設定のオプションを簡単に説明しています。
- spacemacsの[pythonレイヤー][spacemacs python layer]は、テスト、リンティング、環境管理、コードフォーマットの機能を追加します。

<br>

### <a name="sublime-text"></a>Sublime Text

[Sublime Text][sublime text 4]は、*Sublime HQ Pty Ltd*が作った、有料のコーディング用テキストエディターです。
[VS Code](#visual-studio-code)に似ており、カスタマイズ用の[パッケージとプラグイン][sublime package control]が多数あります。
Pythonを使って、このエディター用の[独自のプラグインを開発する][sublime plugin development]こともできます。

- Sublimeの[購入とインストール][sublime purchasing and installing]。
- Sublimeの[ドキュメント][sublime official docs]と[サポートドキュメント][sublime support docs]。
- Sublimeの[コミュニティドキュメント][sublime community docs]。
- Full Stack Pythonには[Sublime Text][sublime at fullstack python]に関する優れたガイドがあり、チュートリアルへのリンクも多数あります。
- Real Pythonも、[Sublime Text 3のセットアップ][sublime text at real python]に関する優れたガイドを提供しています。
- Chromiumプロジェクトにも[セットアップと使用方法][sublime chromium setup]の手順があります。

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
[extra-arguments-pytest]: https://exercism.org/docs/tracks/python/tests#h-extra-arguments
[emacs]: https://www.gnu.org/software/emacs/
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