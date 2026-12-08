# টুলস


~~~~exercism/note

এটি আমাদের কমিউনিটিতে জনপ্রিয় কিছু টুলের সংগ্রহ।
এটি বাধ্যতামূলক বা সম্পূর্ণ হওয়ার উদ্দেশ্যে নয়।
আমাদের মনে হয় এই টুলগুলো তাদের কাজ ভালোভাবে করে, তবে নিশ্চিতভাবেই আরও ভালো টুল আছে।
আপনার যদি এডিটর, IDE, টুল বা প্লাগ-ইনের কোনো সুপারিশ থাকে, তবে এই ডকুমেন্টে সেটি যোগ করার জন্য আমরা উৎসাহ দিই।
আমাদের [ফোরামে][forum] একটি থ্রেড খুলে আপনি পরিবর্তনের প্রস্তাব দিতে পারেন।

[forum]: https://forum.exercism.org
~~~~

---

- [এনভায়রনমেন্ট](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [ভার্চুয়াল এনভায়রনমেন্ট র‍্যাপার](#virtual-environment-wrapper)
- [এডিটর ও IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [Python for Visual Studio Code](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


শুরু করার আগে নিশ্চিত হয়ে নিন যে আপনার কাছে Python-এর একটি সাম্প্রতিক সংস্করণ ইনস্টল করা আছে।
Exercism ওয়েব প্ল্যাটফর্ম বর্তমানে `Python 3.11 - 3.15.2` (_অনুশীলনী ও টেস্ট_) এবং `Python 3.15.2` (_টুলিং_) সাপোর্ট করে।
আমাদের অনলাইন টেস্ট রানার বর্তমানে `pytest 9.2.0` ব্যবহার করে।
আমাদের অনলাইন অ্যানালাইজার `pylint 4.1.5` ব্যবহার করে।
লোকালি `Python`, `pytest` বা `pylint`-এর ভিন্ন সংস্করণ ব্যবহার করলে ওয়েবসাইটের চেয়ে ভিন্ন ফলাফল পেতে পারেন।
আরও তথ্যের জন্য দেখুন [লোকালি Python ইনস্টল করা][Installing Python locally]।

<br>

## <a name="virtual-environments"></a>ভার্চুয়াল এনভায়রনমেন্ট

Python-এর ভার্চুয়াল এনভায়রনমেন্ট হালকা রানটাইম ও প্যাকেজ আইসোলেশন দেয়।
 আপনি যে Python প্যাকেজগুলো ইনস্টল করেন, সেগুলোকে একটি নির্দিষ্ট এনভায়রনমেন্ট ডিরেক্টরির ভেতরে একসাথে রাখার মাধ্যমে এগুলো আপনার প্রজেক্ট গুছিয়ে রাখতে সাহায্য করে।
ভিন্ন ভিন্ন এনভায়রনমেন্টে Python রানটাইমের ভিন্ন সংস্করণ এবং প্রজেক্ট বা লাইব্রেরির যেকোনো নির্ভরতা একসাথে থাকতে পারে।
এটি একটি প্রজেক্টের জন্য কোনো লাইব্রেরি আপগ্রেড করার ফলে অন্য প্রজেক্টের নির্ভরতা "ভেঙে যাওয়া"-র মতো বাগ ও অসঙ্গতি এড়াতে সাহায্য করে।

আজ অনেক ধরনের *ভার্চুয়াল এনভায়রনমেন্ট* ও *ভার্চুয়াল এনভায়রনমেন্ট-সদৃশ* টুল ব্যবহৃত হয়, আর ভার্চুয়াল এনভায়রনমেন্টের বদলে [ইনলাইন স্ক্রিপ্ট মেটাডেটা][PEP723], [dev কন্টেইনার][dev containers] বা [docker][docker] ব্যবহারের প্রবণতাও বাড়ছে।
বিভিন্ন কৌশল চেষ্টা করে আপনার ডেভেলপমেন্ট স্টাইল ও প্রজেক্টের প্রয়োজন অনুযায়ী একটি বেছে নেওয়া জরুরি।
ধরে নেবেন না যে এখানকার কৌশলগুলো সবার জন্যই খাপ খায়, বা এগুলোই আপনার একমাত্র বিকল্প।
এখানে আলোচনা করা হয়নি এমন টুলের আরও সাধারণ বিবরণের জন্য [Bas Nijholt-এর এই ব্লগ পোস্টটি][bas nihholt] দেখুন আর কৌতূহলী থাকুন।


এখানে আমরা তিনটি প্রধান *ভার্চুয়াল এনভায়রনমেন্ট* টুল নিয়ে আলোচনা করব: Python স্ট্যান্ডার্ড লাইব্রেরির [`venv`][venv], থার্ড-পার্টি [`conda env`][condaenv] (যা [`conda`][conda] প্যাকেজ ম্যানেজার ও (_সাধারণত_) Anaconda Python ডিস্ট্রিবিউশন ব্যবহার করে), এবং থার্ড-পার্টি `pip` + `venv`-এর বিকল্প [`uv`][uv]।
তিনটিই ব্যবহার করা ও/বা ইনস্টল করা বেশ সহজ।

এছাড়া [`PyEnv`][pyenv], [`Poetry`][poetry] ও [virtualenvwrapper][virtualenvwrapper] হলো এমন টুল, যা একই মেশিনে Python-এর একাধিক সংস্করণ ও একাধিক Python এনভায়রনমেন্ট ম্যানেজ করতে সাহায্য করে।

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>`venv` দিয়ে একটি ভার্চুয়াল এনভায়রনমেন্ট তৈরি করা

`venv` ব্যবহার করে একটি ভার্চুয়াল এনভায়রনমেন্ট তৈরি করতে, যে ডিরেক্টরিতে আপনার এনভায়রনমেন্টগুলো রাখতে চান সেখানে `cd` করুন।
এটি আপনার প্রজেক্টের কোড থেকে **আলাদা** একটি ডিরেক্টরি হওয়া উচিত, এবং এমন একটি ডিরেক্টরি যা আপনি সোর্স কন্ট্রোলে **চেক-ইন করবেন না**।
এরপর, যে ফোল্ডারে এই নির্দিষ্ট **এনভায়রনমেন্টটি** রাখতে চান তার নাম দিয়ে `venv` কমান্ডটি রান করুন।
সাধারণ রীতি হলো ওই ফোল্ডারটির নাম `<project-name-here>_venv` রাখা:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
ভার্চুয়াল এনভায়রনমেন্টটি অ্যাক্টিভেট করতে নিচের কমান্ডটি রান করুন:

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

ভার্চুয়াল এনভায়রনমেন্টটি অ্যাক্টিভেট করতে নিচের কমান্ডটি রান করুন:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

একটি `venv` অ্যাক্টিভেট হয়ে গেলে আপনি এনভায়রনমেন্টের "ভেতরে" প্যাকেজ ইনস্টল করার জন্য `pip` কমান্ড রান করতে পারেন।
ইনস্টল করা প্যাকেজগুলো `venv`-এর Python সংস্করণের সাথে যুক্ত হবে এবং `{name_of_virtual_env}/lib`-এর ভেতরে থাকবে।

একটি ভার্চুয়াল এনভায়রনমেন্ট _ডিঅ্যাক্টিভেট_ করা যায় `activate`-এর মতো একই ডিরেক্টরিতে থাকা `deactivate` স্ক্রিপ্টটি কল করে।

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>`conda` ব্যবহার করে একটি ভার্চুয়াল এনভায়রনমেন্ট তৈরি করা

*সর্বশেষ `conda` সংস্করণটি [miniconda][miniconda] দিয়ে ইনস্টল করা যায়।*
এই [`conda` চিটশিটটি][conda-cheatsheet] খুবই সহায়ক, যেমনটি [`conda` ডকুমেন্টেশনও][conda-docs]।

মূলত "সায়েন্টিফিক Python"-এর জনপ্রিয় [`Anaconda distribution`][anaconda]-এর জন্য একটি Python প্যাকেজ ম্যানেজার হিসেবে তৈরি করা হয়েছিল `conda`, পরে এটিকে আরও সাধারণ ও বিস্তৃত করা হয়।
Conda এনভায়রনমেন্টগুলো `venv`-এর মতোই, তবে মূল পার্থক্য হলো conda Python ছাড়াও আরও অনেক প্রোগ্রামিং ভাষার জন্য ভার্চুয়াল এনভায়রনমেন্ট তৈরি করতে ও প্যাকেজ ইনস্টল করতে পারে।

Conda যে ভাষাগুলো সাপোর্ট করে তার মধ্যে আছে `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` এবং আরও অনেক।
conda বনাম venv কমান্ডের তুলনার জন্য conda-র [কমান্ড রেফারেন্স][conda command ref] দেখুন।

<br>

#### MacOS/Linux

একটি `conda` এনভায়রনমেন্ট তৈরি করতে নিচেরটি টাইপ করুন, যেখানে `{name of environment}`-এর জায়গায় আপনার পছন্দের নাম এবং `python={version}`-এর জায়গায় Python-এর কাঙ্ক্ষিত সংস্করণ বসান।
এর পরে আপনি এনভায়রনমেন্টের ভেতরে ইনস্টল করতে চাওয়া যেকোনো অতিরিক্ত প্যাকেজ যোগ করতে পারেন:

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

Windows-এ `conda` এনভায়রনমেন্ট তৈরি করতে Linux/MacOS-এর মতোই সাধারণ কমান্ডগুলো ব্যবহার করা হয়।
তবে, পাথে `conda` যোগ করার চেয়ে Anaconda-র `cmd` বা `powershell` প্রম্পট ব্যবহার করা ভালো:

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

প্রজেক্টে কাজ করার জন্য `uv`-এর ডকুমেন্টেশন: [uv দিয়ে প্রজেক্টে কাজ করা][uv-working-on-projects]

`uv` হলো [Astral][astral]-এর তৈরি Python প্যাকেজ ও প্রজেক্ট ম্যানেজমেন্ট টুল, যা [Rust][rust programming language]-এ লেখা।
এটি `pip`, `venv`, `poetry` এবং Python-এর অন্যান্য প্যাকেজিং/ডিপেন্ডেন্সি ম্যানেজমেন্ট টুলের বিকল্প হিসেবে তৈরি করা হয়েছে।
`Conda` বা `Mamba`-র মতো নয়, `uv` শুধু Python-এর জন্যই বিশেষভাবে তৈরি।
 তবে `uv` Fortran-এর মতো অন্য ভাষায় লেখা Python এক্সটেনশন মডিউল বিল্ড করাও সাপোর্ট করে।
Astral জনপ্রিয় [Ruff][ruff] লিন্টার এবং Python টাইপ হিন্টের জন্য স্ট্যাটিক টাইপ চেকার [TY][ty]-এরও ডেভেলপার, দুটিই Rust-এ লেখা।


এখানে বিস্তারিত না গিয়ে বলি, ইনস্টলেশন ও সেটআপের জন্য [UV ডকুমেন্টেশন][uv documentation]-ই আপনার সেরা সূত্র।

### <a name="virtual-environment-wrapper">ভার্চুয়াল এনভায়রনমেন্ট র‍্যাপার

ডকুমেন্ট ও পটভূমি: [virtualenvwrapper][virtualenvwrapper]।

`virtualenvwrapper` প্যাকেজটি `venv`-এর উপর কাজ করে আপনার সব ভার্চুয়াল এনভায়রনমেন্ট এক জায়গায় ম্যানেজ করে।
 আপনি `lsvirtualenv` (_এনভায়রনমেন্টের তালিকা দেখতে_) ও `mkvirtualenv` (_এনভায়রনমেন্ট তৈরি করতে_) এর মতো লিনাক্স-সদৃশ কমান্ড দিয়ে এনভায়রনমেন্ট তৈরি, কপি, মুছে ফেলা ও একটির থেকে অন্যটিতে যাওয়া করতে পারেন।
  এটি এক্সটেনশন ব্যবহার করে আরও ম্যানেজমেন্ট টুল যোগ করার সুযোগও দেয়।
  এমনকি [এই টিউটোরিয়ালটি][venv wrapper tutorial] ব্যবহার করে আপনি টুলটির জন্য নিজের এক্সটেনশনও বানাতে পারেন।

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` হলো জনপ্রিয় `rbenv`/`ruby-build` টুলের Python-এর জন্য পরিবর্তিত একটি ফর্ক।
এটি মূলত কিছু স্ক্রিপ্ট ও শিমের সংগ্রহ, যা দিয়ে Python-এর সংস্করণ গ্লোবাল ও ব্যবহারকারীভিত্তিকভাবে সেট করা যায়।
একটিমাত্র কাজ ভালোভাবে করা, লক্ষ্যভিত্তিক ও অনাড়ম্বর টুলের ইউনিক্স ঐতিহ্য মেনে চলার চেষ্টা করে এটি।

`pyenv` ও `pyenv`-এর ডকুমেন্টেশন [GitHub][pyenv on github]-এ পাওয়া যায়।


<br><br>


## <a name="editors-and-ides"></a>এডিটর ও IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual studio code (VS Code)][vscode] হলো Microsoft-এর তৈরি একটি ফ্রি কোড এডিটর।
এতে [ভার্চুয়াল/conda এনভায়রনমেন্ট][virtual environments in vscode] এবং [`docker`][docker in vscode] (_[docker প্লাগ-ইন][vs code docker plugin]-এর মাধ্যমে_) দুটিরই দুর্দান্ত সাপোর্ট আছে, এবং [টেস্টিং][python testing in vscode], [লিন্টিং][linting python in vscode], [ফরম্যাটিং][formatting python in vscode] ও [ওয়েব ডেভেলপমেন্টের][python web dev in vscode] জন্য অনেক রকম প্লাগ-ইন দিয়ে এটি বাড়ানো যায়।

#### <a name="python-for-vs-code"></a>Python for VS Code

_Extension-id: ms-python.python_

![VS Code-এ Python এক্সটেনশনের হেডার](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Microsoft-এর Python এক্সটেনশন হলো VS Code-এর জন্য Microsoft-এর অফিসিয়াল Python এক্সটেনশন, এবং ইনস্টল করার জন্য অত্যন্ত প্রস্তাবিত।
এতে এনভায়রনমেন্ট ম্যানেজমেন্ট, টেস্ট ম্যানেজমেন্ট, লিন্টিং ও ডিবাগিংসহ বিস্তৃত ফিচার রয়েছে।
[সর্বশেষ রিলিজ][vs code python latest release] অনুযায়ী, MS Python এক্সটেনশন ইনস্টল করলে [pylance][vs code pylance] (_Python কোড লিন্ট ও ভ্যালিডেট করার একটি জনপ্রিয় প্যাকেজ_), [Python Debugger][python-debugger] এবং [Python Environments][python-environments]-ও ডাউনলোড হয়ে যাবে।
(Jupyter Notebook নিয়ে কাজ করতে হলে [Jupyter][vs code jupyter] এক্সটেনশনটিও ইনস্টল করতে হবে।)

- একটি সেটআপ টিউটোরিয়াল [এখানে][python extension setup tutorial] পাওয়া যায়, আর [সেটিংস রেফারেন্সটি][vs code python settings reference] খুবই সহায়ক।
- Python সংস্করণ সেটআপ ও ভার্চুয়াল এনভায়রনমেন্ট নিয়ে কাজ করার তথ্য [এখানে][virtual environments in vscode] পাওয়া যাবে।
- VS Code-এ unittest ও pytest সেটআপ ও ব্যবহারের তথ্য [এখানে][python testing in vscode] পাওয়া যাবে।

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] হলো [JetBrains][jetbrains]-এর তৈরি একটি `IDE` (_ইন্টিগ্রেটেড ডেভেলপমেন্ট এনভায়রনমেন্ট_)।
 এটি Python-এর জন্যই বিশেষভাবে তৈরি এবং পেশাদারদের মধ্যে জনপ্রিয়।
 VS Code-এর মতোই এটি বিভিন্ন পেইড ও ফ্রি প্লাগ-ইন, থিম ও ফরম্যাটার দিয়ে বাড়ানো যায়।
 পেইড সংস্করণটি [Django ডেভেলপমেন্ট][pycharm django dev], [Docker ডেভেলপমেন্ট][pycharm docker] এবং [ডেটাবেস ইন্টিগ্রেশন][pycharm database tools]-ও সাপোর্ট করে।

- Python সংস্করণ সেটআপের তথ্য [Python ইন্টারপ্রেটার কনফিগার করা][pycharm interpreter config] ও [ভার্চুয়াল এনভায়রনমেন্ট কনফিগার করা][pycharm config venv]-তে পাওয়া যাবে।

#### Pycharm ও Pytest

  - pycharm-এর সাথে pytest সেটআপের ধাপগুলো [এখানে][pycharm pytest docs] পাওয়া যাবে।
  - Pycharm ডিফল্টভাবে `unittest` ব্যবহার করে, তাই আপনার pycharm-এর সাথে ব্যবহৃত এনভায়রনমেন্টে অবশ্যই `pytest` ইনস্টল থাকতে হবে (_উপরের ইন্টারপ্রেটার ও এনভায়রনমেন্টের ডকুমেন্টগুলো দেখুন_), এবং তারপর pycharm-কে সেটির দিকে পয়েন্ট করাতে হবে।
  - GUI থেকে সরাসরি [টেস্ট রান করা][pycharm gui running tests] সত্যিই সহজ, তবে আপনার পছন্দমতো সেটআপ করার জন্য পেছনে থাকা [pytest প্যারামিটারগুলো][extra-arguments-pytest] ভালোভাবে দেখতে ভুলবেন না।
  - pycharm-এ টেস্ট রান ও ডিবাগিংয়ের সাধারণ ডকুমেন্টেশন [এখানে][pycharm run tests] পাওয়া যাবে।
  - অতিরিক্ত ডিবাগিং টুল ও নির্দেশনা [এখানে][pycharm debugging tools] পাওয়া যাবে।
    -  **সতর্কতা**: `pytest`-এর `coverage` প্লাগ-ইন pycharm-এর ডিবাগার নষ্ট করে দেবে।
       আরও তথ্যের জন্য [run/debug configuration: pytest][pycharm debug configuration] দেখুন।

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] হলো বিজ্ঞানী সম্প্রদায়ের জন্য তৈরি একটি ক্রস-প্ল্যাটফর্ম, ফ্রি ও ওপেন সোর্স Python IDE।
এটি সাধারণত Python-এর Anaconda ডিস্ট্রিবিউশনের সাথে থাকে, তবে [আলাদাভাবেও ইনস্টল করা যায়][spyder standalone installers] এবং Python-এর যেকোনো সংস্করণের সাথে ব্যবহার করা যায়।
সর্বোচ্চ নমনীয়তা এবং কোনো প্যাকেজ সংঘর্ষ না থাকা নিশ্চিত করতে আমরা স্ট্যান্ডঅ্যালোন ইনস্টলেশনের পরামর্শ দিই।

Spyder `venv` ও `conda` এনভায়রনমেন্ট সম্পূর্ণভাবে সাপোর্ট করে।
এতে একটি ইন্টিগ্রেটেড [IPython][ipython] ইন্টারঅ্যাকটিভ টার্মিনাল, একটি ইন্টারঅ্যাকটিভ ডিবাগার এবং এডিটরের ভেতরে গ্রাফ আঁকা ও ডেটা এক্সপ্লোর করার সমৃদ্ধ সাপোর্ট আছে।
[Jupyter Notebook][spyder notebook plugin] ও [টেস্টিং টুলের][spyder unittest plugin] সাথে ইন্টিগ্রেশন কমিউনিটির তৈরি প্লাগ-ইনের মাধ্যমে দেওয়া হয়।
Spyder API ব্যবহার করে আপনি [নিজের প্লাগ-ইনও][writing spyder plugins] লিখতে পারেন।


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">ইনস্টলেশন গাইড</a></summary>

  - [স্ট্যান্ডঅ্যালোন ইনস্টলার][spyder standalone installers]
  - [বিকল্প ইনস্টলেশন পদ্ধতি][spyder alternate installation]
  - [Spyder আপগ্রেড নিয়ে নোট][spyder updating install]
  - Spyder [ট্রাবলশুটিং গাইড][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">কুইকস্টার্ট গাইড</a></summary>

  - [প্রথম ধাপের ভিডিও][spyder first steps]
  - [Anaconda দিয়ে রান করা][spyder with Anaconda]
  - [শুধু Spyder-এর জন্য একটি conda এনভায়রনমেন্ট তৈরি করা][spyder conda env]

  </details>

- Spyder [সচরাচর জিজ্ঞাসিত প্রশ্ন][spyder faq]
- Spyder-এ Python-এর [সংস্করণ/ভার্চুয়াল এনভায়রনমেন্ট][spyder environments] সেট করা
- [spyder unittest plugin][spyder unittest plugin]-এর মাধ্যমে `unittest` ও `pytest` টেস্ট চালানোর জন্য Spyder সেটআপ করা
- অতিরিক্ত [spyder প্লাগ-ইন][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] হলো Lisp-এ লেখা একটি ফ্রি, ওপেন সোর্স ও অত্যন্ত কাস্টমাইজযোগ্য টেক্সট এডিটর।
Real Python-এ একটি দুর্দান্ত [ইনস্টলেশন ও সেটআপ গাইড][emacs setup at real python] পাওয়া যায়।

- [Emacs Wiki][emacs wiki python programming]-তেও Emacs দিয়ে Python প্রোগ্রামিংয়ের একটি ভালো গাইড আছে।
- [Full Stack Python][emacs at fullstack python]-ও Emacs শুরু করার জন্য কিছু ভালো তথ্য ও লিঙ্ক সংকলন করেছে।

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] হলো ইউনিক্সের স্ট্যান্ডার্ড `vi` টেক্সট এডিটরের একটি ফ্রি ও "উন্নত" সংস্করণ।
এটি বিভিন্ন ধরনের অপারেটিং সিস্টেম ও Linux/Unix ফ্লেভারে পাওয়া যায়।
Real Python-এ একটি দুর্দান্ত [ইনস্টলেশন ও সেটআপ গাইড][vim setup at real python] পাওয়া যায়, আর কাজের চিটশিট পাওয়া যায় [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] ও [rtorr][rtorr vim cheat sheet]-এ।


`vim`-এ Python কোড এডিট করা আপনার জন্য নয় বলে মনে হলেও, কিছু মৌলিক কমান্ডের সাথে পরিচিত হওয়ার পরামর্শ দেওয়া হয়।
Linux ও Unix ডিস্ট্রিবিউশনে `vim` বা `vi` প্রায়ই একটি "বেস" বা "ডিফল্ট" টেক্সট এডিটর, এবং ওই সিস্টেমগুলোতে `git` কমিট মেসেজের (_এবং আরও অনেক কিছুর_) ডিফল্ট এডিটর।
সম্ভাবনা আছে আপনি একদিন শুধু `vi` সম্বলিত কোনো *nix সিস্টেমে একটি কনফিগারেশন ফাইল এডিট করার প্রয়োজন পড়বেন, তাই [vim থেকে বেরোতে জানা][how do I quit vim] (_অন্তত_) ভালো আত্মরক্ষা।

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[github রেপো][spacemacs github repo]_) হলো Emacs-এর একটি ফ্রি, কমিউনিটি-চালিত ডিস্ট্রিবিউশন, যা Emacs ও Vim দুটিরই কার্যকারিতা একত্রিত করে।

- অফিসিয়াল ডকুমেন্টেশন [এখানে][spacemacs official docs] পাওয়া যায়।
- opensource-এর [এই গাইডে][opensource spacemacs guide] ইনস্টলেশন ও কনফিগারেশনের বিকল্পগুলোর সংক্ষিপ্ত বিবরণ আছে।
- spacemacs-এর [python layer][spacemacs python layer] টেস্টিং, লিন্টিং, এনভায়রনমেন্ট ম্যানেজমেন্ট ও কোড ফরম্যাটিংয়ের কার্যকারিতা যোগ করে।

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime text][sublime text 4] হলো কোডিংয়ের জন্য *Sublime HQ Pty Ltd*-এর তৈরি একটি পেইড টেক্সট এডিটর।
এটি [VS Code](#visual-studio-code)-এর মতোই, কাস্টমাইজেশনের জন্য অনেক [প্যাকেজ ও প্লাগ-ইন][sublime package control] আছে।
Python ব্যবহার করে আপনি এডিটরটির জন্য [নিজের প্লাগ-ইনও][sublime plugin development] বানাতে পারেন।

- Sublime [কেনা ও ইনস্টল করা][sublime purchasing and installing]।
- Sublime [ডকুমেন্টেশন][sublime official docs] ও [সাপোর্ট ডকুমেন্টেশন][sublime support docs]।
- Sublime [কমিউনিটি ডকুমেন্টেশন][sublime community docs]।
- Full Stack Python-এ [Sublime Text][sublime at fullstack python] নিয়ে একটি দুর্দান্ত গাইড আছে, যেখানে টিউটোরিয়ালের অনেক লিঙ্ক রয়েছে।
- Real Python-ও [Sublime Text 3 সেটআপ][sublime text at real python] করার একটি দুর্দান্ত গাইড দেয়।
- Chromium প্রজেক্টেরও [সেটআপ ও ব্যবহারের][sublime chromium setup] নির্দেশনা আছে।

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