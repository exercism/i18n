# الأدوات


~~~~exercism/note

هذه مجموعة من الأدوات الشائعة في مجتمعنا.
ولا يُقصد بها أن تكون إلزامية أو شاملة.
نرى أن هذه الأدوات تؤدي عملها جيدًا، لكن هناك بالتأكيد أدوات أخرى جيدة أيضًا.
وإذا كانت لديك توصية بمحرر أو بيئة تطوير متكاملة أو أداة أو إضافة، فنشجعك على إضافتها إلى هذا المستند.
يمكنك اقتراح التغييرات عبر فتح نقاش في [المنتدى][forum].

[forum]: https://forum.exercism.org
~~~~

---

- [البيئات](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [مغلّف البيئة الافتراضية](#virtual-environment-wrapper)
- [المحررات وبيئات التطوير المتكاملة](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python في Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


قبل أن تبدأ الاستكشاف، تأكد من تثبيت إصدار حديث من Python.
تدعم منصة Exercism على الويب حاليًا `Python 3.11 - 3.15.2` (_التمارين والاختبارات_) و`Python 3.15.2` (_الأدوات_).
ويستخدم مشغّل الاختبارات على الإنترنت حاليًا `pytest 9.2.0`.
ويستخدم المحلّل على الإنترنت `pylint 4.1.5`.
قد يؤدي استخدام إصدارات مختلفة من `Python` أو `pytest` أو `pylint` محليًا إلى نتائج مختلفة عن الموقع.
لمزيد من المعلومات، راجع [تثبيت Python محليًا][Installing Python locally].

<br>

## <a name="virtual-environments"></a>البيئات الافتراضية

توفّر بيئات Python الافتراضية عزلًا خفيفًا لوقت التشغيل والحزم.
 ويمكن أن تساعدك في تنظيم مشاريعك عبر إبقاء حزم Python التي تثبّتها مجمّعة معًا داخل مجلد بيئة معيّن.
يمكن لبيئات مختلفة أن تحتوي على إصدارات مختلفة من وقت تشغيل Python إلى جانب أي تبعيات للمشروع أو المكتبة.
يساعد ذلك في تجنّب الأخطاء وحالات عدم التوافق الناتجة عن ترقية مكتبة لمشروع ما بحيث "تكسر" تبعية في مشروع آخر.

هناك العديد من الأدوات التي تُنشئ *بيئات افتراضية* أو ما يشبهها قيد الاستخدام اليوم، وهناك توجّه متنامٍ نحو استخدام [بيانات تعريف النص البرمجي المضمّن][PEP723]، أو [حاويات التطوير][dev containers]، أو [docker][docker] بدلًا من البيئات الافتراضية.
من المهم أن تجرّب استراتيجيات مختلفة وأن تجد ما يناسب أسلوبك في التطوير واحتياجات مشروعك.
لا تفترض أن الاستراتيجيات هنا تصلح للجميع، أو أنها خياراتك الوحيدة.
للحصول على عرض عام أوسع لأدوات لم نغطّها هنا، اطّلع على [هذا المنشور من مدونة Bas Nijholt][bas nihholt] وابقَ فضوليًا.


هناك ثلاث أدوات رئيسية *للبيئات الافتراضية* سنتناولها هنا: `venv` من المكتبة القياسية في Python، و`conda env` الخارجية التي تستخدم مدير الحزم `conda` وعادةً توزيعة Anaconda من Python، و`uv` البديل الخارجي لـ `pip` + `venv`.
جميعها الثلاث سهلة الاستخدام و/أو التثبيت إلى حد كبير.

بالإضافة إلى ذلك، فإن `PyEnv` و`Poetry` و[virtualenvwrapper][virtualenvwrapper] أدوات يمكن أن تساعدك في إدارة إصدارات متعددة من Python وبيئات Python متعددة على الجهاز نفسه.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>إنشاء بيئة افتراضية باستخدام `venv`

لإنشاء بيئة افتراضية باستخدام `venv`، انتقل بـ `cd` إلى المجلد الذي تريد تخزين بيئاتك فيه.
يجب أن يكون هذا المجلد **منفصلًا عن** كود مشروعك، وألا **تضيفه** إلى نظام التحكم في الإصدارات.
بعد ذلك، شغّل أمر `venv` مع اسم المجلد الذي تريد تخزين هذه **البيئة** المعيّنة فيه.
من الشائع تسمية ذلك المجلد `<project-name-here>_venv`:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
لتفعيل البيئة الافتراضية، شغّل الأمر التالي:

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

لتفعيل البيئة الافتراضية، شغّل الأمر التالي:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

بمجرد تفعيل `venv`، يمكنك تشغيل أوامر `pip` لتثبيت الحزم "داخل" البيئة.
ستُربط الحزم المثبّتة بإصدار Python الخاص بـ `venv`، وستكون موجودة داخل `{name_of_virtual_env}/lib`.

يمكن _إلغاء تفعيل_ بيئة افتراضية باستدعاء النص البرمجي `deactivate`، الموجود في المجلد نفسه الذي يوجد فيه `activate`.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>إنشاء بيئة افتراضية باستخدام `conda`

*يمكن تثبيت أحدث إصدار من `conda` عبر [miniconda][miniconda].*
ورقة الغش هذه الخاصة بـ [`conda`][conda-cheatsheet] مفيدة جدًا، وكذلك [وثائق `conda`][conda-docs].

أُنشئت `conda` في الأصل كمدير حزم لـ Python لتوزيعة [`Anaconda distribution`][anaconda] الشائعة لـ "Python العلمي"، ثم عُمّمت ووُسّعت لاحقًا.
تشبه بيئات Conda بيئات `venv`، والفرق الجوهري أن conda تستطيع إنشاء بيئات افتراضية وتثبيت حزم للعديد من لغات البرمجة الأخرى إلى جانب Python.

تشمل اللغات التي تدعمها Conda كلاً من `R` و`JavaScript` و`Ruby` و`Fortran` و`C/C++` و`Scala` و`Java` وغيرها.
لمقارنة أوامر conda بأوامر venv، راجع [مرجع الأوامر][conda command ref] الخاص بـ conda.

<br>

#### MacOS/Linux

لإنشاء بيئة `conda`، اكتب ما يلي، مع استبدال `{name of environment}` بالاسم الذي تختاره، و`python={version}` بإصدار Python الذي تريده.
ويمكن أن يتبع ذلك أي حزم إضافية ترغب في تثبيتها داخل البيئة:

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

يستخدم إنشاء بيئة `conda` على Windows الأوامر العامة نفسها المستخدمة في Linux/MacOS.
ومع ذلك، يُوصى باستخدام موجّه أوامر `cmd` أو `powershell` الخاص بـ Anaconda بدلًا من إضافة `conda` إلى مسار النظام (path):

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

إليك وثائق `uv` حول المشاريع: [العمل على المشاريع باستخدام uv][uv-working-on-projects]

`uv` أداة لإدارة حزم ومشاريع Python من [Astral][astral]، مكتوبة بـ [Rust][rust programming language].
صُمّمت لتكون بديلًا عن `pip` و`venv` و`poetry` وغيرها من أدوات إدارة حزم وتبعيات Python.
وعلى عكس `Conda` أو `Mamba`، فإن `uv` متخصصة في Python فقط.
 ومع ذلك، تدعم `uv` بناء وحدات امتداد Python المكتوبة بلغات أخرى مثل Fortran.
Astral هي أيضًا مطوّرة [Ruff][ruff] المدقّق الشهير و[TY][ty]، مدقّق الأنواع الساكن لتلميحات الأنواع في Python، وكلاهما مكتوب بـ Rust.


بدلًا من الدخول في التفاصيل هنا، فإن [وثائق UV][uv documentation] هي أفضل مصدر لديك للتثبيت والإعداد.

### <a name="virtual-environment-wrapper">مغلّف البيئة الافتراضية

المستندات والخلفية: [virtualenvwrapper][virtualenvwrapper].

تعمل حزمة `virtualenvwrapper` فوق `venv` لإدارة جميع بيئاتك الافتراضية في مكان واحد.
 يمكنك إنشاء البيئات ونسخها وحذفها والتبديل بينها بأوامر شبيهة بأوامر Linux مثل `lsvirtualenv` (_لسرد البيئات_) و`mkvirtualenv` (_لإنشاء بيئة_).
  كما تتيح لك إضافة أدوات إدارة إضافية باستخدام الإضافات.
  ويمكنك حتى إنشاء إضافاتك الخاصة للأداة باستخدام [هذا الدرس][venv wrapper tutorial].

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` هي نسخة Python المنشعبة من أداتي `rbenv`/`ruby-build` الشهيرتين، معدّلة لـ Python.
وهي في جوهرها مجموعة من النصوص البرمجية والأدوات الوسيطة التي تتيح ضبط إصدارات Python على مستوى النظام وعلى مستوى المستخدم.
وهي تحاول التمسك بتقاليد Unix في أداة ذات غرض واحد، غير مزعجة، تؤدي مهمة واحدة بإتقان.

يمكن العثور على `pyenv` ووثائق `pyenv` على [GitHub][pyenv on github].


<br><br>


## <a name="editors-and-ides"></a>المحررات وبيئات التطوير المتكاملة
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] محرر كود مجاني من إنتاج Microsoft.
يتضمن دعمًا ممتازًا لكل من [البيئات الافتراضية وبيئات conda][virtual environments in vscode]، وكذلك [`docker`][docker in vscode] (_عبر [إضافة docker][vs code docker plugin]_)، ويمكن توسيعه بالعديد من الإضافات المختلفة [للاختبار][python testing in vscode] و[التدقيق][linting python in vscode] و[التنسيق][formatting python in vscode] و[تطوير الويب][python web dev in vscode].

#### <a name="python-for-vs-code"></a>Python في VS Code

_Extension-id: ms-python.python_

![ترويسة إضافة Python على VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

تُعد إضافة Python من Microsoft إضافة Python الرسمية من Microsoft إلى VS Code، ويُوصى بتثبيتها بشدة.
وتتضمن مجموعة واسعة من الميزات، بما في ذلك إدارة البيئات وإدارة الاختبارات والتدقيق والتنقيح.
اعتبارًا من [أحدث إصدار][vs code python latest release]، سيؤدي تثبيت إضافة Python من Microsoft إلى تنزيل [pylance][vs code pylance] (_حزمة شهيرة لتدقيق كود Python والتحقق منه_)، و[Python Debugger][python-debugger]، و[Python Environments][python-environments].
(للعمل مع Jupyter Notebooks، يجب تثبيت إضافة [Jupyter][vs code jupyter] أيضًا.)

- يتوفر درس للإعداد [هنا][python extension setup tutorial]، كما أن [مرجع الإعدادات][vs code python settings reference] مفيد جدًا.
- يمكن العثور على معلومات حول إعداد إصدارات Python والعمل مع البيئات الافتراضية [هنا][virtual environments in vscode].
- يمكن العثور على معلومات حول إعداد unittest وpytest والعمل بهما في VS Code [هنا][python testing in vscode].

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] هو `IDE` (_بيئة تطوير متكاملة_) من تطوير [JetBrains][jetbrains].
 وهو مصمّم خصيصًا لـ Python ويحظى بشعبية بين المحترفين .
 وكما هو الحال مع VS Code، يمكن توسيعه بإضافات وسمات وأدوات تنسيق متنوعة مدفوعة ومجانية.
 كما تدعم النسخة المدفوعة [تطوير Django][pycharm django dev] و[التطوير باستخدام Docker][pycharm docker] و[التكامل مع قواعد البيانات][pycharm database tools].

- يمكن العثور على معلومات حول إعداد إصدارات Python في [تهيئة مفسّر Python][pycharm interpreter config] و[تهيئة بيئة افتراضية][pycharm config venv].

#### PyCharm و Pytest

  - يمكن العثور على خطوات إعداد pytest مع pycharm [هنا][pycharm pytest docs].
  - يستخدم PyCharm `unittest` افتراضيًا، لذا يجب أن تكون `pytest` مثبّتة في البيئة التي تستخدمها مع pycharm (_راجع مستندات المفسّر والبيئة أعلاه_)، ثم وجّه pycharm إليها.
  - [تشغيل الاختبارات][pycharm gui running tests] مباشرة من واجهة المستخدم سهل جدًا، لكن لا تنسَ إلقاء نظرة جيدة على [معاملات pytest][extra-arguments-pytest] الأساسية، حتى تضبطها كما يروق لك.
  - يمكن العثور على وثائق عامة حول تشغيل الاختبارات والتنقيح في pycharm [هنا][pycharm run tests].
  - يمكن العثور على أدوات وإرشادات تنقيح إضافية [هنا][pycharm debugging tools].
    -  **تحذير**:  ستُعطّل إضافة `coverage` الخاصة بـ `pytest` مُنقّح pycharm.
       راجع [تهيئة التشغيل/التنقيح: pytest][pycharm debug configuration] لمزيد من المعلومات.

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] بيئة تطوير متكاملة لـ Python، مجانية ومفتوحة المصدر ومتعددة المنصات، مصمّمة للمجتمع العلمي.
وهي غالبًا مضمنة مع توزيعة Anaconda من Python، لكن يمكن [تثبيتها بمفردها][spyder standalone installers] واستخدامها مع أي إصدار من Python.
نوصي بتثبيت مستقل لضمان أقصى قدر من المرونة، ولتفادي أي تعارضات بين الحزم.

تدعم Spyder بيئات `venv` و`conda` بالكامل.
وتتضمن طرفية تفاعلية مدمجة [IPython][ipython]، ومُنقّحًا تفاعليًا، ودعمًا غنيًا لرسم المخططات واستكشاف البيانات داخل المحرر.
وتُوفَّر التكاملات مع [Jupyter Notebooks][spyder notebook plugin] و[أدوات الاختبار][spyder unittest plugin] عبر إضافات طوّرها المجتمع.
ويمكنك أيضًا كتابة [إضافاتك الخاصة][writing spyder plugins] باستخدام Spyder API.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">دليل التثبيت</a></summary>

  - [مثبّتات مستقلة][spyder standalone installers]
  - [طرق تثبيت بديلة][spyder alternate installation]
  - [ملاحظات حول ترقية Spyder][spyder updating install]
  - [دليل استكشاف الأخطاء وإصلاحها][spyder troubleshooting guide] الخاص بـ Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">دليل البدء السريع</a></summary>

  - [فيديو الخطوات الأولى][spyder first steps]
  - [التشغيل عبر Anaconda][spyder with Anaconda]
  - [إنشاء بيئة conda مخصصة لـ Spyder][spyder conda env]

  </details>

- Spyder [الأسئلة الشائعة][spyder faq]
- ضبط [إصدارات Python/البيئات الافتراضية][spyder environments] في Spyder
- إعداد Spyder لتشغيل اختبارات `unittest` و`pytest` عبر [spyder unittest plugin][spyder unittest plugin]
- المزيد من [إضافات Spyder][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] محرر نصوص مجاني ومفتوح المصدر وقابل للتخصيص بدرجة عالية، مكتوب بـ Lisp.
ويتوفر [دليل ممتاز للتثبيت والإعداد][emacs setup at real python] على Real Python.

- كما يضم [Emacs Wiki][emacs wiki python programming] دليلًا جيدًا للبرمجة بـ Python باستخدام Emacs.
- كما يجمع [Full Stack Python][emacs at fullstack python] بعض المعلومات والروابط المفيدة للبدء مع Emacs.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] نسخة مجانية و"محسّنة" من محرر النصوص `vi` القياسي في Unix.
وهو متاح على مجموعة واسعة من أنظمة التشغيل وتوزيعات Linux/Unix.
ويتوفر [دليل ممتاز للتثبيت والإعداد][vim setup at real python] على Real Python، كما تتوفر أوراق غش مفيدة على [vimsheet][vim cheat sheet] و[glump][glump vim cheatsheet] و[rtorr][rtorr vim cheat sheet].


حتى إذا قرّرت أن تحرير كود Python في `vim` ليس مناسبًا لك، يُوصى بأن تتعرّف على مجموعة أساسية من الأوامر.
غالبًا ما يكون `vim` أو `vi` محرر النصوص "الأساسي" أو "الافتراضي" في توزيعات Linux وUnix، وهو المحرر الافتراضي لرسائل `git` commit (_من بين أمور أخرى_) على تلك الأنظمة.
من المرجّح أن تجد نفسك على نظام *nix بحاجة إلى تحرير ملف إعدادات مع توفّر `vi` فقط، لذا فإن معرفة كيفية [الخروج من vim][how do I quit vim] (_على أقل تقدير_) دفاع جيد عن النفس.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[مستودع github][spacemacs github repo]_) توزيعة مجانية من Emacs يقودها المجتمع وتجمع بين وظائف Emacs وVim.

- يمكن العثور على الوثائق الرسمية [هنا][spacemacs official docs].
- يقدّم [هذا الدليل][opensource spacemacs guide] على opensource عرضًا سريعًا لخيارات التثبيت والإعداد.
- تضيف [طبقة Python][spacemacs python layer] في Spacemacs وظائف للاختبار والتدقيق وإدارة البيئات وتنسيق الكود.

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime Text][sublime text 4] محرر نصوص مدفوع للبرمجة، من إنتاج *Sublime HQ Pty Ltd*.
وهو مشابه لـ [VS Code](#visual-studio-code)، مع العديد من [الحزم والإضافات][sublime package control] للتخصيص.
يمكنك أيضًا [تطوير إضافات][sublime plugin development] خاصة بك للمحرر باستخدام Python.

- [شراء وتثبيت][sublime purchasing and installing] Sublime.
- [وثائق][sublime official docs] Sublime و[وثائق الدعم][sublime support docs].
- [وثائق المجتمع][sublime community docs] الخاصة بـ Sublime.
- يقدّم Full Stack Python دليلًا ممتازًا حول [Sublime Text][sublime at fullstack python]، مع العديد من الروابط إلى دروس.
- كما تقدّم Real Python دليلًا ممتازًا لـ [إعداد Sublime Text 3][sublime text at real python].
- كما يقدّم مشروع Chromium [تعليمات الإعداد والاستخدام][sublime chromium setup].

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