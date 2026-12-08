# ابزارها


~~~~exercism/note

این مجموعه‌ای از ابزارهایی است که در جامعه‌ی ما محبوب‌اند.
قصد ما تجویز کردن یا ادعای کامل بودن نیست.
به نظر ما این ابزارها کارشان را خوب انجام می‌دهند، اما بی‌شک ابزارهای خوب دیگری هم وجود دارند.
اگر پیشنهادی برای ویرایشگر، IDE، ابزار یا افزونه دارید، از شما می‌خواهیم آن را به همین سند اضافه کنید.
می‌توانید تغییرات را با باز کردن یک موضوع در [انجمن][forum] پیشنهاد دهید.

[forum]: https://forum.exercism.org
~~~~

---

- [محیط مجازی](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [پوشش محیط مجازی](#virtual-environment-wrapper)
- [ویرایشگر و IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python برای Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


پیش از آنکه شروع به کاوش کنید، مطمئن شوید که نسخه‌ی تازه‌ای از Python نصب شده باشد.
پلتفرم وب Exercism در حال حاضر از `Python 3.11 - 3.15.2` (_تمرین‌ها و Testها_) و `Python 3.15.2` (_ابزارها_) پشتیبانی می‌کند.
اجراکننده‌ی Test آنلاین ما در حال حاضر از `pytest 9.2.0` استفاده می‌کند.
تحلیل‌گر آنلاین ما از `pylint 4.1.5` استفاده می‌کند.
استفاده از نسخه‌های متفاوت `Python`، `pytest` یا `pylint` به‌صورت محلی ممکن است نتایجی متفاوت از وب‌سایت به شما بدهد.
برای اطلاعات بیشتر، به [نصب Python به‌صورت محلی][Installing Python locally] مراجعه کنید.

<br>

## <a name="virtual-environments"></a>محیط مجازی

محیط‌های مجازی Python جداسازی سبکی از زمان اجرا و بسته‌ها فراهم می‌کنند.
 آن‌ها می‌توانند با گرد هم نگه‌داشتن بسته‌های Python که نصب می‌کنید درون پوشه‌ی یک محیط مشخص، به سازمان‌دهی پروژه‌هایتان کمک کنند.
محیط‌های مختلف می‌توانند نسخه‌های متفاوتی از زمان اجرای Python را همراه با وابستگی‌های هر پروژه یا کتابخانه نگه دارند.
این کار به پیشگیری از Bugها و ناسازگاری‌هایی کمک می‌کند که از ارتقای یک کتابخانه برای یک پروژه و «شکستن» یک وابستگی در پروژه‌ای دیگر ناشی می‌شوند.

امروزه ابزارهای زیادی در قالب *محیط مجازی* و *شبه‌محیط مجازی* به کار می‌روند و جنبشی رو به رشد وجود دارد که به‌جای محیط‌های مجازی از [فراداده‌ی درون‌خطی اسکریپت][PEP723]، [کانتینرهای توسعه][dev containers] یا [docker][docker] استفاده کند.
مهم است که راهبردهای مختلف را امتحان کنید و راهبردی را بیابید که با سبک توسعه و نیازهای پروژه‌ی شما سازگار است.
فرض نکنید که راهبردهای اینجا برای همه یکسان جواب می‌دهند یا تنها گزینه‌های شما هستند.
برای مروری کلی‌تر بر ابزارهایی که اینجا پوشش داده نشده‌اند، [این نوشته‌ی وبلاگ از Bas Nijholt][bas nihholt] را ببینید و کنجکاو بمانید.


سه ابزار اصلی *محیط مجازی* را اینجا بررسی می‌کنیم: [`venv`][venv] از کتابخانه‌ی استاندارد Python، [`conda env`][condaenv] از طرف سوم که از مدیر بسته‌ی [`conda`][conda] و (_معمولاً_) توزیع Anaconda Python استفاده می‌کند، و [`uv`][uv] که جانشین `pip` + `venv` از طرف سوم است.
هر سه استفاده و/یا نصبشان نسبتاً ساده است.

به‌علاوه، [`PyEnv`][pyenv]، [`Poetry`][poetry] و [virtualenvwrapper][virtualenvwrapper] ابزارهایی هستند که می‌توانند به مدیریت چندین نسخه از Python و چندین محیط Python روی یک ماشین کمک کنند.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>ساخت محیط مجازی با `venv`

برای ساخت محیط مجازی با `venv`، با `cd` به پوشه‌ای بروید که می‌خواهید محیط‌هایتان را در آن نگه دارید.
این پوشه باید **جدا از** Code پروژه‌تان باشد و پوشه‌ای که **نمی‌خواهید** آن را در کنترل نسخه ثبت کنید.
سپس فرمان `venv` را با نام پوشه‌ای اجرا کنید که می‌خواهید این **محیط** خاص را در آن نگه دارید.
قرارداد رایج این است که آن پوشه را `<project-name-here>_venv` بنامید:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
برای فعال‌سازی محیط مجازی، فرمان زیر را اجرا کنید:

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

برای فعال‌سازی محیط مجازی، فرمان زیر را اجرا کنید:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

وقتی یک `venv` فعال شد، می‌توانید فرمان‌های `pip` را برای نصب بسته‌ها «درون» محیط اجرا کنید.
بسته‌های نصب‌شده به نسخه‌ی Python همان `venv` گره می‌خورند و درون `{name_of_virtual_env}/lib` قرار می‌گیرند.

_غیرفعال‌سازی_ یک محیط مجازی با فراخوانی اسکریپت `deactivate` انجام می‌شود که در همان پوشه‌ی `activate` قرار دارد.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>ساخت محیط مجازی با `conda`

*آخرین نسخه‌ی `conda` را می‌توان از طریق [miniconda][miniconda] نصب کرد.*
این [برگه‌ی تقلب `conda`][conda-cheatsheet] بسیار کمک‌کننده است، و همچنین [مستندات `conda`][conda-docs].

`conda` در ابتدا به‌عنوان مدیر بسته‌ی Python برای توزیع محبوب [`Anaconda distribution`][anaconda] از «Python علمی» ساخته شد و بعدها تعمیم یافت و گسترده‌تر شد.
محیط‌های conda شبیه `venv`ها هستند، با این تفاوت اصلی که conda می‌تواند علاوه بر Python، برای بسیاری از زبان‌های برنامه‌نویسی دیگر هم محیط مجازی بسازد و بسته نصب کند.

زبان‌های پشتیبانی‌شده توسط conda شامل `R`، `JavaScript`، `Ruby`، `Fortran`، `C/C++`، `Scala`، `Java` و موارد دیگر است.
برای مقایسه‌ی فرمان‌های conda و venv، به [مرجع فرمان][conda command ref] conda نگاه کنید.

<br>

#### MacOS/Linux

برای ساخت یک محیط `conda`، فرمان زیر را تایپ کنید و `{name of environment}` را با نام دلخواهتان و `python={version}` را با نسخه‌ی موردنظر Python جایگزین کنید.
پس از آن می‌توانید هر بسته‌ی اضافه‌ای را که می‌خواهید درون محیط نصب کنید بیاورید:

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

ساخت محیط `conda` در Windows از همان فرمان‌های کلی Linux/MacOS استفاده می‌کند.
با این حال، توصیه می‌شود به‌جای افزودن `conda` به مسیر (path) خود، از اعلان‌های `cmd` یا `powershell` مربوط به Anaconda استفاده کنید:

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

مستندات `uv` درباره‌ی پروژه‌ها اینجاست: [کار روی پروژه‌ها با uv][uv-working-on-projects]

`uv` یک ابزار مدیریت بسته و پروژه‌ی Python از [Astral][astral] است که با [Rust][rust programming language] نوشته شده است.
این ابزار برای جایگزینی `pip`، `venv`، `poetry` و دیگر ابزارهای بسته‌بندی/مدیریت وابستگی Python طراحی شده است.
برخلاف `Conda` یا `Mamba`، `uv` تنها برای Python تخصصی و سفارشی شده است.
 با این حال، `uv` از ساخت ماژول‌های افزونه‌ی Python که با زبان‌هایی دیگر مانند Fortran نوشته شده‌اند پشتیبانی می‌کند.
Astral همچنین توسعه‌دهنده‌ی [Ruff][ruff]، ابزار محبوب لینت، و [TY][ty]، بررسی‌کننده‌ی نوع ایستا برای راهنمای نوع Python است؛ هر دو با Rust نوشته شده‌اند.


به‌جای پرداختن به جزئیات در اینجا، [مستندات UV][uv documentation] بهترین منبع شما برای نصب و راه‌اندازی است.

### <a name="virtual-environment-wrapper">پوشش محیط مجازی

مستندات و پیشینه: [virtualenvwrapper][virtualenvwrapper].

بسته‌ی `virtualenvwrapper` روی `venv` کار می‌کند تا همه‌ی محیط‌های مجازی شما را در یک جا مدیریت کند.
 می‌توانید با فرمان‌هایی شبیه به Linux مانند `lsvirtualenv` (_برای فهرست کردن محیط‌ها_) و `mkvirtualenv` (_برای ساختن یک محیط_) محیط بسازید، کپی کنید، حذف کنید و میان آن‌ها جابه‌جا شوید.
  همچنین به شما اجازه می‌دهد با استفاده از افزونه‌ها ابزارهای مدیریتی بیشتری اضافه کنید.
  حتی می‌توانید با [این آموزش][venv wrapper tutorial] افزونه‌های خودتان را برای این ابزار بسازید.

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` نسخه‌ی Python از ابزارهای محبوب `rbenv`/`ruby-build` است که برای Python تغییر داده شده‌اند.
این ابزار در اصل مجموعه‌ای از اسکریپت‌ها و shimهاست که امکان تعیین نسخه‌ی Python هم به‌صورت سراسری و هم مخصوص هر کاربر را فراهم می‌کند.
می‌کوشد به سنت Unix پایبند بماند: ابزاری تک‌منظوره و بی‌مزاحمت که یک کار را خوب انجام می‌دهد.

`pyenv` و مستندات `pyenv` را می‌توانید در [GitHub][pyenv on github] پیدا کنید.


<br><br>


## <a name="editors-and-ides"></a>ویرایشگر و IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] یک ویرایشگر Code رایگان است که Microsoft ساخته است.
از هر دو [محیط مجازی/conda][virtual environments in vscode] و همچنین [`docker`][docker in vscode] (_از طریق [افزونه‌ی docker][vs code docker plugin]_) پشتیبانی خوبی دارد و می‌توان آن را با افزونه‌های گوناگون برای [Test کردن][python testing in vscode]، [لینت کردن][linting python in vscode]، [قالب‌بندی][formatting python in vscode] و [توسعه‌ی وب][python web dev in vscode] گسترش داد.

#### <a name="python-for-vs-code"></a>Python برای VS Code

_شناسه‌ی افزونه: ms-python.python_

![سرصفحه‌ی افزونه‌ی Python در VS Code](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

افزونه‌ی Python از Microsoft افزونه‌ی رسمی Microsoft برای Python در VS Code است و نصب آن به‌شدت توصیه می‌شود.
این افزونه ویژگی‌های گسترده‌ای دارد، از جمله مدیریت محیط، مدیریت Test، لینت کردن و debug کردن.
از [آخرین نسخه][vs code python latest release] به بعد، نصب افزونه‌ی Python از Microsoft، [pylance][vs code pylance] (_بسته‌ی محبوبی برای لینت کردن و اعتبارسنجی Code Python_)، [Python Debugger][python-debugger] و [Python Environments][python-environments] را هم دانلود می‌کند.
(برای کار با Jupyter Notebook، افزونه‌ی [Jupyter][vs code jupyter] هم باید نصب شود.)

- یک آموزش راه‌اندازی [اینجا][python extension setup tutorial] در دسترس است و [مرجع تنظیمات][vs code python settings reference] بسیار کمک‌کننده است.
- اطلاعات مربوط به تنظیم نسخه‌های Python و کار با محیط‌های مجازی را می‌توانید [اینجا][virtual environments in vscode] پیدا کنید.
- اطلاعات مربوط به راه‌اندازی و کار با unittest و pytest در VS Code را می‌توانید [اینجا][python testing in vscode] پیدا کنید.

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] یک `IDE` (_محیط توسعه‌ی یکپارچه_) است که [JetBrains][jetbrains] آن را ساخته است.
 این ابزار به‌طور ویژه برای Python ساخته شده و میان حرفه‌ای‌ها محبوب است.
 مانند VS Code، می‌توان آن را با افزونه‌ها، پوسته‌ها و قالب‌بندهای مختلف رایگان و غیررایگان گسترش داد.
 نسخه‌ی پولی آن هم از [توسعه‌ی Django][pycharm django dev]، [توسعه‌ی Docker][pycharm docker] و [یکپارچه‌سازی با پایگاه داده][pycharm database tools] پشتیبانی می‌کند.

- اطلاعات مربوط به تنظیم نسخه‌های Python را می‌توانید در [پیکربندی یک مفسر Python][pycharm interpreter config] و [پیکربندی یک محیط مجازی][pycharm config venv] پیدا کنید.

#### Pycharm و Pytest

  - مراحل راه‌اندازی pytest با pycharm را می‌توانید [اینجا][pycharm pytest docs] پیدا کنید.
  - pycharm به‌طور پیش‌فرض از `unittest` استفاده می‌کند، پس باید `pytest` را در محیطی که با pycharm استفاده می‌کنید نصب کرده باشید (_به سندهای مفسر و محیط در بالا نگاه کنید_) و سپس pycharm را به آن اشاره دهید.
  - [اجرای Testها][pycharm gui running tests] مستقیماً از رابط گرافیکی واقعاً آسان است، اما فراموش نکنید که نگاهی دقیق به [پارامترهای pytest][extra-arguments-pytest] بیندازید تا مطابق میل شما تنظیم شود.
  - مستندات کلی برای اجرای Testها و debug کردن در pycharm را می‌توانید [اینجا][pycharm run tests] پیدا کنید.
  - ابزارها و راهنمایی‌های بیشتر برای debug کردن را می‌توانید [اینجا][pycharm debugging tools] پیدا کنید.
    -  **هشدار**:  افزونه‌ی `coverage` برای `pytest`، debugger مربوط به pycharm را از کار می‌اندازد.
       برای اطلاعات بیشتر [پیکربندی اجرا/debug: pytest][pycharm debug configuration] را ببینید.

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] یک IDE رایگان و متن‌باز و چندسکویی برای Python است که برای جامعه‌ی علمی ساخته شده است.
معمولاً همراه با توزیع Anaconda از Python عرضه می‌شود، اما می‌توان آن را [به‌تنهایی نصب کرد][spyder standalone installers] و با هر نسخه‌ای از Python به کار برد.
ما نصب مستقل را توصیه می‌کنیم تا بیشترین انعطاف‌پذیری تضمین شود و هیچ تعارضی میان بسته‌ها پیش نیاید.

Spyder از محیط‌های `venv` و `conda` به‌طور کامل پشتیبانی می‌کند.
این ابزار شامل یک پایانه‌ی تعاملی [IPython][ipython]، یک debugger تعاملی و پشتیبانی غنی برای رسم نمودار و کاوش داده درون ویرایشگر است.
یکپارچه‌سازی با [Jupyter Notebook][spyder notebook plugin] و [ابزارهای Test][spyder unittest plugin] از طریق افزونه‌هایی که جامعه توسعه داده‌اند فراهم می‌شود.
همچنین می‌توانید با استفاده از API مربوط به Spyder، [افزونه‌های خودتان][writing spyder plugins] را بنویسید.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">راهنمای نصب</a></summary>

  - [نصب‌کننده‌های مستقل][spyder standalone installers]
  - [روش‌های نصب جایگزین][spyder alternate installation]
  - [نکاتی درباره‌ی ارتقای Spyder][spyder updating install]
  - [راهنمای عیب‌یابی][spyder troubleshooting guide] Spyder

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">راهنمای شروع سریع</a></summary>

  - [ویدیوی گام‌های نخست][spyder first steps]
  - [اجرا از طریق Anaconda][spyder with Anaconda]
  - [ساخت یک محیط conda فقط برای Spyder][spyder conda env]

  </details>

- [پرسش‌های متداول][spyder faq] Spyder
- تنظیم [نسخه‌ها/محیط‌های مجازی][spyder environments] Python در Spyder
- راه‌اندازی Spyder برای اجرای Testهای `unittest` و `pytest` از طریق [افزونه‌ی unittest در Spyder][spyder unittest plugin]
- [افزونه‌های بیشتر][spyder plugins list] برای Spyder

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] یک ویرایشگر متن رایگان، متن‌باز و به‌شدت قابل‌سفارشی‌سازی است که با Lisp نوشته شده است.
یک [راهنمای نصب و راه‌اندازی][emacs setup at real python] عالی در Real Python در دسترس است.

- [Emacs Wiki][emacs wiki python programming] هم راهنمای خوبی برای برنامه‌نویسی Python با Emacs دارد.
- [Full Stack Python][emacs at fullstack python] نیز اطلاعات و پیوندهای خوبی برای شروع کار با Emacs گرد آورده است.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] نسخه‌ی رایگان و «بهبودیافته»ی ویرایشگر متن استاندارد Unix یعنی `vi` است.
این ویرایشگر روی طیف گسترده‌ای از سیستم‌های عامل و توزیع‌های Linux/Unix در دسترس است.
یک [راهنمای نصب و راه‌اندازی][vim setup at real python] عالی در Real Python در دسترس است و برگه‌های تقلب مفیدی در [vimsheet][vim cheat sheet]، [glump][glump vim cheatsheet] و [rtorr][rtorr vim cheat sheet] موجود است.


حتی اگر تصمیم بگیرید که ویرایش Code Python در `vim` مناسب شما نیست، توصیه می‌شود با مجموعه‌ای پایه از فرمان‌ها آشنا شوید.
`vim` یا `vi` اغلب ویرایشگر متن «پایه» یا «پیش‌فرض» در توزیع‌های Linux و Unix است و در آن سیستم‌ها ویرایشگر پیش‌فرض برای پیام‌های commit مربوط به `git` است (_از جمله موارد دیگر_).
احتمال زیادی دارد که روزی روی یک سیستم *nix باشید و بخواهید پرونده‌ی پیکربندی‌ای را ویرایش کنید که تنها `vi` در دسترس است؛ پس دانستن اینکه [چگونه از vim خارج شویم][how do I quit vim] (_دست‌کم_) دفاع شخصی خوبی است.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[مخزن GitHub][spacemacs github repo]_) یک توزیع رایگان و جامعه‌محور از Emacs است که کارکردهای Emacs و Vim را با هم ترکیب می‌کند.

- مستندات رسمی را می‌توانید [اینجا][spacemacs official docs] پیدا کنید.
- این [راهنما][opensource spacemacs guide] در opensource مروری سریع بر گزینه‌های نصب و پیکربندی ارائه می‌دهد.
- [لایه‌ی python][spacemacs python layer] در spacemacs کارکردهایی برای Test کردن، لینت کردن، مدیریت محیط و قالب‌بندی Code اضافه می‌کند.

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime text][sublime text 4] یک ویرایشگر متن پرداختی برای برنامه‌نویسی است که *Sublime HQ Pty Ltd* ساخته است.
این ویرایشگر شبیه [VS Code](#visual-studio-code) است و بسته‌ها و افزونه‌های زیادی برای سفارشی‌سازی دارد.
همچنین می‌توانید با Python [افزونه‌های خودتان][sublime plugin development] را برای این ویرایشگر توسعه دهید.

- [خرید و نصب][sublime purchasing and installing] Sublime.
- [مستندات][sublime official docs] و [مستندات پشتیبانی][sublime support docs] Sublime.
- [مستندات جامعه][sublime community docs] Sublime.
- Full Stack Python راهنمای خوبی درباره‌ی [Sublime Text][sublime at fullstack python] دارد، با پیوندهای زیادی به آموزش‌ها.
- Real Python هم راهنمای خوبی برای [راه‌اندازی Sublime Text 3][sublime text at real python] ارائه می‌دهد.
- پروژه‌ی Chromium هم دستورالعمل‌هایی برای [راه‌اندازی و استفاده][sublime chromium setup] دارد.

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