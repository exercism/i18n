# Ferramentas


~~~~exercism/note

Esta é uma coleção de ferramentas populares na nossa comunidade.
Não pretende ser prescritiva nem exaustiva.
Achamos que estas ferramentas fazem bem o seu trabalho, mas há certamente outras igualmente boas.
Se tiveres uma sugestão de editor, IDE, ferramenta ou plug-in, incentivamos-te a acrescentá-la a este documento.
Podes propor alterações abrindo um tópico no nosso [fórum][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Ambientes](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Wrapper de ambiente virtual](#virtual-environment-wrapper)
- [Editores e IDEs](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python para o VS Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


Antes de começares a explorar, certifica-te de que tens uma versão recente do Python instalada.
A plataforma web do Exercism suporta atualmente o `Python 3.11 - 3.15.2` (_exercícios e testes_) e o `Python 3.15.2` (_ferramentas_).
O nosso test runner online usa atualmente o `pytest 9.2.0`.
O nosso analisador online usa o `pylint 4.1.5`.
Usar versões diferentes de `Python`, `pytest` ou `pylint` localmente pode dar-te resultados diferentes dos do site.
Para mais informações, consulta [Instalar o Python localmente][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Ambientes virtuais

Os ambientes virtuais do Python oferecem isolamento leve do runtime e dos pacotes.
 Podem ajudar-te a organizar os teus projetos, mantendo os pacotes Python que instalas agrupados dentro do diretório de um ambiente específico.
Ambientes diferentes podem conter versões diferentes do runtime do Python, juntamente com quaisquer dependências do projeto ou de bibliotecas.
Isto ajuda a evitar bugs e incompatibilidades causadas por atualizar uma biblioteca num projeto que "quebra" uma dependência noutro.

Há hoje muitas ferramentas de *ambiente virtual* e ferramentas *semelhantes a ambientes virtuais*, e um movimento crescente para usar [metadados de script inline][PEP723], [dev containers][dev containers] ou [docker][docker] em vez de ambientes virtuais.
É importante experimentar estratégias diferentes e encontrar uma que se adeque ao teu estilo de desenvolvimento e às necessidades do teu projeto.
Não partas do princípio de que as estratégias aqui apresentadas servem para todos os casos ou de que são as tuas únicas opções.
Para uma visão mais geral de ferramentas que não são abordadas aqui, dá uma vista de olhos a [este artigo de blogue do Bas Nijholt][bas nihholt] e mantém-te curioso.


Vamos abordar aqui três grandes ferramentas de *ambiente virtual*: a [`venv`][venv] da biblioteca padrão do Python, o [`conda env`][condaenv] de terceiros, que usa o gestor de pacotes [`conda`][conda] e (_normalmente_) a distribuição Anaconda do Python, e o [`uv`][uv], um substituto de terceiros para o `pip` + `venv`.
As três são bastante simples de usar e/ou instalar.

Além disso, o [`PyEnv`][pyenv], o [`Poetry`][poetry] e o [virtualenvwrapper][virtualenvwrapper] são ferramentas que te podem ajudar a gerir várias versões do Python e vários ambientes Python na mesma máquina.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Criar um ambiente virtual com o `venv`

Para criar um ambiente virtual com o `venv`, usa `cd` para ir até ao diretório onde queres guardar os teus ambientes.
Deve ser um diretório **separado do** código do teu projeto e que **não** vais colocar no controlo de versões.
De seguida, executa o comando `venv` com o nome de uma pasta onde queres guardar este **ambiente** em particular.
A convenção habitual é chamar a essa pasta `<project-name-here>_venv`:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Para ativar o ambiente virtual, executa o seguinte comando:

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

Para ativar o ambiente virtual, executa o seguinte comando:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Depois de ativares um `venv`, podes executar comandos `pip` para instalar pacotes "dentro" do ambiente.
Os pacotes instalados ficam associados à versão do Python do `venv` e localizam-se dentro de `{name_of_virtual_env}/lib`.

Podes _desativar_ um ambiente virtual executando o script `deactivate`, que se encontra no mesmo diretório que o `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Criar um ambiente virtual com o `conda`

*A versão mais recente do `conda` pode ser instalada através do [miniconda][miniconda].*
Este [guia rápido do `conda`][conda-cheatsheet] é muito útil, tal como a [documentação do `conda`][conda-docs].

Criado originalmente como gestor de pacotes Python para a popular [`Anaconda distribution`][anaconda] de "Python científico", o `conda` foi mais tarde generalizado e ampliado.
Os ambientes do conda são semelhantes aos `venv`, com a diferença principal de que o conda pode criar ambientes virtuais e instalar pacotes para muitas outras linguagens de programação, além do Python.

As linguagens suportadas pelo conda incluem `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` e muitas mais.
Para uma comparação entre os comandos do conda e do venv, consulta a [referência de comandos][conda command ref] do conda.

<br>

#### MacOS/Linux

Para criar um ambiente `conda`, escreve o seguinte, substituindo `{name of environment}` pelo nome que escolheres e `python={version}` pela versão do Python que quiseres.
Podes acrescentar a seguir quaisquer pacotes adicionais que queiras instalar dentro do ambiente:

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

Criar um ambiente `conda` no Windows usa os mesmos comandos gerais que no Linux/MacOS.
No entanto, recomenda-se que uses os prompts `cmd` ou `powershell` do Anaconda em vez de adicionares o `conda` ao teu path:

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

Aqui está a documentação do `uv` sobre projetos: [Trabalhar em projetos com o uv][uv-working-on-projects]

O `uv` é uma ferramenta de gestão de pacotes e de projetos Python da [Astral][astral], escrita em [Rust][rust programming language].
Foi concebido para substituir o `pip`, o `venv`, o `poetry` e outras ferramentas de gestão de pacotes e dependências do Python.
Ao contrário do `Conda` ou do `Mamba`, o `uv` é especializado apenas no Python.
 No entanto, o `uv` suporta a compilação de módulos de extensão do Python escritos noutras linguagens, como o Fortran.
A Astral é também a criadora do popular linter [Ruff][ruff] e do [TY][ty], um verificador estático de tipos para as anotações de tipo do Python, ambos escritos em Rust.


Em vez de entrar em detalhes aqui, a [documentação do UV][uv documentation] é a tua melhor fonte para instalação e configuração.

### <a name="virtual-environment-wrapper">Wrapper de ambiente virtual

Documentação e contexto: [virtualenvwrapper][virtualenvwrapper].

O pacote `virtualenvwrapper` funciona por cima do `venv` para gerir todos os teus ambientes virtuais num único local.
 Podes criar, copiar, eliminar e alternar entre ambientes com comandos ao estilo do Linux, como `lsvirtualenv` (_para listar ambientes_) e `mkvirtualenv` (_para criar um ambiente_).
  Também te permite adicionar ferramentas de gestão adicionais através de extensões.
  Podes até criar as tuas próprias extensões para a ferramenta com [este tutorial][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

O `pyenv` é o fork para Python das populares ferramentas `rbenv`/`ruby-build`, modificadas para o Python.
É essencialmente um conjunto de scripts e shims que permitem definir versões do Python tanto a nível global como por utilizador.
Procura seguir a tradição Unix de uma ferramenta discreta, de propósito único, que faz bem uma só coisa.

O `pyenv` e a documentação do `pyenv` estão disponíveis no [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Editores e IDEs
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

O [Visual Studio Code (VS Code)][vscode] é um editor de código gratuito criado pela Microsoft.
Inclui um excelente suporte tanto para [ambientes virtuais/conda][virtual environments in vscode] como para o [`docker`][docker in vscode] (_através do [plug-in docker][vs code docker plugin]_) e pode ser ampliado com muitos plug-ins diferentes para [testes][python testing in vscode], [linting][linting python in vscode], [formatação][formatting python in vscode] e [desenvolvimento web][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python para o VS Code

_ID da extensão: ms-python.python_

![Cabeçalho da extensão Python no VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

A extensão Python da Microsoft é a extensão Python oficial da Microsoft para o VS Code e uma instalação altamente recomendada.
Tem uma vasta gama de funcionalidades, incluindo gestão de ambientes, gestão de testes, linting e depuração.
A partir da [versão mais recente][vs code python latest release], instalar a extensão MS Python também descarrega o [pylance][vs code pylance] (_um pacote popular para fazer linting e validar código Python_), o [Python Debugger][python-debugger] e o [Python Environments][python-environments].
(Para trabalhar com Jupyter Notebooks, também é preciso instalar a extensão [Jupyter][vs code jupyter].)

- Há um tutorial de configuração disponível [aqui][python extension setup tutorial] e a [referência de definições][vs code python settings reference] é muito útil.
- Encontras informação sobre como configurar versões do Python e trabalhar com ambientes virtuais [aqui][virtual environments in vscode].
- Encontras informação sobre como configurar e trabalhar com o unittest e o pytest no VS Code [aqui][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

O [PyCharm][pycharm download] é uma `IDE` (_ambiente de desenvolvimento integrado_) criada pela [JetBrains][jetbrains].
 Foi criado especificamente para Python e é popular entre profissionais.
 Tal como o VS Code, pode ser ampliado com vários plug-ins, temas e formatadores pagos e gratuitos.
 A versão paga também suporta [desenvolvimento com Django][pycharm django dev], [desenvolvimento com Docker][pycharm docker] e [integração com bases de dados][pycharm database tools].

- Encontras informação sobre como configurar versões do Python em [configurar um intérprete Python][pycharm interpreter config] e [configurar um ambiente virtual][pycharm config venv].

#### PyCharm e pytest

  - Encontras os passos para configurar o pytest com o PyCharm [aqui][pycharm pytest docs].
  - O PyCharm usa `unittest` por omissão, por isso tens de ter o `pytest` instalado no ambiente que estás a usar com o PyCharm (_vê os documentos sobre o intérprete e o ambiente acima_) e depois apontar o PyCharm para ele.
  - [Executar testes][pycharm gui running tests] diretamente a partir da interface gráfica é muito fácil, mas não te esqueças de dar uma boa vista de olhos aos [parâmetros do pytest][extra-arguments-pytest] subjacentes, para que fique configurado a teu gosto.
  - Encontras documentação geral sobre executar testes e depurar no PyCharm [aqui][pycharm run tests].
  - Encontras ferramentas e orientações adicionais de depuração [aqui][pycharm debugging tools].
    -  **aviso**:  O plug-in `coverage` do `pytest` quebra o depurador do PyCharm.
       Consulta [configuração de execução/depuração: pytest][pycharm debug configuration] para mais informações.

<br>

### <a name="spyder-ide">Spyder IDE

O [Spyder][spyder-ide] é uma IDE de Python gratuita, de código aberto e multiplataforma, adaptada à comunidade científica.
É habitualmente incluído na distribuição Anaconda do Python, mas pode ser [instalado de forma autónoma][spyder standalone installers] e usado com qualquer versão do Python.
Recomendamos uma instalação autónoma para garantir a máxima flexibilidade e evitar conflitos entre pacotes.

O Spyder suporta totalmente ambientes `venv` e `conda`.
Inclui um terminal interativo [IPython][ipython] integrado, um depurador interativo e um suporte rico para criar gráficos e explorar dados dentro do próprio editor.
As integrações com [Jupyter Notebooks][spyder notebook plugin] e [ferramentas de teste][spyder unittest plugin] são fornecidas através de plug-ins desenvolvidos pela comunidade.
Também podes escrever [os teus próprios plug-ins][writing spyder plugins], usando a API do Spyder.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">guia de instalação</a></summary>

  - [Instaladores autónomos][spyder standalone installers]
  - [Métodos de instalação alternativos][spyder alternate installation]
  - [Notas sobre atualizar o Spyder][spyder updating install]
  - Spyder: [guia de resolução de problemas][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">guia de iniciação rápida</a></summary>

  - [Vídeo de primeiros passos][spyder first steps]
  - [Executar através do Anaconda][spyder with Anaconda]
  - [Criar um ambiente conda só para o Spyder][spyder conda env]

  </details>

- Spyder: [perguntas frequentes][spyder faq]
- Configurar [versões/ambientes virtuais][spyder environments] do Python no Spyder
- Configurar o Spyder para executar testes `unittest` e `pytest` através do [plug-in spyder unittest][spyder unittest plugin]
- [Plug-ins adicionais do Spyder][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

O [Emacs][emacs] é um editor de texto gratuito, de código aberto e altamente personalizável, escrito em Lisp.
Há um excelente [guia de instalação e configuração][emacs setup at real python] no Real Python.

- A [Emacs Wiki][emacs wiki python programming] também tem um bom guia sobre programação em Python com o Emacs.
- O [Full Stack Python][emacs at fullstack python] também reúne boa informação e ligações para começar com o Emacs.

<br>

### <a name="vim"></a>Vim

O [Vim][vimdotorg] é uma versão gratuita e "melhorada" do editor de texto `vi`, padrão do Unix.
Está disponível numa grande variedade de sistemas operativos e de variantes de Linux/Unix.
Há um excelente [guia de instalação e configuração][vim setup at real python] no Real Python, e guias rápidos úteis estão disponíveis em [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] e [rtorr][rtorr vim cheat sheet].


Mesmo que decidas que editar código Python no `vim` não é para ti, recomenda-se que te familiarizes com um conjunto básico de comandos.
O `vim` ou o `vi` é muitas vezes o editor de texto "base" ou "predefinido" nas distribuições Linux e Unix e é o editor predefinido para as mensagens de commit do `git` (_entre outras coisas_) nesses sistemas.
É bem provável que acabes num sistema *nix a precisar de editar um ficheiro de configuração com apenas o `vi` disponível, por isso saber como [sair do vim][how do I quit vim] é (_no mínimo_) uma boa forma de autodefesa.

<br>

### <a name="spacemacs"></a>Spacemacs

O [Spacemacs][spacemacs] (_[repositório do GitHub][spacemacs github repo]_) é uma distribuição gratuita do Emacs orientada pela comunidade, que combina funcionalidades do Emacs e do Vim.

- Encontras a documentação oficial [aqui][spacemacs official docs].
- Este [guia][opensource spacemacs guide] no opensource dá uma visão rápida das opções de instalação e configuração.
- A [camada de Python][spacemacs python layer] do Spacemacs acrescenta funcionalidades de testes, linting, gestão de ambientes e formatação de código.

<br>

### <a name="sublime-text"></a>Sublime Text

O [Sublime Text][sublime text 4] é um editor de texto pago para programação, criado pela *Sublime HQ Pty Ltd*.
É semelhante ao [VS Code](#visual-studio-code), com muitos [pacotes e plug-ins][sublime package control] para personalização.
Também podes [desenvolver os teus próprios plug-ins][sublime plugin development] para o editor, usando Python.

- [Comprar e instalar][sublime purchasing and installing] o Sublime.
- Sublime: [documentação][sublime official docs] e [documentação de suporte][sublime support docs].
- Sublime: [documentação da comunidade][sublime community docs].
- O Full Stack Python tem um excelente guia sobre o [Sublime Text][sublime at fullstack python], com muitas ligações para tutoriais.
- O Real Python também oferece um excelente guia sobre [configurar o Sublime Text 3][sublime text at real python].
- O projeto Chromium também tem instruções de [configuração e utilização][sublime chromium setup].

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