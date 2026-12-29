# 00. 시작하기

## 사이트 개요

- 주소: <https://kaist-mic-lab.github.io>
- 저장소: <https://github.com/KAIST-MIC-Lab/KAIST-MIC-Lab.github.io> (공개 저장소)
- 기술: Jekyll (정적 사이트 생성기), GitHub Pages, Bootstrap 4
- 원본: Fraser Lab 홈페이지를 포크해서 고친 것입니다. 코드 곳곳에 Fraser Lab 흔적이 남아 있습니다.

Jekyll은 마크다운 파일 맨 위의 설정 블록(`---` 사이의 YAML, 이하 "front matter")을 읽어 HTML 페이지를 만듭니다.
멤버, 프로젝트, 뉴스, 논문은 모두 **파일 하나가 항목 하나**입니다. 파일을 추가하면 목록 페이지에 자동으로 나타납니다.

## 폴더 구조

일상 관리에서 건드리는 곳은 위쪽 다섯 줄입니다.

| 경로 | 내용 |
|---|---|
| `_templates/` | 새 항목을 만들 때 복사하는 템플릿 4종 |
| `_members/` | 멤버 한 명당 파일 하나 (재학생과 졸업생 모두) |
| `_projects/` | 과제 하나당 파일 하나 |
| `_posts/` | 뉴스 글 하나당 파일 하나 |
| `_publications/` | 논문 하나당 파일 하나 |
| `static/members/`, `static/projects/img/`, `static/posts/`, `static/pub/` | 위 항목들이 쓰는 사진과 PDF |
| `_facilities/`, `static/facilities/` | 장비 하나당 파일 하나 |
| `_tags/` | 뉴스 태그 정의 |
| `_data/navigation.yml` | 상단 메뉴 |
| `_layouts/`, `_includes/` | 페이지 틀과 공용 조각 (HTML과 Liquid 코드) |
| `members/`, `research/`, `publications/`, `news/`, `facilities/`, `talks/`, `join/`, `contact/` | 각 메뉴의 목록 페이지 |
| `_config.yml` | 사이트 전체 설정 |
| `pub2tex.py`, `ach_check/` | 논문 목록을 가공하는 보조 스크립트 ([05장](05-publications.md#보조-스크립트)) |
| `directions/` | 이 문서. 사이트에는 게시되지 않습니다 (`_config.yml`의 `exclude`) |
| `_site/` | 로컬 빌드 결과물. 직접 고치지 않습니다 (git에서 제외됨) |

## 로컬에서 실행

수정한 내용은 올리기 전에 반드시 로컬에서 확인합니다.

```bash
bundle install            # 처음 한 번
bundle exec jekyll serve  # http://localhost:4000 에서 확인
```

이 명령에 등장하는 도구들의 관계는 다음과 같습니다.

| 이름 | 무엇인가 | 이 저장소에서의 역할 |
|---|---|---|
| Ruby | 프로그래밍 언어 | Jekyll이 Ruby로 만들어져 있어서 필요합니다. Ruby 코드를 직접 쓸 일은 없습니다 |
| gem | Ruby의 패키지 (Python의 pip 패키지에 해당) | Jekyll과 그 플러그인들이 모두 gem입니다 |
| Bundler (`bundle` 명령) | gem 버전 관리 도구 (Python의 가상환경 + `requirements.txt`에 해당) | `Gemfile`에 적힌 gem을 이 프로젝트 전용으로 설치합니다 |
| `Gemfile` | 필요한 gem 목록 | `github-pages`, `jekyll`, `webrick` 세 줄입니다 |
| Jekyll | 정적 사이트 생성기 | 마크다운과 레이아웃을 합쳐 `_site/`에 완성된 HTML을 만듭니다 |
| `github-pages` gem | GitHub Pages 서버와 같은 버전의 Jekyll, 플러그인 묶음 | 로컬 결과가 실제 사이트와 같게 나오도록 버전을 맞춰 줍니다 (현재 Jekyll 3.10) |
| `webrick` | 작은 웹 서버 | `jekyll serve`가 `localhost:4000`을 띄울 때 씁니다. Ruby 3부터 기본 포함이 아니어서 따로 적혀 있습니다 |
| Liquid | 템플릿 언어 | `_layouts/`, `_includes/`의 `{% ... %}`, `{{ ... }}` 문법입니다. 목록을 돌며 HTML을 찍어내는 부분입니다 |

- `bundle install`은 `Gemfile`을 읽어 gem을 `vendor/bundle/`에 내려받습니다 (위치는 `.bundle/config`에 지정). 처음 한 번, 그리고 `Gemfile`이 바뀌었을 때만 실행합니다.
- `bundle exec <명령>`은 "이 프로젝트에 설치된 버전으로 실행하라"는 뜻입니다. 컴퓨터에 다른 버전의 Jekyll이 깔려 있어도 섞이지 않습니다. 그래서 `jekyll serve`가 아니라 `bundle exec jekyll serve`로 실행합니다.
- `jekyll serve`는 사이트를 빌드하고 미리보기 서버를 띄운 뒤 파일이 바뀔 때마다 다시 빌드합니다. `jekyll build`는 빌드만 하고 끝납니다.
- **이 도구들은 로컬 미리보기에만 필요합니다.** 실제 사이트는 `main`에 올라간 소스를 GitHub 서버가 직접 Jekyll로 빌드합니다. 그래서 `_site/`, `vendor/`, `Gemfile.lock`은 git에 올리지 않습니다 (`.gitignore`).

- Ruby 3.1.x에서 동작을 확인했습니다. 최신 Ruby에서는 설치가 실패할 수 있습니다.
- conda를 쓰는 방법, Windows 설치 방법은 저장소 루트의 `README.md`에 있습니다.
- `_config.yml`을 고치면 `jekyll serve`를 다시 시작해야 반영됩니다. 나머지 파일은 저장하면 자동으로 다시 빌드됩니다.

## 배포

GitHub Pages가 **`main` 브랜치**를 자동으로 빌드해 게시합니다. 작업은 `dev` 브랜치에서 합니다.

1. `dev` 브랜치에서 수정하고 로컬에서 확인합니다.
2. 커밋하고 `origin/dev`로 푸시합니다.
3. GitHub에서 `dev` → `main` Pull Request를 만들어 머지합니다.
4. 몇 분 뒤 사이트에 반영됩니다. 빌드가 실패하면 저장소의 Actions 탭(pages build and deployment)에서 오류를 볼 수 있습니다.

`dev`에만 푸시하면 사이트는 바뀌지 않습니다.

이미 푸시한 커밋은 VS Code의 Undo로 되돌리지 않습니다. Undo는 내 컴퓨터의 커밋만 취소하므로, 다시 커밋하면 GitHub의 `dev`와 갈라져 푸시가 거부됩니다. 고칠 내용은 새 커밋으로 추가합니다.

## 공통 규칙

이 다섯 가지가 대부분의 실수를 막습니다.

1. **사람 이름은 멤버 파일의 `name`과 글자 하나까지 같게 씁니다.**
   논문의 `authors`, 프로젝트의 `participants`, 뉴스의 `related_members`에 쓴 이름이 멤버 파일의 `name`과 일치하면 프로필 링크가 걸리고, 그 멤버의 개인 페이지에 해당 논문, 프로젝트, 뉴스가 자동으로 모입니다. 철자가 다르면 조용히 빠집니다. 오류 메시지는 나오지 않습니다.
2. **파일 이름이 `_`로 시작하면 사이트에 나오지 않습니다.**
   작성 중이거나 잠시 숨기고 싶은 항목은 파일 이름 앞에 `_`를 붙입니다 (예: `_2026-CONAC.md`). 지우지 않고 숨길 수 있습니다.
3. **멤버 파일 이름이 그 사람의 ID입니다.**
   `_members/msRyu.md`이면 ID는 `msRyu`, 개인 페이지는 `/members/msRyu/`입니다. 사진과 CV 파일도 같은 ID로 이름을 붙입니다.
4. **사진과 PDF는 항목 파일과 같은 이름으로 저장합니다.**
   `_publications/2025-imposing.md`의 그림은 `static/pub/2025-imposing.png`입니다. 나중에 찾기 쉽습니다.
5. **front matter는 YAML입니다.**
   들여쓰기는 공백 두 칸으로 맞춥니다. 값에 콜론(`:`)이나 따옴표가 들어가면 전체를 따옴표로 감쌉니다. 문법이 틀리면 그 페이지가 빌드에서 빠지거나 빌드 전체가 실패합니다.

## 이 저장소는 공개입니다

커밋한 파일은 누구나 볼 수 있습니다. 사이트 화면에서 숨겨도 저장소와 파일 주소로는 접근됩니다.
심사 중인 논문의 PDF, 개인 연락처, 과제 금액처럼 공개하면 안 되는 자료는 커밋하지 않습니다. 자세한 내용은 [05장](05-publications.md#심사-중-논문의-공개-범위)을 봅니다.
