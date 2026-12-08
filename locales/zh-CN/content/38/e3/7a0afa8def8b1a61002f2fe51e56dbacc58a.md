# 工具


~~~~exercism/note

这里收集了社区中一些广受欢迎的工具。
它既不具有规定性，也不追求面面俱到。
我们认为这些工具都能很好地完成各自的工作，但肯定还有其他同样优秀的工具。
如果你有编辑器、集成开发环境、工具或插件的推荐，欢迎把它添加到本文档。
你可以在我们的[论坛][forum]中发起一个讨论来提出修改。

[forum]: https://forum.exercism.org
~~~~

---

- [环境](#virtual-environments)
  - [venv](#creating-a-virtual-environment-with-venv)
  - [conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [虚拟环境包装工具](#virtual-environment-wrapper)
- [编辑器与集成开发环境](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [VS Code 的 Python](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


在开始探索之前，请确保你安装了较新版本的 Python。
Exercism 网站平台目前支持 `Python 3.11 - 3.15.2`（_练习和测试_）和 `Python 3.15.2`（_工具_）。
我们的在线测试运行器目前使用 `pytest 9.2.0`。
我们的在线分析器使用 `pylint 4.1.5`。
在本地使用不同版本的 `Python`、`pytest` 或 `pylint`，得到的结果可能与网站上的不同。
更多信息请参阅[在本地安装 Python][Installing Python locally]。

<br>

## <a name="virtual-environments"></a>虚拟环境

Python 虚拟环境提供了轻量级的运行时和包隔离。
它可以帮助你整理项目，把你安装的 Python 包集中放在某个特定的环境目录里。
不同的环境可以保存不同版本的 Python 运行时，以及各自的项目或库依赖。
这样可以避免因为给某个项目升级某个库、却“破坏”了另一个项目的依赖而引发的 bug 和不兼容问题。

如今在用的*虚拟环境*和*类虚拟环境*工具非常多，而且用[内联脚本元数据][PEP723]、[dev containers][dev containers] 或 [docker][docker] 来替代虚拟环境的做法也越来越流行。
重要的是多尝试不同的策略，找到适合你开发风格和项目需求的那一种。
不要以为这里的策略是放之四海而皆准的，也别以为它们是你唯一的选择。
如果想了解这里没有提到的更多工具，可以看看 [Bas Nijholt 的这篇博客文章][bas nihholt]，并保持好奇心。


这里我们要介绍三种主要的*虚拟环境*工具：Python 标准库中的 [`venv`][venv]、第三方的 [`conda env`][condaenv]（使用 [`conda`][conda] 包管理器以及（_通常_）Anaconda Python 发行版），还有第三方用来替代 `pip` + `venv` 的 [`uv`][uv]。
这三种工具使用和/或安装起来都相当简单。

此外，[`PyEnv`][pyenv]、[`Poetry`][poetry] 和 [virtualenvwrapper][virtualenvwrapper] 也能帮你在一台机器上管理多个 Python 版本和多个 Python 环境。

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>用 `venv` 创建虚拟环境

要用 `venv` 创建虚拟环境，先 `cd` 到你想存放环境的目录。
这个目录应当**与项目代码分开**，而且**不要**把它提交到版本控制。
接下来，运行 `venv` 命令，并给出你想存放这个特定**环境**的文件夹名称。
常见的约定是把这个文件夹命名为 `<project-name-here>_venv`：

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
要激活虚拟环境，请运行以下命令：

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

要激活虚拟环境，请运行以下命令：

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

`venv` 激活后，你就可以在环境“内部”运行 `pip` 命令来安装包。
安装的包会与这个 `venv` 的 Python 版本关联，并存放在 `{name_of_virtual_env}/lib` 里面。

要*停用*虚拟环境，可以调用 `deactivate` 脚本，它和 `activate` 位于同一个目录。

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>用 `conda` 创建虚拟环境

*最新版本的 `conda` 可以通过 [miniconda][miniconda] 安装。*
这份 [`conda` 速查表][conda-cheatsheet]非常有用，[`conda` 文档][conda-docs]也一样。

`conda` 最初是作为“科学 Python”的流行发行版 [`Anaconda distribution`][anaconda] 的 Python 包管理器而创建的，后来被通用化并不断扩展。
conda 环境与 `venv` 类似，关键区别在于 conda 除了 Python 之外，还能为许多其他编程语言创建虚拟环境并安装包。

conda 支持的语言包括 `R`、`JavaScript`、`Ruby`、`Fortran`、`C/C++`、`Scala`、`Java` 等。
想比较 conda 和 venv 的命令，可以查看 conda 的[命令参考][conda command ref]。

<br>

#### MacOS/Linux

要创建 `conda` 环境，请输入以下命令，把 `{name of environment}` 换成你选定的名称，把 `python={version}` 换成你想要的 Python 版本。
后面还可以跟上你想在环境里安装的其他包：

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

在 Windows 上创建 `conda` 环境使用的命令与 Linux/MacOS 基本相同。
不过，建议使用 Anaconda 的 `cmd` 或 `powershell` 提示符，而不是把 `conda` 加入 PATH：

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

这里是 `uv` 关于项目的文档：[Working on Projects with uv][uv-working-on-projects]

`uv` 是 [Astral][astral] 用 [Rust][rust programming language] 编写的 Python 包与项目管理工具。
它的设计目标是取代 `pip`、`venv`、`poetry` 以及其他 Python 打包和依赖管理工具。
与 `Conda` 或 `Mamba` 不同，`uv` 只专注于 Python。
不过，`uv` 确实支持构建用 Fortran 等其他语言编写的 Python 扩展模块。
Astral 也是流行的 [Ruff][ruff] linter 和 [TY][ty]（一个用于 Python 类型提示的静态类型检查器）的开发者，两者都用 Rust 编写。


这里就不展开细讲了，[UV 文档][uv documentation]是你了解安装和配置的最佳来源。

### <a name="virtual-environment-wrapper">虚拟环境包装工具

文档和背景资料：[virtualenvwrapper][virtualenvwrapper]。

`virtualenvwrapper` 包在 `venv` 之上工作，让你能在一个地方管理所有虚拟环境。
你可以用 `lsvirtualenv`（_列出所有环境_）和 `mkvirtualenv`（_创建一个环境_）这类类 Unix 命令来创建、复制、删除和切换环境。
它还允许你通过扩展添加额外的管理工具。
你甚至可以通过[这个教程][venv wrapper tutorial]为它编写自己的扩展。

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` 是流行的 `rbenv`/`ruby-build` 工具为 Python 修改而来的分支。
它本质上是一组脚本和 shim，让你可以在全局和用户级别设置 Python 版本。
它力求遵循 Unix 的传统：一个单一用途、不张扬的工具，把一件事做好。

`pyenv` 以及 `pyenv` 文档可以在 [GitHub][pyenv on github] 上找到。


<br><br>


## <a name="editors-and-ides"></a>编辑器与集成开发环境
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual studio code (VS Code)][vscode] 是 Microsoft 推出的免费代码编辑器。
它对[虚拟环境/conda 环境][virtual environments in vscode]以及 [`docker`][docker in vscode]（_通过 [docker 插件][vs code docker plugin]_）都提供了出色的支持，还能通过许多不同的插件扩展出[测试][python testing in vscode]、[代码检查][linting python in vscode]、[格式化][formatting python in vscode]和 [Web 开发][python web dev in vscode]等功能。

#### <a name="python-for-vs-code"></a>VS Code 的 Python

_扩展 ID：ms-python.python_

![VS Code 上的 Python 扩展标题](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Microsoft 的 Python 扩展是 Microsoft 官方的 VS Code Python 扩展，强烈推荐安装。
它功能丰富，包括环境管理、测试管理、代码检查和调试。
从[最新版本][vs code python latest release]开始，安装 MS Python 扩展时还会一并下载 [pylance][vs code pylance]（_一个用于检查和验证 Python 代码的流行包_）、[Python Debugger][python-debugger] 和 [Python Environments][python-environments]。
（如果要用 Jupyter Notebook，还需要另外安装 [Jupyter][vs code jupyter] 扩展。）

- 设置教程见[这里][python extension setup tutorial]，[设置参考][vs code python settings reference]也非常有用。
- 关于设置 Python 版本和处理虚拟环境的信息见[这里][virtual environments in vscode]。
- 关于在 VS Code 中设置和使用 unittest 与 pytest 的信息见[这里][python testing in vscode]。

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] 是 [JetBrains][jetbrains] 打造的集成开发环境（`IDE`）。
它为 Python 量身打造，在专业人士中很受欢迎。
和 VS Code 一样，它可以通过各种付费和免费插件、主题和格式化工具进行扩展。
付费版还支持 [Django 开发][pycharm django dev]、[Docker 开发][pycharm docker] 和[数据库集成][pycharm database tools]。

- 关于设置 Python 版本的信息见[配置 Python 解释器][pycharm interpreter config]和[配置虚拟环境][pycharm config venv]。

#### PyCharm 与 Pytest

  - 关于用 PyCharm 设置 pytest 的步骤见[这里][pycharm pytest docs]。
  - PyCharm 默认使用 `unittest`，所以你必须把 `pytest` 安装到 PyCharm 所使用的环境里（_参见上面关于解释器和环境的文档_），然后让 PyCharm 指向它。
  - 直接从图形界面[运行测试][pycharm gui running tests]非常简单，但别忘了仔细看看底层的 [pytest 参数][extra-arguments-pytest]，把它设置成你想要的样子。
  - 关于在 PyCharm 中运行测试和调试的通用文档见[这里][pycharm run tests]。

  - 更多调试工具和指南见[这里][pycharm debugging tools]。
    -  **警告**：`pytest` 的 `coverage` 插件会破坏 PyCharm 的调试器。
       See [运行/调试配置：pytest][pycharm debug configuration] 了解详情。

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] 是一款面向科学社区的跨平台、免费开源 Python 集成开发环境。
它通常随 Anaconda 的 Python 发行版一起提供，但也可以[单独安装][spyder standalone installers]，并与任意版本的 Python 搭配使用。
我们推荐单独安装，以确保最大的灵活性，并避免包冲突。

Spyder 完全支持 `venv` 和 `conda` 环境。
它内置 [IPython][ipython] 交互式终端和交互式调试器，并强大地支持在编辑器内绘图和数据探索。
与 [Jupyter Notebooks][spyder notebook plugin] 和[测试工具][spyder unittest plugin]的集成由社区开发的插件提供。
你也可以使用 Spyder API 编写[自己的插件][writing spyder plugins]。


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">安装指南</a></summary>

  - [独立安装包][spyder standalone installers]
  - [其他安装方式][spyder alternate installation]
  - [升级 Spyder 的说明][spyder updating install]
  - Spyder [故障排除指南][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">快速入门指南</a></summary>

  - [入门视频][spyder first steps]
  - [通过 Anaconda 运行][spyder with Anaconda]
  - [仅为 Spyder 创建 conda 环境][spyder conda env]

  </details>

- Spyder [常见问题][spyder faq]
- 在 Spyder 中设置 Python [版本/虚拟环境][spyder environments]
- 通过 [spyder unittest 插件][spyder unittest plugin]设置 Spyder 来运行 `unittest` 和 `pytest` 测试
- 其他 [spyder 插件][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] 是一款用 Lisp 编写的免费、开源、高度可定制的文本编辑器。
Real Python 上有一份很棒的[安装和设置指南][emacs setup at real python]。

- [Emacs Wiki][emacs wiki python programming] 上也有不错的用 Emacs 写 Python 的指南。
- [Full Stack Python][emacs at fullstack python] 也收集了一些入门 Emacs 的好资料和链接。

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] 是 Unix 标准 `vi` 文本编辑器的免费“改进”版本。
它可用于各种各样的操作系统和 Linux/Unix 发行版。
Real Python 上有一份很棒的[安装和设置指南][vim setup at real python]，[vimsheet][vim cheat sheet]、[glump][glump vim cheatsheet] 和 [rtorr][rtorr vim cheat sheet] 上也有便捷的速查表。


即使你决定不用 `vim` 编辑 Python 代码，也建议你熟悉一组基本命令。
在 Linux 和 Unix 发行版中，`vim` 或 `vi` 常常是“基础”或“默认”文本编辑器，在这些系统上它还是 `git` 提交信息（_以及其他东西_）的默认编辑器。
你很可能遇到这种情况：在一台 *nix 系统上，手头只有 `vi` 可用，却需要编辑一个配置文件。所以，懂得如何[退出 vim][how do I quit vim]（_至少_）是一项不错的防身技能。

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs]（_[github 仓库][spacemacs github repo]_）是一个由社区驱动的免费 Emacs 发行版，融合了 Emacs 和 Vim 的功能。

- 官方文档见[这里][spacemacs official docs]。
- opensource 上的[这篇指南][opensource spacemacs guide]简要介绍了安装和配置选项。
- spacemacs 的 [python layer][spacemacs python layer] 增加了测试、检查、环境管理和代码格式化的功能。

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime text][sublime text 4] 是一款付费的编程文本编辑器，由 *Sublime HQ Pty Ltd* 出品。
它类似于 [VS Code](#visual-studio-code)，有许多[包和插件][sublime package control]可供定制。
你还可以用 Python 为这个编辑器[开发自己的插件][sublime plugin development]。

- [购买和安装][sublime purchasing and installing] Sublime。
- Sublime [文档][sublime official docs]和[支持文档][sublime support docs]。
- Sublime [社区文档][sublime community docs]。
- Full Stack Python 有一份很棒的 [Sublime Text][sublime at fullstack python] 指南，包含许多教程链接。
- Real Python 也提供了一份很棒的[设置 Sublime Text 3][sublime text at real python]指南。
- Chromium 项目也有[设置和使用][sublime chromium setup]说明。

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