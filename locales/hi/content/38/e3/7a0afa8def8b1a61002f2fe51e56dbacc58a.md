# टूल


~~~~exercism/note

यह हमारे समुदाय में लोकप्रिय टूल का एक संग्रह है।
इसका उद्देश्य न तो किसी को कुछ करने का निर्देश देना है, न ही सब कुछ बताना।
हमारा मानना है कि ये टूल अपना काम अच्छी तरह करते हैं, लेकिन निश्चित रूप से ऐसे और भी टूल हैं जो अच्छे हैं।
अगर आपके पास किसी एडिटर, IDE, टूल या प्लगइन की सिफारिश है, तो हम चाहेंगे कि आप उसे इस दस्तावेज़ में जोड़ें।
आप हमारे [फोरम][forum] में एक थ्रेड खोलकर बदलाव सुझा सकते हैं।

[forum]: https://forum.exercism.org

~~~~

---

- [एनवायरनमेंट](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [वर्चुअल एनवायरनमेंट रैपर](#virtual-environment-wrapper)
- [एडिटर और IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [VS Code के लिए Python](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime Text](#sublime-text)

---


शुरू करने से पहले यह सुनिश्चित कर लीजिए कि आपके पास Python का कोई नया संस्करण इंस्टॉल है।
Exercism का वेब प्लेटफॉर्म इस समय `Python 3.11 - 3.15.2` (_अभ्यास और टेस्ट_) और `Python 3.15.2` (_टूलिंग_) का समर्थन करता है।
हमारा ऑनलाइन टेस्ट रनर इस समय `pytest 9.2.0` का उपयोग करता है।
हमारा ऑनलाइन एनालाइज़र `pylint 4.1.5` का उपयोग करता है।
`Python`, `pytest` या `pylint` के अलग-अलग संस्करण लोकली इस्तेमाल करने पर आपको वेबसाइट से अलग परिणाम मिल सकते हैं।
अधिक जानकारी के लिए [Python को लोकली इंस्टॉल करना][Installing Python locally] देखिए।

<br>

## <a name="virtual-environments"></a>वर्चुअल एनवायरनमेंट

Python के वर्चुअल एनवायरनमेंट रनटाइम और पैकेज के लिए हल्का आइसोलेशन देते हैं।
ये आपके प्रोजेक्ट व्यवस्थित करने में मदद करते हैं, क्योंकि आप जो Python पैकेज इंस्टॉल करते हैं, वे किसी एक खास एनवायरनमेंट डायरेक्टरी के अंदर एक साथ रखे रहते हैं।
अलग-अलग एनवायरनमेंट में Python रनटाइम के अलग-अलग संस्करण, साथ में प्रोजेक्ट या लाइब्रेरी की निर्भरताएँ भी रखी जा सकती हैं।
इससे ऐसे बग और असंगतताओं से बचने में मदद मिलती है जो किसी एक प्रोजेक्ट के लिए लाइब्रेरी अपग्रेड करने पर पैदा होती हैं और किसी दूसरे प्रोजेक्ट की निर्भरता को "तोड़" देती हैं।

आज बहुत से *वर्चुअल एनवायरनमेंट* और *वर्चुअल एनवायरनमेंट जैसे* टूल इस्तेमाल में हैं, और वर्चुअल एनवायरनमेंट की जगह [इनलाइन स्क्रिप्ट मेटाडेटा][PEP723], [डेव कंटेनर][dev containers] या [docker][docker] इस्तेमाल करने का चलन बढ़ रहा है।
यह ज़रूरी है कि आप अलग-अलग तरीके आज़माकर देखें और ऐसा तरीका चुनें जो आपकी डेवलपमेंट शैली और प्रोजेक्ट की ज़रूरतों के अनुकूल हो।
यह न मान लीजिए कि यहाँ बताए गए तरीके हर जगह लागू होते हैं, या यही आपके पास एकमात्र विकल्प हैं।
यहाँ न बताए गए टूल की अधिक सामान्य जानकारी के लिए [Bas Nijholt की यह ब्लॉग पोस्ट][bas nihholt] देखिए और जिज्ञासु बने रहिए।


यहाँ हम तीन मुख्य *वर्चुअल एनवायरनमेंट* टूल पर चर्चा करेंगे: Python की स्टैंडर्ड लाइब्रेरी [`venv`][venv], तीसरे पक्ष का [`conda env`][condaenv], जो [`conda`][conda] पैकेज मैनेजर और (_आमतौर पर_) Anaconda Python डिस्ट्रिब्यूशन का उपयोग करता है, और तीसरे पक्ष का `pip` + `venv` का विकल्प [`uv`][uv]।
तीनों को इस्तेमाल करना और/या इंस्टॉल करना काफी सीधा है।

इसके अलावा, [`PyEnv`][pyenv], [`Poetry`][poetry] और [virtualenvwrapper][virtualenvwrapper] ऐसे टूल हैं जो एक ही मशीन पर Python के कई संस्करण और कई Python एनवायरनमेंट मैनेज करने में मदद कर सकते हैं।

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>`venv` से वर्चुअल एनवायरनमेंट बनाना

`venv` से वर्चुअल एनवायरनमेंट बनाने के लिए उस डायरेक्टरी में `cd` कीजिए जहाँ आप अपने एनवायरनमेंट रखना चाहते हैं।
यह डायरेक्टरी आपके प्रोजेक्ट के कोड से **अलग** होनी चाहिए, और ऐसी होनी चाहिए जिसे आप सोर्स कंट्रोल में **नहीं** डालेंगे।
इसके बाद `venv` कमांड उस फोल्डर के नाम के साथ चलाइए जहाँ आप यह खास **एनवायरनमेंट** रखना चाहते हैं।
आम तौर पर उस फोल्डर का नाम `<project-name-here>_venv` रखा जाता है:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
वर्चुअल एनवायरनमेंट सक्रिय करने के लिए यह कमांड चलाइए:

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

वर्चुअल एनवायरनमेंट सक्रिय करने के लिए यह कमांड चलाइए:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

एक बार कोई `venv` सक्रिय हो जाने पर, आप एनवायरनमेंट के "अंदर" पैकेज इंस्टॉल करने के लिए `pip` कमांड चला सकते हैं।
इंस्टॉल किए गए पैकेज `venv` के Python संस्करण से जुड़े होंगे और `{name_of_virtual_env}/lib` के अंदर रखे जाएँगे।

किसी वर्चुअल एनवायरनमेंट को _निष्क्रिय_ करने के लिए `deactivate` स्क्रिप्ट को कॉल करना होता है, जो `activate` वाली ही डायरेक्टरी में रहती है।

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>`conda` का उपयोग करके वर्चुअल एनवायरनमेंट बनाना

*`conda` का नवीनतम संस्करण [miniconda][miniconda] से इंस्टॉल किया जा सकता है।*
यह [`conda` चीटशीट][conda-cheatsheet] बहुत उपयोगी है, और [`conda` के दस्तावेज़][conda-docs] भी।

शुरू में `conda` को "वैज्ञानिक Python" वाले लोकप्रिय [`Anaconda distribution`][anaconda] के लिए Python पैकेज मैनेजर के रूप में बनाया गया था, बाद में इसे सामान्य और विस्तृत किया गया।
conda एनवायरनमेंट `venv` जैसे ही होते हैं, पर मुख्य अंतर यह है कि conda, Python के अलावा कई और प्रोग्रामिंग भाषाओं के लिए भी वर्चुअल एनवायरनमेंट बना सकता है और पैकेज इंस्टॉल कर सकता है।

conda द्वारा समर्थित भाषाओं में `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` और बहुत कुछ शामिल हैं।
conda और venv कमांड की तुलना के लिए conda का [कमांड संदर्भ][conda command ref] देखिए।

<br>

#### MacOS/Linux

`conda` एनवायरनमेंट बनाने के लिए नीचे दिया गया कमांड टाइप कीजिए, जिसमें `{name of environment}` की जगह अपनी चुनी हुई एनवायरनमेंट का नाम और `python={version}` की जगह Python का अपना मनचाहा संस्करण डालिए।
इसके बाद आप जो भी अतिरिक्त पैकेज एनवायरनमेंट के अंदर इंस्टॉल करना चाहें, उनके नाम लिख सकते हैं:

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

Windows पर `conda` एनवायरनमेंट बनाने में Linux/MacOS जैसे ही सामान्य कमांड काम करते हैं।
हालाँकि, `conda` को अपने path में जोड़ने के बजाय Anaconda के `cmd` या `powershell` प्रॉम्प्ट इस्तेमाल करना बेहतर है:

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

`uv` के प्रोजेक्ट पर काम करने का दस्तावेज़ यहाँ है: [uv के साथ प्रोजेक्ट पर काम करना][uv-working-on-projects]

`uv` [Astral][astral] का बनाया हुआ एक Python पैकेज + प्रोजेक्ट मैनेजमेंट टूल है, जो [Rust][rust programming language] में लिखा गया है।
इसे `pip`, `venv`, `poetry` और Python के अन्य पैकेजिंग/निर्भरता प्रबंधन टूल की जगह लेने के लिए बनाया गया था।
`Conda` या `Mamba` के विपरीत, `uv` सिर्फ Python के लिए खास तौर पर बनाया गया है।
हालाँकि, `uv` दूसरी भाषाओं, जैसे Fortran, में लिखे गए Python एक्सटेंशन मॉड्यूल बनाने का समर्थन करता है।
Astral लोकप्रिय [Ruff][ruff] लिंटर और [TY][ty] का भी डेवलपर है, जो Python टाइप हिंट के लिए एक स्टैटिक टाइप चेकर है। दोनों Rust में लिखे गए हैं।


यहाँ विस्तार में जाने के बजाय, इंस्टॉलेशन और सेटअप के लिए [UV का दस्तावेज़][uv documentation] आपका सबसे अच्छा स्रोत है।

### <a name="virtual-environment-wrapper">वर्चुअल एनवायरनमेंट रैपर

दस्तावेज़ और पृष्ठभूमि: [virtualenvwrapper][virtualenvwrapper]।

`virtualenvwrapper` पैकेज `venv` के ऊपर काम करता है और आपके सारे वर्चुअल एनवायरनमेंट एक ही जगह मैनेज करता है।
आप `lsvirtualenv` (_एनवायरनमेंट की सूची देखने के लिए_) और `mkvirtualenv` (_एनवायरनमेंट बनाने के लिए_) जैसे linux जैसे कमांड से एनवायरनमेंट बना, कॉपी, डिलीट और बदल सकते हैं।
यह एक्सटेंशन की मदद से और भी मैनेजमेंट टूल जोड़ने की सुविधा देता है।
आप [यह ट्यूटोरियल][venv wrapper tutorial] देखकर इस टूल के लिए अपने खुद के एक्सटेंशन भी बना सकते हैं।

<br>

### <a name="pyenv"></a>PyEnv

`pyenv` लोकप्रिय `rbenv`/`ruby-build` टूल का Python के लिए बनाया गया फोर्क है।
यह मूल रूप से स्क्रिप्ट और शिम का एक ऐसा समूह है जिससे आप Python के संस्करण पूरे सिस्टम के लिए और हर उपयोगकर्ता के लिए अलग-अलग सेट कर सकते हैं।
यह Unix की उस परंपरा का पालन करने की कोशिश करता है, जिसमें एक टूल सिर्फ एक काम करता है और वह भी अच्छी तरह, बिना किसी दखल के।

`pyenv` और इसके दस्तावेज़ [GitHub][pyenv on github] पर मिल सकते हैं।


<br><br>


## <a name="editors-and-ides"></a>एडिटर और IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code (VS Code)][vscode] Microsoft का बनाया हुआ एक मुफ्त कोड एडिटर है।
इसमें [वर्चुअल/conda एनवायरनमेंट][virtual environments in vscode] के साथ-साथ [`docker`][docker in vscode] (_[docker प्लग-इन][vs code docker plugin] के ज़रिए_) का भी बढ़िया समर्थन है, और इसे [टेस्टिंग][python testing in vscode], [लिंटिंग][linting python in vscode], [फॉर्मेटिंग][formatting python in vscode] और [वेब डेवलपमेंट][python web dev in vscode] के लिए कई अलग-अलग प्लगइन से बढ़ाया जा सकता है।

#### <a name="python-for-vs-code"></a>VS Code के लिए Python

_Extension-id: ms-python.python_

![VS Code पर Python एक्सटेंशन हेडर](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Microsoft का Python एक्सटेंशन VS Code के लिए Microsoft का आधिकारिक Python एक्सटेंशन है, और इसे इंस्टॉल करने की सलाह ज़रूर दी जाती है।
इसमें एनवायरनमेंट मैनेजमेंट, टेस्ट मैनेजमेंट, लिंटिंग और डीबगिंग सहित कई फीचर हैं।
[नवीनतम रिलीज़][vs code python latest release] के अनुसार, MS Python एक्सटेंशन इंस्टॉल करने पर [pylance][vs code pylance] (_Python कोड की लिंटिंग और जाँच के लिए एक लोकप्रिय पैकेज_), [Python Debugger][python-debugger] और [Python Environments][python-environments] भी डाउनलोड हो जाते हैं।
(Jupyter Notebooks के साथ काम करने के लिए [Jupyter][vs code jupyter] एक्सटेंशन भी इंस्टॉल करना होगा।)

- सेटअप के लिए [यहाँ ट्यूटोरियल][python extension setup tutorial] उपलब्ध है, और [सेटिंग्स संदर्भ][vs code python settings reference] बहुत उपयोगी है।
- Python संस्करण सेट करने या वर्चुअल एनवायरनमेंट के साथ काम करने की जानकारी [यहाँ][virtual environments in vscode] मिल सकती है।
- VS Code में unittest और pytest सेट करने और उनके साथ काम करने की जानकारी [यहाँ][python testing in vscode] मिल सकती है।

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download] [JetBrains][jetbrains] का बनाया हुआ एक `IDE` (_इंटीग्रेटेड डेवलपमेंट एनवायरनमेंट_) है।
यह खास तौर पर Python के लिए बनाया गया है और पेशेवरों में लोकप्रिय है।
VS Code की तरह, इसे भी कई मुफ्त और पेड प्लगइन, थीम और फॉर्मेटर से बढ़ाया जा सकता है।
पेड संस्करण [Django डेवलपमेंट][pycharm django dev], [Docker डेवलपमेंट][pycharm docker] और [डेटाबेस इंटीग्रेशन][pycharm database tools] का भी समर्थन करता है।

- Python संस्करण सेट करने की जानकारी [Python इंटरप्रेटर कॉन्फिगर करना][pycharm interpreter config] और [वर्चुअल एनवायरनमेंट कॉन्फिगर करना][pycharm config venv] में मिल सकती है।

#### Pycharm और Pytest

  - pycharm के साथ pytest सेट करने के चरण [यहाँ][pycharm pytest docs] मिल सकते हैं।
  - pycharm डिफॉल्ट रूप से `unittest` इस्तेमाल करता है, इसलिए जिस एनवायरनमेंट के साथ आप pycharm चला रहे हैं उसमें `pytest` इंस्टॉल होना चाहिए (_ऊपर दिए गए इंटरप्रेटर और एनवायरनमेंट के दस्तावेज़ देखिए_), और फिर pycharm को उसी की ओर इंगित करना पड़ता है।
  - [टेस्ट चलाना][pycharm gui running tests] सीधे GUI से काफी आसान है, लेकिन उसके पीछे के [pytest पैरामीटर][extra-arguments-pytest] को अच्छे से देखना न भूलें, ताकि यह आपकी पसंद के मुताबिक सेट हो जाए।
  - pycharm में टेस्ट चलाने और डीबग करने का सामान्य दस्तावेज़ [यहाँ][pycharm run tests] मिल सकता है।
  - डीबगिंग के अतिरिक्त टूल और मार्गदर्शन [यहाँ][pycharm debugging tools] मिल सकते हैं।
    -  **चेतावनी**: `pytest` के लिए `coverage` प्लगइन pycharm के डीबगर को तोड़ देगा।
       अधिक जानकारी के लिए [run/debug configuration: pytest][pycharm debug configuration] देखिए।

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide] एक क्रॉस-प्लेटफॉर्म, मुफ्त और ओपन सोर्स Python IDE है, जो वैज्ञानिक समुदाय के लिए बनाई गई है।
यह आमतौर पर Python के Anaconda डिस्ट्रिब्यूशन के साथ आता है, लेकिन इसे [अकेले भी इंस्टॉल][spyder standalone installers] किया जा सकता है और Python के किसी भी संस्करण के साथ इस्तेमाल किया जा सकता है।
हम स्टैंडअलोन इंस्टॉलेशन की सलाह देते हैं, ताकि अधिकतम लचीलापन मिले और पैकेज में कोई टकराव न हो।

Spyder `venv` और `conda` एनवायरनमेंट का पूरा समर्थन करता है।
इसमें एक इंटीग्रेटेड [IPython][ipython] इंटरैक्टिव टर्मिनल, एक इंटरैक्टिव डीबगर, और एडिटर के भीतर ग्राफ बनाने और डेटा खोजने का भरपूर समर्थन शामिल है।
[Jupyter Notebooks][spyder notebook plugin] और [टेस्टिंग टूल][spyder unittest plugin] के साथ इंटीग्रेशन समुदाय द्वारा बनाए गए प्लगइन के ज़रिए उपलब्ध हैं।
आप Spyder API का उपयोग करके [अपने खुद के प्लगइन][writing spyder plugins] भी लिख सकते हैं।


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">इंस्टॉलेशन गाइड</a></summary>

  - [स्टैंडअलोन इंस्टॉलर][spyder standalone installers]
  - [इंस्टॉलेशन के वैकल्पिक तरीके][spyder alternate installation]
  - [Spyder अपग्रेड करने पर नोट्स][spyder updating install]
  - Spyder [समस्या हल करने की गाइड][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">शुरुआत करने की गाइड</a></summary>

  - [पहले कदम का वीडियो][spyder first steps]
  - [Anaconda के ज़रिए चलाना][spyder with Anaconda]
  - [सिर्फ Spyder के लिए conda env बनाना][spyder conda env]

  </details>

- Spyder [अक्सर पूछे जाने वाले सवाल][spyder faq]
- Spyder में Python के [संस्करण/वर्चुअल एनवायरनमेंट][spyder environments] सेट करना
- `unittest` और `pytest` टेस्ट चलाने के लिए [spyder unittest plugin][spyder unittest plugin] के ज़रिए Spyder सेट करना
- अतिरिक्त [spyder प्लगइन][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs] एक मुफ्त, ओपन सोर्स और बहुत ज़्यादा अनुकूलन योग्य टेक्स्ट एडिटर है, जो Lisp में लिखा गया है।
Real Python पर एक बढ़िया [इंस्टॉलेशन और सेटअप गाइड][emacs setup at real python] उपलब्ध है।

- [Emacs Wiki][emacs wiki python programming] पर भी Emacs के साथ Python प्रोग्रामिंग की अच्छी गाइड है।
- [Full Stack Python][emacs at fullstack python] पर भी Emacs शुरू करने के लिए कुछ अच्छी जानकारी और लिंक मौजूद हैं।

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg] Unix के स्टैंडर्ड `vi` टेक्स्ट एडिटर का मुफ्त और "बेहतर" संस्करण है।
यह कई तरह के ऑपरेटिंग सिस्टम और Linux/Unix वेरिएंट पर उपलब्ध है।
Real Python पर एक बढ़िया [इंस्टॉलेशन और सेटअप गाइड][vim setup at real python] उपलब्ध है, और काम के चीट शीट [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet] और [rtorr][rtorr vim cheat sheet] पर मिल सकते हैं।


भले ही आपको लगे कि `vim` में Python कोड एडिट करना आपके लिए नहीं है, फिर भी कुछ बुनियादी कमांड से परिचित हो जाना अच्छा रहता है।
Linux और Unix डिस्ट्रिब्यूशन में `vim` या `vi` अक्सर "बेस" या "डिफॉल्ट" टेक्स्ट एडिटर होता है, और उन सिस्टम पर `git` कमिट संदेशों (_और दूसरी कई चीज़ों_) के लिए यही डिफॉल्ट एडिटर होता है।
बहुत संभव है कि आप किसी *nix सिस्टम पर फँस जाएँ और आपको सिर्फ `vi` के साथ कोई कॉन्फिगरेशन फाइल एडिट करनी पड़े, इसलिए [vim से बाहर निकलना][how do I quit vim] जानना (_कम से कम_) अच्छी आत्मरक्षा है।

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs] (_[github repo][spacemacs github repo]_) Emacs का एक मुफ्त, समुदाय-संचालित डिस्ट्रिब्यूशन है, जो Emacs और Vim दोनों की कार्यक्षमता को जोड़ता है।

- आधिकारिक दस्तावेज़ [यहाँ][spacemacs official docs] मिल सकते हैं।
- opensource पर यह [गाइड][opensource spacemacs guide] इंस्टॉलेशन और कॉन्फिगरेशन के विकल्पों का संक्षिप्त ब्यौरा देती है।
- spacemacs का [python layer][spacemacs python layer] टेस्टिंग, लिंटिंग, एनवायरनमेंट मैनेजमेंट और कोड फॉर्मेटिंग की सुविधा जोड़ता है।

<br>

### <a name="sublime-text"></a>Sublime Text

[Sublime Text][sublime text 4] कोडिंग के लिए एक पेड टेक्स्ट एडिटर है, जिसे *Sublime HQ Pty Ltd* ने बनाया है।
यह [VS Code](#visual-studio-code) जैसा है, और इसमें अनुकूलन के लिए कई [पैकेज और प्लगइन][sublime package control] उपलब्ध हैं।
आप Python का उपयोग करके एडिटर के लिए [अपने खुद के प्लगइन बना][sublime plugin development] सकते हैं।

- Sublime को [खरीदना और इंस्टॉल करना][sublime purchasing and installing]।
- Sublime का [दस्तावेज़][sublime official docs] और [सहायता दस्तावेज़][sublime support docs]।
- Sublime का [समुदाय दस्तावेज़][sublime community docs]।
- Full Stack Python पर [Sublime Text][sublime at fullstack python] की बढ़िया गाइड है, जिसमें ट्यूटोरियल के कई लिंक हैं।
- Real Python पर भी [Sublime Text 3 सेट करने][sublime text at real python] की बढ़िया गाइड है।
- Chromium प्रोजेक्ट के पास भी [सेटअप और उपयोग][sublime chromium setup] के निर्देश हैं।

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