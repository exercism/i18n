# Herramientas


~~~~exercism/note

Esta es una colección de herramientas populares en nuestra comunidad.
No pretende ser prescriptiva ni exhaustiva.
Creemos que estas herramientas hacen bien su trabajo, pero sin duda existen otras que también son buenas.
Si tienes una recomendación de editor, IDE, herramienta o complemento, te animamos a agregarla a este documento.
Puedes proponer cambios abriendo un hilo en nuestro [foro][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Entornos](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Contenedor de entornos virtuales](#virtual-environment-wrapper)
- [Editores e IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python para Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


Antes de empezar a explorar, asegúrate de tener instalada una versión reciente de Python.
La plataforma web de Exercism es compatible actualmente con `Python 3.11 - 3.15.2` (_ejercicios y pruebas_) y `Python 3.15.2` (_herramientas_).
Nuestro ejecutor de pruebas en línea usa actualmente `pytest 9.2.0`.
Nuestro analizador en línea usa `pylint 4.1.5`.
Usar versiones distintas de `Python`, `pytest` o `pylint` de forma local podría darte resultados diferentes a los del sitio web.
Para más información, consulta [Instalar Python localmente][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Entornos virtuales

Los entornos virtuales de Python ofrecen un aislamiento ligero del entorno de ejecución y de los paquetes.
 Pueden ayudarte a organizar tus proyectos al mantener juntos los paquetes de Python que instalas dentro de un directorio de entorno específico.
Distintos entornos pueden contener diferentes versiones del entorno de ejecución de Python junto con las dependencias de un proyecto o de una biblioteca.
Esto ayuda a evitar bugs e incompatibilidades causados por actualizar una biblioteca para un proyecto que «rompe» una dependencia de otro.

Hoy en día existen muchas herramientas de *entorno virtual* y *similares a entornos virtuales*, y un movimiento creciente que prefiere usar [metadatos de scripts en línea][PEP723], [contenedores de desarrollo][dev containers] o [docker][docker] en lugar de entornos virtuales.
Es importante probar distintas estrategias y encontrar la que se adapte a tu estilo de desarrollo y a las necesidades de tu proyecto.
No asumas que las estrategias de aquí sirven para todos los casos ni que son tus únicas opciones.
Para un repaso más general de herramientas que no se cubren aquí, echa un vistazo a [esta publicación de blog de Bas Nijholt][bas nihholt] y mantén la curiosidad.


Aquí cubriremos tres herramientas principales de *entorno virtual*: la biblioteca estándar de Python [`venv`][venv], el de terceros [`conda env`][condaenv], que usa el gestor de paquetes [`conda`][conda] y (_por lo general_) la distribución Anaconda de Python, y el reemplazo de `pip` + `venv` de terceros, [`uv`][uv].
Las tres son bastante sencillas de usar o de instalar.

Además, [`PyEnv`][pyenv], [`Poetry`][poetry] y [virtualenvwrapper][virtualenvwrapper] son herramientas que pueden ayudarte a gestionar varias versiones de Python y varios entornos de Python en la misma máquina.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Crear un entorno virtual con `venv`

Para crear un entorno virtual con `venv`, entra con `cd` al directorio donde quieres guardar tus entornos.
Este debe ser un directorio **separado del** código de tu proyecto y que **no** vayas a poner bajo control de versiones.
Luego, ejecuta el comando `venv` con el nombre de una carpeta donde quieras guardar este **entorno** en particular.
Por convención, se suele llamar a esa carpeta `<project-name-here>_venv`:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
Para activar el entorno virtual, ejecuta el siguiente comando:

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

Para activar el entorno virtual, ejecuta el siguiente comando:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

Una vez que un `venv` está activado, puedes ejecutar comandos de `pip` para instalar paquetes «dentro» del entorno.
Los paquetes instalados se asociarán con la versión de Python del `venv` y se ubicarán dentro de `{name_of_virtual_env}/lib`.

Para _desactivar_ un entorno virtual, puedes llamar al script `deactivate`, que se encuentra en el mismo directorio que `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Crear un entorno virtual con `conda`

*La versión más reciente de `conda` se puede instalar a través de [miniconda][miniconda].*
Esta [guía rápida de `conda`][conda-cheatsheet] es muy útil, al igual que la [documentación de `conda`][conda-docs].

Creado originalmente como gestor de paquetes de Python para la popular [`Anaconda distribution`][anaconda] de «Python científico», `conda` se generalizó y amplió más tarde.
Los entornos de conda son similares a los `venv`, con la diferencia clave de que conda puede crear entornos virtuales e instalar paquetes para muchos otros lenguajes de programación además de Python.

Entre los lenguajes que conda admite están `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` y más.
Para comparar los comandos de conda vs venv, consulta la [referencia de comandos][conda command ref] de conda.

<br>

#### MacOS/Linux

Para crear un entorno de `conda`, escribe lo siguiente, reemplazando `{name of environment}` con el nombre que elijas y `python={version}` con la versión de Python que quieras.
Después puedes agregar los paquetes adicionales que quieras instalar dentro del entorno:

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

Crear un entorno de `conda` en Windows usa los mismos comandos generales que en Linux/MacOS.
Sin embargo, se recomienda usar los prompts de `cmd` o `powershell` de Anaconda en lugar de agregar `conda` a tu path:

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

Aquí tienes la documentación de `uv` sobre proyectos: [Trabajar en proyectos con uv][uv-working-on-projects]

`uv` es una herramienta de gestión de paquetes y proyectos de Python de [Astral][astral], escrita en [Rust][rust programming language].
Fue diseñada para reemplazar a `pip`, `venv`, `poetry` y otras herramientas de gestión de paquetes y dependencias de Python.
A diferencia de `Conda` o `Mamba`, `uv` está especializada y pensada solo para Python.
 Sin embargo, `uv` sí admite compilar módulos de extensión de Python escritos en otros lenguajes, como Fortran.
Astral también es el desarrollador del popular linter [Ruff][ruff] y de [TY][ty], un verificador de tipos estático para las anotaciones de tipo de Python, ambos escritos en Rust.


En lugar de entrar en detalles aquí, la [documentación de UV][uv documentation] es tu mejor fuente para la instalación y la configuración.

### <a name="virtual-environment-wrapper">Contenedor de entornos virtuales

Documentación y contexto: [virtualenvwrapper][virtualenvwrapper].

El paquete `virtualenvwrapper` funciona sobre `venv` para gestionar todos tus entornos virtuales en un solo lugar.
 Puedes crear, copiar, eliminar y cambiar entre entornos con comandos similares a los de Linux, como `lsvirtualenv` (_para listar entornos_) y `mkvirtualenv` (_para crear un entorno_).
  También te permite agregar herramientas de gestión adicionales mediante extensiones.
  Incluso puedes crear tus propias extensiones para la herramienta con [este tutorial][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` es la bifurcación para Python de las populares herramientas `rbenv`/`ruby-build`, modificada para Python.
Es esencialmente un conjunto de scripts y shims que permiten establecer versiones de Python tanto de forma global como específica por usuario.
Intenta seguir la tradición de Unix de una herramienta discreta, de propósito único, que hace bien una sola cosa.

`pyenv` y su documentación se pueden encontrar en [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Editores e IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] es un editor de código gratuito creado por Microsoft.
Incluye un gran soporte tanto para [entornos virtuales y de conda][virtual environments in vscode] como para [`docker`][docker in vscode] (_mediante el [complemento de docker][vs code docker plugin]_), y se puede ampliar con muchos complementos distintos para [pruebas][python testing in vscode], [linting][linting python in vscode], [formato][formatting python in vscode] y [desarrollo web][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python para VS Code

_Id de la extensión: ms-python.python_

![Encabezado de la extensión de Python en VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

La extensión de Python de Microsoft es la extensión oficial de Python de Microsoft para VS Code, y una instalación muy recomendada.
Tiene una amplia variedad de funcionalidades, como gestión de entornos, gestión de pruebas, linting y depuración.
A partir de [la última versión][vs code python latest release], instalar la extensión de Python de MS también descargará [pylance][vs code pylance] (_un paquete popular para hacer linting y validar código de Python_), [Python Debugger][python-debugger] y [Python Environments][python-environments].
(Para trabajar con Jupyter Notebooks, también hay que instalar la extensión [Jupyter][vs code jupyter].)

- Hay un tutorial de configuración disponible [aquí][python extension setup tutorial] y la [referencia de configuración][vs code python settings reference] es muy útil.
- Puedes encontrar información sobre cómo configurar versiones de Python y trabajar con entornos virtuales [aquí][virtual environments in vscode].
- Puedes encontrar información sobre cómo configurar y trabajar con unittest y pytest en VS Code [aquí][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] es un `IDE` (_entorno de desarrollo integrado_) creado por [JetBrains][jetbrains].
 Está diseñado específicamente para Python y es popular entre los profesionales.
 Al igual que VS Code, se puede ampliar con diversos complementos, temas y formateadores, tanto de pago como gratuitos.
 La versión de pago también admite el [desarrollo con Django][pycharm django dev], el [desarrollo con Docker][pycharm docker] y la [integración con bases de datos][pycharm database tools].

- Puedes encontrar información sobre cómo configurar versiones de Python en [configurar un intérprete de Python][pycharm interpreter config] y [configurar un entorno virtual][pycharm config venv].

#### PyCharm y Pytest

  - Puedes encontrar los pasos para configurar pytest con PyCharm [aquí][pycharm pytest docs].
  - PyCharm usa `unittest` de forma predeterminada, así que debes tener `pytest` instalado en el entorno que usas con PyCharm (_consulta los documentos sobre el intérprete y el entorno más arriba_) y luego indicarle a PyCharm que lo use.
  - [Ejecutar pruebas][pycharm gui running tests] directamente desde la GUI es muy fácil, pero no olvides echar un buen vistazo a los [parámetros de pytest][extra-arguments-pytest] subyacentes, para configurarlo a tu gusto.
  - Puedes encontrar documentación general sobre cómo ejecutar pruebas y depurar en PyCharm [aquí][pycharm run tests].
  - Puedes encontrar herramientas y guías de depuración adicionales [aquí][pycharm debugging tools].
    -  **advertencia**:  El complemento `coverage` de `pytest` romperá el depurador de PyCharm.
       Consulta [configuración de ejecución y depuración: pytest][pycharm debug configuration] para más información.

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] es un IDE de Python gratuito, de código abierto y multiplataforma, pensado para la comunidad científica.
Por lo general, se incluye con la distribución Anaconda de Python, pero se puede [instalar por separado][spyder standalone installers] y usar con cualquier versión de Python.
Recomendamos una instalación independiente para asegurar la máxima flexibilidad y evitar conflictos de paquetes.

Spyder es totalmente compatible con entornos de `venv` y `conda`.
Incluye un terminal interactivo de [IPython][ipython] integrado, un depurador interactivo y un amplio soporte para generar gráficos y explorar datos dentro del editor.
Las integraciones con [Jupyter Notebooks][spyder notebook plugin] y las [herramientas de prueba][spyder unittest plugin] se ofrecen mediante complementos desarrollados por la comunidad.
También puedes escribir [tus propios complementos][writing spyder plugins] usando la API de Spyder.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">guía de instalación</a></summary>

  - [Instaladores independientes][spyder standalone installers]
  - [Métodos de instalación alternativos][spyder alternate installation]
  - [Notas sobre la actualización de Spyder][spyder updating install]
  - [Guía de solución de problemas][spyder troubleshooting guide] de Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">guía de inicio rápido</a></summary>

  - [Video de primeros pasos][spyder first steps]
  - [Ejecutar a través de Anaconda][spyder with Anaconda]
  - [Crear un entorno de conda solo para Spyder][spyder conda env]

  </details>

- [Preguntas frecuentes][spyder faq] de Spyder
- Configurar [versiones y entornos virtuales][spyder environments] de Python en Spyder
- Configurar Spyder para ejecutar pruebas de `unittest` y `pytest` mediante el [complemento spyder-unittest][spyder unittest plugin]
- [Complementos de Spyder][spyder plugins list] adicionales

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] es un editor de texto gratuito, de código abierto y muy personalizable, escrito en Lisp.
Hay una excelente [guía de instalación y configuración][emacs setup at real python] en Real Python.

- La [Emacs Wiki][emacs wiki python programming] también tiene una buena guía para programar en Python con Emacs.
- [Full Stack Python][emacs at fullstack python] también reúne información y enlaces útiles para empezar con Emacs.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] es una versión gratuita y «mejorada» del editor de texto estándar `vi` de Unix.
Está disponible en una amplia variedad de sistemas operativos y distribuciones de Linux y Unix.
Hay una excelente [guía de instalación y configuración][vim setup at real python] en Real Python, y también hay útiles guías rápidas en [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] y [rtorr][rtorr vim cheat sheet].


Aunque decidas que editar código de Python en `vim` no es para ti, se recomienda que te familiarices con un conjunto básico de comandos.
`vim` o `vi` suele ser un editor de texto «base» o «predeterminado» en las distribuciones de Linux y Unix, y es el editor predeterminado para los mensajes de commit de `git` (_entre otras cosas_) en esos sistemas.
Es muy probable que termines en un sistema *nix teniendo que editar un archivo de configuración con solo `vi` disponible, así que saber cómo [salir de vim][how do I quit vim] es (_como mínimo_) una buena defensa personal.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[repositorio de GitHub][spacemacs github repo]_) es una distribución gratuita de Emacs impulsada por la comunidad que combina funcionalidades de Emacs y de Vim.

- Puedes encontrar la documentación oficial [aquí][spacemacs official docs].
- Esta [guía][opensource spacemacs guide] de opensource ofrece un resumen rápido de las opciones de instalación y configuración.
- La [capa de Python][spacemacs python layer] de Spacemacs agrega funcionalidades para pruebas, linting, gestión de entornos y formato de código.

<br>

### <a name="sublime-text"></a>Sublime Text

[Sublime Text][sublime text 4] es un editor de texto de pago para programar, creado por *Sublime HQ Pty Ltd*.
Es similar a [VS Code](#visual-studio-code), con muchos [paquetes y complementos][sublime package control] para personalizarlo.
También puedes [desarrollar tus propios complementos][sublime plugin development] para el editor usando Python.

- [Comprar e instalar][sublime purchasing and installing] Sublime.
- [Documentación][sublime official docs] y [documentación de soporte][sublime support docs] de Sublime.
- [Documentación de la comunidad][sublime community docs] de Sublime.
- Full Stack Python tiene una excelente guía sobre [Sublime Text][sublime at fullstack python], con muchos enlaces a tutoriales.
- Real Python también ofrece una excelente guía para [configurar Sublime Text 3][sublime text at real python].
- El proyecto Chromium también tiene instrucciones de [configuración y uso][sublime chromium setup].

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