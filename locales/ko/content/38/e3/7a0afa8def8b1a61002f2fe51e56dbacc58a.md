# 도구


~~~~exercism/note

이 문서는 우리 커뮤니티에서 인기 있는 도구들을 모아 놓은 거예요.
꼭 따라야 하는 규칙이거나 모든 도구를 담으려는 것도 아니에요.
여기 소개한 도구들이 제 역할을 잘 해낸다고 생각하지만, 그 밖에도 분명 좋은 도구가 많아요.
추천하고 싶은 에디터, IDE, 도구, 플러그인이 있다면 이 문서에 자유롭게 추가해 주세요.
우리 [포럼][forum]에 글을 남겨 변경 사항을 제안할 수 있어요.

[forum]: https://forum.exercism.org
~~~~

---

- [환경](#virtual-environments)
  - [Venv](#creating-a-virtual-environment-with-venv)
  - [Conda](#creating-a-virtual-environment-using-conda)
  - [uv](#uv)
  - [가상 환경 래퍼](#virtual-environment-wrapper)
- [에디터와 IDE](#editors-and-ides)
  - [Visual Studio Code](#visual-studio-code)
    - [VS Code용 Python](#python-for-vs-code)
  - [PyCharm](#pycharm)
  - [Spyder IDE](#spyder-ide)
  - [Emacs](#emacs)
  - [Vim](#vim)
  - [SpaceMacs](#spacemacs)
  - [Sublime text](#sublime-text)

---


살펴보기 전에 최신 버전의 Python이 설치되어 있는지 먼저 확인해요.
Exercism 웹 플랫폼은 현재 `Python 3.11 - 3.15.2`(_연습 문제와 테스트_)와 `Python 3.15.2`(_도구_)를 지원해요.
온라인 테스트 러너는 현재 `pytest 9.2.0`을 사용해요.
온라인 분석기는 `pylint 4.1.5`를 사용해요.
로컬에서 다른 버전의 `Python`, `pytest`, `pylint`를 사용하면 웹사이트와 다른 결과가 나올 수 있어요.
더 자세한 내용은 [Python 로컬 설치][Installing Python locally]를 참고해요.

<br>

## <a name="virtual-environments"></a>가상 환경

Python 가상 환경은 가벼운 런타임과 패키지 격리를 제공해요.
설치한 Python 패키지를 특정 환경 디렉터리 안에 함께 묶어 두기 때문에 프로젝트를 정리하는 데 도움이 돼요.
환경마다 서로 다른 버전의 Python 런타임과 프로젝트나 라이브러리 의존성을 함께 담을 수 있어요.
이렇게 하면 한 프로젝트를 위해 라이브러리를 업그레이드했을 때 다른 프로젝트의 의존성이 "깨지는" 것처럼 생기는 버그와 호환성 문제를 피할 수 있어요.

오늘날에는 다양한 *가상 환경* 및 *가상 환경과 유사한* 도구가 쓰이고 있고, 가상 환경 대신 [인라인 스크립트 메타데이터][PEP723], [개발 컨테이너][dev containers], [docker][docker]를 사용하려는 움직임도 커지고 있어요.
여러 전략을 시도해 보고 자신의 개발 스타일과 프로젝트 요구에 맞는 방법을 찾는 것이 중요해요.
여기 소개한 방법이 모든 상황에 들어맞거나 유일한 선택지라고 생각하지 마세요.
여기서 다루지 않은 도구에 대한 더 일반적인 설명은 [Bas Nijholt의 블로그 글][bas nihholt]을 확인해 보고, 계속 호기심을 가져봐요.


여기서 다룰 대표적인 *가상 환경* 도구는 세 가지예요. Python 표준 라이브러리인 [`venv`][venv], [`conda`][conda] 패키지 관리자와 (_보통_) Anaconda Python 배포판을 사용하는 서드파티 [`conda env`][condaenv], 그리고 서드파티 `pip` + `venv` 대체 도구인 [`uv`][uv]예요.
세 가지 모두 사용하거나 설치하기가 꽤 간단해요.

또한 [`PyEnv`][pyenv], [`Poetry`][poetry], [virtualenvwrapper][virtualenvwrapper]는 같은 컴퓨터에서 여러 Python 버전과 여러 Python 환경을 관리하는 데 도움이 되는 도구예요.

<br>

### <a name="creating-a-virtual-environment-with-venv"></a>`venv`로 가상 환경 만들기

`venv`로 가상 환경을 만들려면, 환경을 저장할 디렉터리로 `cd`해요.
이 디렉터리는 프로젝트 코드와 **분리된** 곳이어야 하고, 소스 컨트롤에 **체크인하지 않을** 곳이어야 해요.
다음으로, 이 특정 **환경**을 저장할 폴더 이름과 함께 `venv` 명령을 실행해요.
일반적인 관례는 그 폴더를 `<project-name-here>_venv`라고 부르는 거예요:

####  Windows

```powershell
PS C:\Users\foobar> py -m venv {name_of_virtualenv}
```
가상 환경을 활성화하려면 다음 명령을 실행해요:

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

가상 환경을 활성화하려면 다음 명령을 실행해요:

```bash
$ source {name_of_virtual_env}/bin/activate
(venv) $ _
```

`venv`가 활성화되면 환경 "안에서" 패키지 설치를 위한 `pip` 명령을 실행할 수 있어요.
설치된 패키지는 `venv`의 Python 버전과 연결되고 `{name_of_virtual_env}/lib` 안에 위치해요.

가상 환경을 _비활성화_하려면 `activate`와 같은 디렉터리에 있는 `deactivate` 스크립트를 호출하면 돼요.

<br>

### <a name="creating-a-virtual-environment-using-conda"></a>`conda`를 사용해 가상 환경 만들기

*최신 `conda` 버전은 [miniconda][miniconda]를 통해 설치할 수 있어요.*
이 [`conda` 치트시트][conda-cheatsheet]와 [`conda` 문서][conda-docs]가 아주 유용해요.

원래 "과학용 Python"으로 인기 있는 [`Anaconda distribution`][anaconda]을 위한 Python 패키지 관리자로 만들어졌던 `conda`는 나중에 더 일반화되고 확장됐어요.
conda 환경은 `venv`와 비슷한데, conda는 Python 외에도 여러 프로그래밍 언어를 위한 가상 환경을 만들고 패키지를 설치할 수 있다는 점이 핵심 차이예요.

conda가 지원하는 언어에는 `R`, `JavaScript`, `Ruby`, `Fortran`, `C/C++`, `Scala`, `Java` 등이 있어요.
conda와 venv 명령 비교는 conda [명령 참조][conda command ref]를 참고해요.

<br>

#### MacOS/Linux

`conda` 환경을 만들려면 다음을 입력하되, `{name of environment}`는 원하는 이름으로, `python={version}`은 원하는 Python 버전으로 바꿔요.
그 뒤에는 환경 안에 설치하고 싶은 추가 패키지를 붙일 수 있어요:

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

Windows에서 `conda` 환경을 만드는 것은 Linux/MacOS와 같은 일반 명령을 사용해요.
다만, `conda`를 PATH에 추가하기보다 Anaconda `cmd`나 `powershell` 프롬프트를 사용하는 것을 권장해요:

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

`uv`의 프로젝트 관련 문서는 여기에서 볼 수 있어요: [uv로 프로젝트 작업하기][uv-working-on-projects]

`uv`는 [Rust][rust programming language]로 작성된 [Astral][astral]의 Python 패키지 + 프로젝트 관리 도구예요.
`pip`, `venv`, `poetry` 및 기타 Python 패키징/의존성 관리 도구를 대체하도록 설계됐어요.
`Conda`나 `Mamba`와 달리 `uv`는 Python에만 특화되어 있어요.
 하지만 `uv`는 Fortran처럼 다른 언어로 작성된 Python 확장 모듈을 빌드하는 것도 지원해요.
Astral은 인기 있는 [Ruff][ruff] 린터와 Python 타입 힌트용 정적 타입 검사기인 [TY][ty]를 개발한 곳이기도 하고, 둘 다 Rust로 작성됐어요.


여기서 자세히 다루기보다는 [UV 문서][uv documentation]가 설치와 설정에 가장 좋은 자료예요.

### <a name="virtual-environment-wrapper">가상 환경 래퍼

문서와 배경: [virtualenvwrapper][virtualenvwrapper].

`virtualenvwrapper` 패키지는 `venv` 위에서 동작하며 모든 가상 환경을 한곳에서 관리해요.
 `lsvirtualenv`(_환경 목록 보기_)나 `mkvirtualenv`(_환경 만들기_)처럼 리눅스에서 쓰는 것과 비슷한 명령으로 환경을 만들고, 복사하고, 삭제하고, 전환할 수 있어요.
  확장 기능을 사용해 추가 관리 도구를 붙일 수도 있어요.
  [이 튜토리얼][venv wrapper tutorial]을 보고 직접 확장 기능을 만들 수도 있어요.

<br>

### <a name="pyenv"></a>PyEnv

`pyenv`는 인기 있는 `rbenv`/`ruby-build` 도구를 Python용으로 수정한 포크예요.
기본적으로 전역 및 사용자별로 Python 버전을 설정할 수 있게 해 주는 스크립트와 심(shim) 모음이에요.
한 가지 일을 잘 하는 단일 목적의, 군더더기 없는 도구라는 Unix 전통을 따르려고 해요.

`pyenv`와 `pyenv` 문서는 [GitHub][pyenv on github]에서 볼 수 있어요.


<br><br>


## <a name="editors-and-ides"></a>에디터와 IDE
-----

<br>

### <a name="visual-studio-code"></a>Visual Studio Code

[Visual Studio Code(VS Code)][vscode]는 Microsoft가 만든 무료 코드 에디터예요.
[가상/conda 환경][virtual environments in vscode]을 잘 지원하고, [`docker`][docker in vscode](_via the [docker plug-in][vs code docker plugin]_)도 지원하며, [테스트][python testing in vscode], [린팅][linting python in vscode], [포매팅][formatting python in vscode], [웹 개발][python web dev in vscode]을 위한 다양한 플러그인으로 확장할 수 있어요.

#### <a name="python-for-vs-code"></a>VS Code용 Python

_확장 ID: ms-python.python_

![VS Code의 Python 확장 헤더](https://raw.githubusercontent.com/exercism/python/main/docs/img/VSCode-EXT-Python-Header.png)

Microsoft의 Python 확장은 VS Code용 공식 Microsoft Python 확장이며, 설치를 적극 권장해요.
환경 관리, 테스트 관리, 린팅, 디버깅 등 다양한 기능을 갖추고 있어요.
[최신 릴리스][vs code python latest release] 기준으로, MS Python 확장을 설치하면 [pylance][vs code pylance](_Python 코드를 린팅하고 검증하는 데 인기 있는 패키지_), [Python Debugger][python-debugger], [Python Environments][python-environments]도 함께 내려받아요.
(Jupyter Notebook 작업을 하려면 [Jupyter][vs code jupyter] 확장도 함께 설치해야 해요.)

- 설정 튜토리얼은 [여기][python extension setup tutorial]에서 볼 수 있고, [설정 참조][vs code python settings reference]도 아주 유용해요.
- Python 버전 설정/가상 환경 작업에 대한 정보는 [여기][virtual environments in vscode]에서 볼 수 있어요.
- VS Code에서 unittest와 pytest를 설정하고 사용하는 방법은 [여기][python testing in vscode]에서 볼 수 있어요.

<br>

### <a name="pycharm"></a>PyCharm

[PyCharm][pycharm download]은 [JetBrains][jetbrains]가 만든 `IDE`(_통합 개발 환경_)예요.
 Python을 위해 특별히 만들어졌고 전문가들 사이에서 인기가 많아요 .
 VS Code처럼 다양한 유료 및 무료 플러그인, 테마, 포매터로 확장할 수 있어요.
 유료 버전은 [Django 개발][pycharm django dev], [Docker 개발][pycharm docker], [데이터베이스 통합][pycharm database tools]도 지원해요.

- Python 버전 설정에 대한 정보는 [Python 인터프리터 구성][pycharm interpreter config]과 [가상 환경 구성][pycharm config venv]에서 볼 수 있어요.

#### PyCharm과 Pytest

  - PyCharm에서 pytest를 설정하는 방법은 [여기][pycharm pytest docs]에서 볼 수 있어요.
  - PyCharm은 기본적으로 `unittest`를 사용하므로, PyCharm에서 사용하는 환경에 `pytest`가 설치되어 있어야 하고(_위의 인터프리터 및 환경 문서 참고_), 그런 다음 PyCharm이 이를 가리키도록 해야 해요.
  - GUI에서 직접 [테스트 실행][pycharm gui running tests]하는 것은 정말 쉬워요. 다만 원하는 대로 설정되도록 바탕이 되는 [pytest 매개변수][extra-arguments-pytest]를 잘 살펴보는 것을 잊지 마세요.
  - PyCharm에서 테스트 실행과 디버깅에 대한 일반 문서는 [여기][pycharm run tests]에서 볼 수 있어요.
  - 추가 디버깅 도구와 안내는 [여기][pycharm debugging tools]에서 볼 수 있어요.
    -  **경고**:  `pytest`용 `coverage` 플러그인은 PyCharm의 디버거를 망가뜨려요.
       자세한 내용은 [실행/디버그 구성: pytest][pycharm debug configuration]을 참고해요.

<br>

### <a name="spyder-ide">Spyder IDE

[Spyder][spyder-ide]는 과학 커뮤니티를 위해 만들어진 크로스 플랫폼 무료 오픈 소스 Python IDE예요.
보통 Anaconda Python 배포판에 포함되어 있지만, [따로 설치][spyder standalone installers]해서 어떤 Python 버전과도 사용할 수 있어요.
최대한의 유연성과 패키지 충돌 방지를 위해 독립 실행형 설치를 권장해요.

Spyder는 `venv`와 `conda` 환경을 완전히 지원해요.
통합 [IPython][ipython] 대화형 터미널, 대화형 디버거, 에디터 내 그래프 작성과 데이터 탐색을 위한 풍부한 지원을 갖추고 있어요.
[Jupyter Notebook][spyder notebook plugin]과 [테스트 도구][spyder unittest plugin]와의 통합은 커뮤니티가 개발한 플러그인을 통해 제공돼요.
Spyder API를 사용해 [직접 플러그인을 작성][writing spyder plugins]할 수도 있어요.


- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/installation.html">설치 안내</a></summary>

  - [독립 실행형 설치 프로그램][spyder standalone installers]
  - [대체 설치 방법][spyder alternate installation]
  - [Spyder 업그레이드 관련 참고][spyder updating install]
  - Spyder [문제 해결 안내][spyder troubleshooting guide]

  </details>

- <details>
   <summary>Spyder <a href="https://docs.spyder-ide.org/current/quickstart.html">빠른 시작 안내</a></summary>

  - [첫 단계 영상][spyder first steps]
  - [Anaconda로 실행하기][spyder with Anaconda]
  - [Spyder 전용 conda 환경 만들기][spyder conda env]

  </details>

- Spyder [자주 묻는 질문][spyder faq]
- Spyder에서 Python [버전/가상 환경][spyder environments] 설정하기
- [Spyder unittest 플러그인][spyder unittest plugin]을 통해 `unittest`와 `pytest` 테스트를 실행하도록 Spyder 설정하기
- 추가 [Spyder 플러그인][spyder plugins list]

<br>

### <a name="emacs"></a>Emacs

[Emacs][emacs]는 Lisp으로 작성된 무료 오픈 소스 텍스트 에디터로, 확장성이 매우 뛰어나요.
Real Python에 좋은 [설치 및 설정 안내][emacs setup at real python]가 있어요.

- [Emacs Wiki][emacs wiki python programming]에도 Emacs로 Python 프로그래밍을 하는 좋은 안내가 있어요.
- [Full Stack Python][emacs at fullstack python]에도 Emacs를 시작하는 데 유용한 정보와 링크가 모여 있어요.

<br>

### <a name="vim"></a>Vim

[Vim][vimdotorg]은 Unix 표준 `vi` 텍스트 에디터의 무료 "개선" 버전이에요.
다양한 운영체제와 Linux/Unix 계열에서 사용할 수 있어요.
Real Python에 좋은 [설치 및 설정 안내][vim setup at real python]가 있고, [vimsheet][vim cheat sheet], [glump][glump vim cheatsheet], [rtorr][rtorr vim cheat sheet]에서 편리한 치트시트를 볼 수 있어요.


`vim`에서 Python 코드를 편집하는 게 맞지 않다고 생각하더라도, 기본 명령어 몇 가지는 익혀 두는 것을 권장해요.
`vim`이나 `vi`는 Linux와 Unix 배포판에서 흔히 "기본" 또는 "디폴트" 텍스트 에디터이고, 이런 시스템에서 `git` 커밋 메시지(_등 여러 가지_)의 기본 에디터예요.
*nix 시스템에서 `vi`만 있는 상태로 설정 파일을 편집해야 하는 상황이 생길 가능성이 높으니, [vim 종료하는 방법][how do I quit vim]을 아는 것은 (_적어도_) 좋은 자기 방어 수단이에요.

<br>

### <a name="spacemacs"></a>Spacemacs

[Spacemacs][spacemacs](_[github 저장소][spacemacs github repo]_)는 Emacs와 Vim의 기능을 결합한, 커뮤니티가 이끄는 무료 Emacs 배포판이에요.

- 공식 문서는 [여기][spacemacs official docs]에서 볼 수 있어요.
- opensource의 이 [안내][opensource spacemacs guide]는 설치와 설정 옵션을 간략히 정리해 줘요.
- spacemacs [python 레이어][spacemacs python layer]는 테스트, 린팅, 환경 관리, 코드 포매팅 기능을 추가해요.

<br>

### <a name="sublime-text"></a>Sublime text

[Sublime text][sublime text 4]는 *Sublime HQ Pty Ltd*가 만든 유료 코딩용 텍스트 에디터예요.
[VS Code](#visual-studio-code)와 비슷하고, 사용자 정의를 위한 [패키지와 플러그인][sublime package control]이 많아요.
Python을 사용해 에디터용 [플러그인을 직접 개발][sublime plugin development]할 수도 있어요.

- Sublime [구매 및 설치][sublime purchasing and installing].
- Sublime [문서][sublime official docs]와 [지원 문서][sublime support docs].
- Sublime [커뮤니티 문서][sublime community docs].
- Full Stack Python에 튜토리얼 링크가 많은 [Sublime Text][sublime at fullstack python] 안내가 있어요.
- Real Python에도 [Sublime Text 3 설정하기][sublime text at real python]에 대한 좋은 안내가 있어요.
- Chromium 프로젝트에도 [설정과 사용법][sublime chromium setup] 안내가 있어요.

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