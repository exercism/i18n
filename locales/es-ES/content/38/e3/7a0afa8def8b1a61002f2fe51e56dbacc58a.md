# Herramientas


~~~~exercism/note

Esta es una colección de herramientas populares en nuestra comunidad.
No pretende ser prescriptiva ni exhaustiva.
Creemos que estas herramientas hacen bien su trabajo, pero sin duda hay otras que también son buenas.
Si tienes alguna recomendación de editor, IDE, herramienta o plugin, te animamos a añadirla a este documento.
Puedes proponer cambios abriendo un hilo en nuestro [foro][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [Entornos](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [Wrapper de entornos virtuales](#virtual-environment-wrapper)
- [Editores e IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python para Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [IDE Spyder](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


Antes de empezar a explorar, asegúrate de tener instalada una versión reciente de Python.
La plataforma web de Exercism admite actualmente `Python 3.11 - 3.15.2` (_ejercicios y tests_) y `Python 3.15.2` (_herramientas_).
Nuestro ejecutor de tests en línea usa actualmente `pytest 9.2.0`.
Nuestro analizador en línea usa `pylint 4.1.5`.
Si usas versiones distintas de `Python`, `pytest` o `pylint` en local, es posible que obtengas resultados diferentes a los del sitio web.
Para más información, consulta [Instalar Python en local][Installing Python locally].

<br>

## <a name="virtual-environments"></a>Entornos virtuales

Los entornos virtuales de Python ofrecen un aislamiento ligero tanto del entorno de ejecución como de los paquetes.
 Pueden ayudarte a organizar tus proyectos manteniendo agrupados los paquetes de Python que instalas dentro del directorio de un entorno concreto.
Distintos entornos pueden contener versiones distintas del runtime de Python junto con las dependencias de cualquier proyecto o biblioteca.
Esto ayuda a evitar errores e incompatibilidades causados por actualizar una biblioteca para un proyecto, lo que «rompe» una dependencia de otro.

Hoy en día se usan muchas herramientas de *entorno virtual* y similares, y cada vez más gente apuesta por usar [metadatos de script en línea][PEP723], [contenedores de desarrollo][dev containers] o [Docker][docker] en lugar de entornos virtuales.
Es importante probar distintas estrategias y encontrar la que mejor se adapte a tu estilo de desarrollo y a las necesidades de tu proyecto.
No des por hecho que las estrategias de aquí sirven para todo el mundo ni que son tus únicas opciones.
Para un repaso más general de herramientas que no se tratan aquí, echa un vistazo a [esta entrada del blog de Bas Nijholt][bas nihholt] y mantén la curiosidad.


Aquí vamos a hablar de tres herramientas principales de *entorno virtual*: la biblioteca estándar de Python [`venv`][venv]; [`conda env`][condaenv], de terceros, que usa el gestor de paquetes [`conda`][conda] y (_normalmente_) la distribución Anaconda de Python; y [`uv`][uv], de terceros, el sustituto de `pip` + `venv`.
Las tres son bastante sencillas de usar o instalar.

Además, [`PyEnv`][pyenv], [`Poetry`][poetry] y [virtualenvwrapper][virtualenvwrapper] son herramientas que pueden ayudarte a gestionar varias versiones de Python y varios entornos de Python en la misma máquina.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>Crear un entorno virtual con `venv`

Para crear un entorno virtual con `venv`, usa `cd` para ir al directorio donde quieras guardar tus entornos.
Debe ser un directorio **distinto** del código de tu proyecto y en el que **no** vayas a hacer seguimiento con control de versiones.
Después, ejecuta el comando `venv` con el nombre de la carpeta donde quieras guardar este **entorno** concreto.
Lo habitual es llamar a esa carpeta `<project-name-here>_venv`:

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

Una vez activado un `venv`, puedes ejecutar comandos `pip` para instalar paquetes «dentro» del entorno.
Los paquetes instalados se asociarán a la versión de Python de ese `venv` y se ubicarán dentro de `{name_of_virtual_env}/lib`.

Puedes _desactivar_ un entorno virtual llamando al script `deactivate`, que se encuentra en el mismo directorio que `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>Crear un entorno virtual con `conda`

*La última versión de `conda` se puede instalar con [miniconda][miniconda].*
Este [chuletario de `conda`][conda-cheatsheet] es muy útil, al igual que la [documentación de `conda`][conda-docs].

`conda` se creó originalmente como gestor de paquetes de Python para la popular [`Anaconda distribution`][anaconda] de «Python científico», y más tarde se generalizó y amplió.
Los entornos de conda son similares a los `venv`, con la diferencia clave de que conda puede crear entornos virtuales e instalar paquetes para muchos otros lenguajes de programación además de Python.

Entre los lenguajes que admite conda están `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` y muchos más.
Para comparar los comandos de conda y venv, consulta la [referencia de comandos][conda command ref] de conda.

<br>

#### MacOS/Linux

Para crear un entorno de `conda`, escribe lo siguiente, sustituyendo `{name of environment}` por el nombre que elijas y `python={version}` por la versión de Python que quieras.
A continuación puedes añadir los paquetes adicionales que quieras instalar dentro del entorno:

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
Sin embargo, se recomienda usar los símbolos del sistema `cmd` o `powershell` de Anaconda en lugar de añadir `conda` a tu path:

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
Se diseñó para sustituir a `pip`, `venv`, `poetry` y otras herramientas de gestión de paquetes y dependencias de Python.
A diferencia de `Conda` o `Mamba`, `uv` está especializada y adaptada únicamente a Python.
 Sin embargo, `uv` sí admite compilar módulos de extensión de Python escritos en otros lenguajes, como Fortran.
Astral también es el desarrollador del popular linter [Ruff][ruff] y de [TY][ty], un verificador estático de tipos para las anotaciones de tipo de Python, ambos escritos en Rust.


En lugar de entrar en detalles aquí, la [documentación de UV][uv documentation] es tu mejor fuente para la instalación y la configuración.

### <a name="virtual-environment-wrapper">Wrapper de entornos virtuales

Documentación y contexto: [virtualenvwrapper][virtualenvwrapper].

El paquete `virtualenvwrapper` funciona sobre `venv` para gestionar todos tus entornos virtuales en un solo lugar.
 Puedes crear, copiar, eliminar y cambiar entre entornos con comandos de estilo Linux como `lsvirtualenv` (_para listar entornos_) y `mkvirtualenv` (_para crear un entorno_).
  También te permite añadir herramientas de gestión adicionales mediante extensiones.
  Incluso puedes crear tus propias extensiones para la herramienta con [este tutorial][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` es el fork para Python de las populares herramientas `rbenv`/`ruby-build`, adaptadas para Python.
Básicamente es un conjunto de scripts y shims que permiten establecer versiones de Python tanto a nivel global como por usuario.
Intenta seguir la tradición Unix de una herramienta de un solo propósito, discreta, que hace bien una única cosa.

`pyenv` y la documentación de `pyenv` están en [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>Editores e IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] es un editor de código gratuito creado por Microsoft.
Incluye una gran compatibilidad tanto con [entornos virtuales y de conda][virtual environments in vscode] como con [`docker`][docker in vscode] (_a través del [plugin de Docker][vs code docker plugin]_) y se puede ampliar con muchos plugins distintos para [tests][python testing in vscode], [linting][linting python in vscode], [formato][formatting python in vscode] y [desarrollo web][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python para VS Code

_Id. de la extensión: ms-python.python_

![Encabezado de la extensión de Python en VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

La extensión de Python de Microsoft es la extensión oficial de Microsoft para Python en VS Code y una instalación muy recomendable.
Tiene una amplia gama de funcionalidades, como la gestión de entornos, la gestión de tests, el linting y la depuración.
A partir de [la última versión][vs code python latest release], instalar la extensión de Python de Microsoft también descarga [pylance][vs code pylance] (_un popular paquete para hacer linting y validar código Python_), [Python Debugger][python-debugger] y [Python Environments][python-environments].
(Para trabajar con Jupyter Notebooks, también hay que instalar la extensión [Jupyter][vs code jupyter].)

- Tienes un tutorial de configuración [aquí][python extension setup tutorial] y la [referencia de ajustes][vs code python settings reference] es muy útil.
- Encontrarás información sobre cómo configurar versiones de Python y trabajar con entornos virtuales [aquí][virtual environments in vscode].
- Encontrarás información sobre cómo configurar y usar unittest y pytest en VS Code [aquí][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] es un `IDE` (_entorno de desarrollo integrado_) creado por [JetBrains][jetbrains].
 Está diseñado específicamente para Python y es popular entre los profesionales.
 Como VS Code, se puede ampliar con distintos plugins, temas y formateadores, de pago y gratuitos.
 La versión de pago también admite [desarrollo con Django][pycharm django dev], [desarrollo con Docker][pycharm docker] y [integración con bases de datos][pycharm database tools].

- Encontrarás información sobre cómo configurar versiones de Python en [configurar un intérprete de Python][pycharm interpreter config] y [configurar un entorno virtual][pycharm config venv].

#### PyCharm y Pytest

  - Encontrarás los pasos para configurar pytest con PyCharm [aquí][pycharm pytest docs].
  - PyCharm usa `unittest` de forma predeterminada, así que debes tener `pytest` instalado en el entorno que uses con PyCharm (_consulta la documentación sobre el intérprete y el entorno de arriba_) y luego indicarle a PyCharm que lo use.
  - [Ejecutar tests][pycharm gui running tests] directamente desde la interfaz gráfica es muy fácil, pero no olvides echar un buen vistazo a los [parámetros de pytest][extra-arguments-pytest] subyacentes, para configurarlo a tu gusto.
  - Encontrarás documentación general sobre cómo ejecutar tests y depurar en PyCharm [aquí][pycharm run tests].
  - Encontrarás herramientas y guías adicionales de depuración [aquí][pycharm debugging tools].
    -  **advertencia**:  El plugin `coverage` de `pytest` rompe el depurador de PyCharm.
       Consulta [configuración de ejecución y depuración: pytest][pycharm debug configuration] para más información.

<br>

### <a name="spyder-ide">IDE Spyder

[Spyder][spyder-ide] es un IDE de Python gratuito, de código abierto y multiplataforma, pensado para la comunidad científica.
Suele incluirse con la distribución Anaconda de Python, pero se puede [instalar por separado][spyder standalone installers] y usar con cualquier versión de Python.
Recomendamos una instalación independiente para garantizar la máxima flexibilidad y evitar conflictos entre paquetes.

Spyder es totalmente compatible con entornos `venv` y `conda`.
Incluye un terminal interactivo [IPython][ipython] integrado, un depurador interactivo y una gran compatibilidad con la representación gráfica y la exploración de datos dentro del editor.
Las integraciones con [Jupyter Notebooks][spyder notebook plugin] y con [herramientas de testing][spyder unittest plugin] se ofrecen mediante plugins desarrollados por la comunidad.
También puedes escribir [tus propios plugins][writing spyder plugins] usando la API de Spyder.


- <details>
   <summary>Spyder: <a href="https://docs.spyder-ide.org/current/installation.html">guía de instalación</a></summary>

  - [Instaladores independientes][spyder standalone installers]
  - [Métodos de instalación alternativos][spyder alternate installation]
  - [Notas sobre la actualización de Spyder][spyder updating install]
  - [Guía de solución de problemas][spyder troubleshooting guide] de Spyder

  </details>

- <details>
   <summary>Spyder: <a href="https://docs.spyder-ide.org/current/quickstart.html">guía de inicio rápido</a></summary>

  - [Vídeo de primeros pasos][spyder first steps]
  - [Ejecutar mediante Anaconda][spyder with Anaconda]
  - [Crear un entorno de conda solo para Spyder][spyder conda env]

  </details>

- Spyder: [preguntas frecuentes][spyder faq]
- Configurar [versiones y entornos virtuales][spyder environments] de Python en Spyder
- Configurar Spyder para ejecutar tests de `unittest` y `pytest` mediante el [plugin unittest de Spyder][spyder unittest plugin]
- [Plugins de Spyder][spyder plugins list] adicionales

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] es un editor de texto gratuito, de código abierto y muy personalizable, escrito en Lisp.
Real Python ofrece una magnífica [guía de instalación y configuración][emacs setup at real python].

- La [Emacs Wiki][emacs wiki python programming] también tiene una buena guía para programar en Python con Emacs.
- [Full Stack Python][emacs at fullstack python] también reúne información y enlaces útiles para empezar con Emacs.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] es una versión gratuita y «mejorada» del editor de texto estándar de Unix `vi`.
Está disponible en una amplia variedad de sistemas operativos y distribuciones de Linux y Unix.
Real Python ofrece una magnífica [guía de instalación y configuración][vim setup at real python], y tienes prácticos chuletarios en [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] y [rtorr][rtorr vim cheat sheet].


Aunque decidas que editar código Python en `vim` no es para ti, te recomendamos familiarizarte con un conjunto básico de comandos.
`vim` o `vi` suele ser un editor de texto «base» o «predeterminado» en las distribuciones de Linux y Unix, y es el editor predeterminado para escribir los mensajes de commit de `git` (_entre otras cosas_) en esos sistemas.
Es muy probable que acabes en un sistema *nix necesitando editar un archivo de configuración con solo `vi` disponible, así que saber [cómo salir de vim][how do I quit vim] es (_como mínimo_) una buena defensa personal.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[repositorio de GitHub][spacemacs github repo]_) es una distribución de Emacs gratuita impulsada por la comunidad que combina funcionalidades de Emacs y de Vim.

- Encontrarás la documentación oficial [aquí][spacemacs official docs].
- Esta [guía][opensource spacemacs guide] de opensource ofrece un rápido repaso de las opciones de instalación y configuración.
- La [capa de Python][spacemacs python layer] de Spacemacs añade funcionalidades para tests, linting, gestión de entornos y formato de código.

<br>

### <a name="sublime-text"></a>Sublime Text

[Sublime Text][sublime text 4] es un editor de texto de pago para programar, creado por *Sublime HQ Pty Ltd*.
Es similar a [VS Code](#visual-studio-code), con muchos [paquetes y plugins][sublime package control] para personalizarlo.
También puedes [desarrollar tus propios plugins][sublime plugin development] para el editor usando Python.

- [Comprar e instalar][sublime purchasing and installing] Sublime.
- [Documentación][sublime official docs] y [documentación de soporte][sublime support docs] de Sublime.
- [Documentación de la comunidad][sublime community docs] de Sublime.
- Full Stack Python tiene una magnífica guía sobre [Sublime Text][sublime at fullstack python], con muchos enlaces a tutoriales.
- Real Python también ofrece una magnífica guía para [configurar Sublime Text 3][sublime text at real python].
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