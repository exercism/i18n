# Ferramentas


~~~~exercism/note

Esta é uma coleção de ferramentas populares na nossa comunidade.
Não tem a intenção de ser prescritiva nem exaustiva.
Achamos que essas ferramentas fazem bem o seu trabalho, mas certamente existem outras ferramentas igualmente boas.
Se você tem uma recomendação de editor, IDE, ferramenta ou plugin, recomendamos que a adicione a este documento.
Você pode propor mudanças abrindo um tópico no nosso [fórum][forum].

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
    - [Python para o Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


Antes de começar a explorar, verifique se você tem uma versão recente do Python instalada.
A plataforma web do Exercism atualmente tem suporte a `Python 3.11 - 3.15.2` (_exercícios e testes_) e `Python 3.15.2` (_ferramental_).
Nosso executor de testes online atualmente usa `pytest 9.2.0`.
Nosso analisador online usa `pylint 4.1.5`.
Usar versões diferentes de `Python`, `pytest` ou `pylint` localmente pode dar resultados diferentes dos do site.
Para mais informações, consulte [Instalando o Python localmente][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Ambientes virtuais

Os ambientes virtuais do Python oferecem isolamento leve de runtime e de pacotes.
 Eles ajudam a organizar seus projetos ao manter os pacotes Python que você instala agrupados dentro do diretório de um ambiente específico.
Ambientes diferentes podem conter versões diferentes do runtime do Python, junto com as dependências de qualquer projeto ou biblioteca.
Isso ajuda a evitar bugs e incompatibilidades causados por atualizar uma biblioteca de um projeto e "quebrar" uma dependência de outro.

Existem muitas ferramentas de *ambiente virtual* e *similares a ambientes virtuais* em uso hoje, e um movimento crescente para usar [metadados de script inline][PEP723], [dev containers][dev containers] ou [docker][docker] em vez de ambientes virtuais.
É importante experimentar estratégias diferentes e encontrar a que combine com seu estilo de desenvolvimento e as necessidades do seu projeto.
Não presuma que as estratégias aqui servem para todo mundo ou que são suas únicas opções.
Para uma visão mais geral de ferramentas que não são abordadas aqui, confira [este post do blog do Bas Nijholt][bas nihholt] e não perca a curiosidade.


Vamos abordar aqui três ferramentas principais de *ambiente virtual*: a [`venv`][venv] da biblioteca padrão do Python; o [`conda env`][condaenv] de terceiros, que usa o gerenciador de pacotes [`conda`][conda] e (_geralmente_) a distribuição Anaconda do Python; e o [`uv`][uv], um substituto de terceiros para `pip` + `venv`.
As três são bem simples de usar e/ou instalar.

Além disso, [`PyEnv`][pyenv], [`Poetry`][poetry] e [virtualenvwrapper][virtualenvwrapper] são ferramentas que ajudam a gerenciar várias versões do Python e vários ambientes Python na mesma máquina.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Criando um ambiente virtual com `venv`

Para criar um ambiente virtual com `venv`, use `cd` para ir até o diretório onde você quer guardar seus ambientes.
Esse diretório deve ser **separado** do código do seu projeto e **não** deve ser incluído no controle de versão.
Em seguida, execute o comando `venv` com o nome de uma pasta onde você quer guardar esse **ambiente** específico.
A convenção comum é chamar essa pasta de `<project-name-here>_venv`:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Para ativar o ambiente virtual, execute o seguinte comando:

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

Para ativar o ambiente virtual, execute o seguinte comando:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Depois que uma `venv` está ativada, você pode executar comandos `pip` para instalar pacotes "dentro" do ambiente.
Os pacotes instalados ficam associados à versão do Python da `venv` e são guardados dentro de `{name_of_virtual_env}/lib`.

*Desativar* um ambiente virtual é feito chamando o script `deactivate`, que fica no mesmo diretório que o `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Criando um ambiente virtual com `conda`

*A versão mais recente do `conda` pode ser instalada via [miniconda][miniconda].*
Este [cheat sheet do `conda`][conda-cheatsheet] é muito útil, assim como a [documentação do `conda`][conda-docs].

Criado originalmente como um gerenciador de pacotes Python para a popular [`Anaconda distribution`][anaconda] de "Python científico", o `conda` depois foi generalizado e ampliado.
Os ambientes do Conda são parecidos com as `venv`s, com a diferença principal de que o conda pode criar ambientes virtuais e instalar pacotes para muitas outras linguagens de programação além do Python.

As linguagens compatíveis com o Conda incluem `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` e outras.
Para uma comparação entre comandos do conda e do venv, veja a [referência de comandos][conda command ref] do conda.

<br>

#### MacOS/Linux

Para criar um ambiente `conda`, digite o seguinte, substituindo `{name of environment}` pelo nome que você escolher e `python={version}` pela versão do Python que você quiser.
Depois disso, você pode listar quaisquer pacotes adicionais que queira instalar dentro do ambiente:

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

Criar um ambiente `conda` no Windows usa os mesmos comandos gerais do Linux/MacOS.
No entanto, é recomendável usar os prompts `cmd` ou `powershell` do Anaconda em vez de adicionar o `conda` ao seu path:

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

Aqui está a documentação do `uv` sobre projetos: [Trabalhando em projetos com uv][uv-working-on-projects]

O `uv` é uma ferramenta de gerenciamento de pacotes e projetos Python da [Astral][astral], escrita em [Rust][rust programming language].
Ele foi criado para substituir o `pip`, o `venv`, o `poetry` e outras ferramentas de empacotamento e gerenciamento de dependências do Python.
Diferente do `Conda` ou do `Mamba`, o `uv` é especializado apenas em Python.
 Porém, o `uv` dá suporte à compilação de módulos de extensão do Python escritos em outras linguagens, como Fortran.
A Astral também é a desenvolvedora do popular linter [Ruff][ruff] e do [TY][ty], um verificador de tipos estático para type hints do Python, ambos escritos em Rust.


Em vez de entrar em detalhes aqui, a [documentação do UV][uv documentation] é sua melhor fonte para instalação e configuração.

### <a name="virtual-environment-wrapper">Wrapper de ambiente virtual

Documentação e contexto: [virtualenvwrapper][virtualenvwrapper].

O pacote `virtualenvwrapper` funciona sobre o `venv` para gerenciar todos os seus ambientes virtuais em um só lugar.
 Você pode criar, copiar, excluir e alternar entre ambientes com comandos no estilo Linux, como `lsvirtualenv` (_para listar ambientes_) e `mkvirtualenv` (_para criar um ambiente_).
  Ele também permite adicionar ferramentas de gerenciamento extras por meio de extensões.
  Você pode até criar suas próprias extensões para a ferramenta usando [este tutorial][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` é o fork para Python das populares ferramentas `rbenv`/`ruby-build`, adaptadas para o Python.
Ele é essencialmente um conjunto de scripts e shims que permitem definir versões do Python tanto globalmente quanto por usuário.
Ele procura seguir a tradição Unix de uma ferramenta discreta, de propósito único, que faz uma coisa bem feita.

O `pyenv` e sua documentação estão no [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Editores e IDEs
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[O Visual Studio Code (VS Code)][vscode] é um editor de código gratuito criado pela Microsoft.
Ele tem ótimo suporte tanto para [ambientes virtuais/conda][virtual environments in vscode] quanto para o [`docker`][docker in vscode] (_por meio do [plugin do docker][vs code docker plugin]_) e pode ser estendido com muitos plugins diferentes para [testes][python testing in vscode], [linting][linting python in vscode], [formatação][formatting python in vscode] e [desenvolvimento web][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python para o VS Code

_Id da extensão: ms-python.python_

![Cabeçalho da extensão Python no VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

A extensão Python da Microsoft é a extensão oficial da Microsoft para o VS Code e uma instalação altamente recomendada.
Ela tem uma ampla variedade de recursos, incluindo gerenciamento de ambientes, gerenciamento de testes, linting e depuração.
A partir da [versão mais recente][vs code python latest release], instalar a extensão Python da Microsoft também baixa o [pylance][vs code pylance] (_um pacote popular para fazer linting e validar código Python_), o [Python Debugger][python-debugger] e o [Python Environments][python-environments].
(Para trabalhar com Jupyter Notebooks, a extensão [Jupyter][vs code jupyter] também precisa ser instalada.)

- Um tutorial de configuração está disponível [aqui][python extension setup tutorial], e a [referência de configurações][vs code python settings reference] é muito útil.
- Informações sobre como configurar versões do Python e trabalhar com ambientes virtuais estão [aqui][virtual environments in vscode].
- Informações sobre como configurar e trabalhar com unittest e pytest no VS Code estão [aqui][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[O PyCharm][pycharm download] é uma `IDE` (_Ambiente de Desenvolvimento Integrado_) feita pela [JetBrains][jetbrains].
 Ele é feito especificamente para Python e é popular entre profissionais.
 Assim como o VS Code, ele pode ser estendido com vários plugins, temas e formatadores, pagos e gratuitos.
 A versão paga também dá suporte a [desenvolvimento com Django][pycharm django dev], [desenvolvimento com Docker][pycharm docker] e [integração com bancos de dados][pycharm database tools].

- Informações sobre como configurar versões do Python estão em [configurar um intérprete Python][pycharm interpreter config] e [configurar um ambiente virtual][pycharm config venv].

#### Pycharm e Pytest
  - As etapas para configurar o pytest no pycharm estão [aqui][pycharm pytest docs].
  - O Pycharm usa `unittest` por padrão, então você precisa ter o `pytest` instalado no ambiente que está usando com o pycharm (_veja os documentos sobre intérprete e ambiente acima_) e depois apontar o pycharm para ele.
  - [Executar testes][pycharm gui running tests] diretamente pela interface gráfica é bem fácil, mas não esqueça de dar uma boa olhada nos [parâmetros do pytest][extra-arguments-pytest] por baixo dos panos, para configurar tudo do seu jeito.
  - A documentação geral sobre executar testes e depurar no pycharm está [aqui][pycharm run tests].
  - Ferramentas e orientações adicionais de depuração estão [aqui][pycharm debugging tools].
    -  **atenção**:  o plugin `coverage` do `pytest` quebra o depurador do pycharm.
       Veja [configuração de execução/depuração: pytest][pycharm debug configuration] para mais informações.

<br>

### <a name="spyder-ide">Spyder IDE

[O Spyder][spyder-ide] é uma IDE Python gratuita, de código aberto e multiplataforma, feita sob medida para a comunidade científica.
Ele normalmente vem incluído com a distribuição Anaconda do Python, mas pode ser [instalado por conta própria][spyder standalone installers] e usado com qualquer versão do Python.
Recomendamos uma instalação independente para garantir a máxima flexibilidade e evitar conflitos entre pacotes.

O Spyder tem suporte total a ambientes `venv` e `conda`.
Ele inclui um terminal interativo [IPython][ipython] integrado, um depurador interativo e amplo suporte a gráficos e exploração de dados dentro do editor.
As integrações com [Jupyter Notebooks][spyder notebook plugin] e [ferramentas de teste][spyder unittest plugin] são fornecidas por plugins desenvolvidos pela comunidade.
Você também pode escrever [seus próprios plugins][writing spyder plugins] usando a API do Spyder.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">guia de instalação</a></summary>

  - [Instaladores independentes][spyder standalone installers]
  - [Métodos alternativos de instalação][spyder alternate installation]
  - [Observações sobre atualizar o Spyder][spyder updating install]
  - [Guia de solução de problemas][spyder troubleshooting guide] do Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">guia de início rápido</a></summary>

  - [Vídeo de primeiros passos][spyder first steps]
  - [Executando via Anaconda][spyder with Anaconda]
  - [Criando um ambiente conda só para o Spyder][spyder conda env]

  </details>

- [Perguntas frequentes][spyder faq] do Spyder
- Definindo [versões/ambientes virtuais][spyder environments] do Python no Spyder
- Configurando o Spyder para executar testes `unittest` e `pytest` por meio do [plugin spyder unittest][spyder unittest plugin]
- [Plugins adicionais do spyder][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[O Emacs][emacs] é um editor de texto gratuito, de código aberto e altamente personalizável, escrito em Lisp.
Um ótimo [guia de instalação e configuração][emacs setup at real python] está disponível no Real Python.

- O [Emacs Wiki][emacs wiki python programming] também tem um bom guia de programação em Python com o Emacs.
- O [Full Stack Python][emacs at fullstack python] também reúne informações e links úteis para começar com o Emacs.

<br>

### <a name="vim"></a>Vim

[O Vim][vimdotorg] é uma versão gratuita e "melhorada" do editor de texto `vi`, padrão do Unix.
Ele está disponível em uma grande variedade de sistemas operacionais e distribuições Linux/Unix.
Um ótimo [guia de instalação e configuração][vim setup at real python] está disponível no Real Python, e cheat sheets bem práticos estão em [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] e [rtorr][rtorr vim cheat sheet].


Mesmo que você decida que editar código Python no `vim` não é para você, é recomendável se familiarizar com um conjunto básico de comandos.
O `vim` ou o `vi` costuma ser um editor de texto "básico" ou "padrão" em distribuições Linux e Unix, e é o editor padrão para mensagens de commit do `git` (_entre outras coisas_) nesses sistemas.
É bem provável que você se veja em um sistema *nix precisando editar um arquivo de configuração com apenas o `vi` disponível, então saber como [sair do vim][how do I quit vim] é (_no mínimo_) uma boa autodefesa.

<br>

### <a name="spacemacs"></a>Spacemacs

[O Spacemacs][spacemacs] (_[repositório no github][spacemacs github repo]_) é uma distribuição gratuita do Emacs mantida pela comunidade, que combina funcionalidades do Emacs e do Vim.

- A documentação oficial está [aqui][spacemacs official docs].
- Este [guia][opensource spacemacs guide] do opensource traz um resumo rápido das opções de instalação e configuração.
- A [python layer][spacemacs python layer] do spacemacs adiciona funcionalidades de testes, linting, gerenciamento de ambientes e formatação de código.

<br>

### <a name="sublime-text"></a>Sublime text

[O Sublime text][sublime text 4] é um editor de texto pago para programar, feito pela *Sublime HQ Pty Ltd*.
Ele é parecido com o [VS Code](#visual-studio-code), com muitos [pacotes e plugins][sublime package control] para personalização.
Você também pode [desenvolver seus próprios plugins][sublime plugin development] para o editor usando Python.

- [Comprar e instalar][sublime purchasing and installing] o Sublime.
- [Documentação][sublime official docs] e [documentação de suporte][sublime support docs] do Sublime.
- [Documentação da comunidade][sublime community docs] do Sublime.
- O Full Stack Python tem um ótimo guia sobre o [Sublime Text][sublime at fullstack python], com muitos links para tutoriais.
- O Real Python também oferece um ótimo guia para [configurar o Sublime Text 3][sublime text at real python].
- O projeto Chromium também tem [instruções de configuração e uso][sublime chromium setup].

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