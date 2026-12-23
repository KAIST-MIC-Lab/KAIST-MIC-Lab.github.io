# 06. 기타 페이지와 관리자 교체

## 나머지 페이지

| 페이지 | 고칠 파일 | 비고 |
|---|---|---|
| 홈 | `index.md`, 대표 그림 `static/img/home.png` | 오른쪽 연락처 상자는 `_includes/contact_sidebar.html`. `index.md` 안에 주석으로 남겨 둔 채용 공지 배너가 있어 필요할 때 주석을 풀어 씁니다 |
| 상단 메뉴 | `_data/navigation.yml` | 아래 [메뉴](#메뉴) |
| Research Overview | `research/overview.md` | |
| Control Problems | `research/control_problems/*.md` | 수식을 쓰는 페이지는 front matter에 `math: true`를 넣습니다 (MathJax 로드) |
| Research Themes | `research/research_themes/RT_research_themes.md` | 주제별 PDF는 `static/research/`에 있고, 링크 주소는 `_data/links.yml`에서 관리합니다 |
| Facilities | `_facilities/`에 장비당 파일 하나 | 아래 [장비](#장비) |
| Teaching & Talks | `talks/index.md` | 한 파일에 직접 씁니다. 강의 자료는 `static/courses/` |
| Join | `join/index.md`, `join/phd_join.md` | |
| Contact | `contact/index.html` | Lab Manager의 이름과 메일이 직접 적혀 있습니다. **랩장이 바뀌면 여기를 고칩니다** |
| 특허 | `publications/index.html` 아래쪽 | HTML 목록에 직접 추가합니다 |
| 404 | `404.md` | |

### 메뉴

`_data/navigation.yml`의 항목 하나가 메뉴 하나입니다.

```yaml
- name: People
  group: members
  dropdown:
    - name: Current Members
      group: members
      link: "/members/researcher"
```

`group`은 각 페이지 front matter의 `group`과 같아야 그 페이지를 볼 때 메뉴가 강조됩니다.

### 장비

`_facilities/`에 파일을 추가합니다. 템플릿이 없으므로 기존 파일(예: `2026-gpu-server.md`)을 복사합니다.

- `category`는 `Mobility Platforms`, `Simulation Systems`, `E-Powertrain Systems` 중 하나입니다. 다른 값을 쓰면 표시되지 않습니다. 새 분류는 `facilities/index.html`의 `facility_categories`에 추가합니다.
- `date`는 도입일입니다. 아직 도입 전이거나 날짜를 모르는 장비는 연도를 `2100`으로 적으면 "TBA"로 표시됩니다 (파일 이름도 `2100-...`로 씁니다).
- 그림은 `static/facilities/`에 둡니다.
- `amount`(금액)는 화면에 표시되지 않습니다.

## 관리자 교체 시 할 일

관리자가 바뀌면 아래를 새 관리자 정보로 고칩니다.

| 위치 | 내용 |
|---|---|
| `_includes/footer.html` | 모든 페이지 하단의 "Maintained by ..." 이름과 프로필 링크 |
| `README.md` | 맨 위의 관리자 이름, GitHub, 메일 |
| `news.xml` | RSS 피드의 `author` 이름과 메일 |
| `_templates/*.md` | 안내문의 예시 값과 작성자 표기 (급하지 않음) |
| `pub2tex.py` | `WHO_ARE_YOU` (쓰는 사람이 그때그때 바꿈) |

권한도 넘겨야 합니다.

- GitHub 조직 `KAIST-MIC-Lab`에서 새 관리자에게 이 저장소의 쓰기 권한 (가능하면 Admin)
- GitHub Pages 설정은 저장소 Settings → Pages에 있습니다. 현재 `main` 브랜치의 루트를 게시합니다.

뉴스 글의 `author`, `author_link`는 과거 글을 고칠 필요가 없습니다. 새 글부터 새 관리자 이름으로 씁니다.

## 정기 점검

| 시기 | 할 일 |
|---|---|
| 학기 초 (3월, 9월) | 신입 추가, 과정 변경 반영 ([02장](02-members.md)). 종료된 과제 확인 ([03장](03-projects.md#종료-처리)) |
| 졸업 시즌 (2월, 8월) | 졸업생 Alumni 전환, 학위논문 등록 |
| 학회, 수상 후 | 뉴스 글 작성 ([04장](04-posts.md)) |
| 논문 투고, 채택, 출판 때마다 | 논문 파일 추가 또는 상태 변경 ([05장](05-publications.md)) |
| 학기에 한 번 | 논문 유지보수 점검 ([05장](05-publications.md#유지보수-점검)), Contact의 랩장 정보 확인 |

## 문제가 생겼을 때

| 증상 | 먼저 볼 곳 |
|---|---|
| 추가한 항목이 안 보임 | 파일 이름이 `_`로 시작하는지, 맨 위 안내문을 지웠는지, 분류에 쓰이는 값(`positions`의 `name`, `type`, `state`, `domestic_or_international`, `category`)의 철자 |
| 사람 이름에 링크가 안 걸리거나 개인 페이지에 항목이 안 모임 | 멤버 파일의 `name`과 철자가 같은지 |
| 뉴스 글만 안 보임 | 파일 이름이 `YYYY-MM-DD-`로 시작하는지, 날짜가 미래가 아닌지, `published: True`인지 |
| 로컬에서는 되는데 사이트에 반영이 안 됨 | `main`에 머지했는지. 저장소 Actions 탭의 빌드 결과 |
| 로컬 빌드가 실패함 | 오류 메시지에 나온 파일의 front matter (들여쓰기, 따옴표, 콜론) |
| 페이지 전체가 깨져 보임 | 방금 고친 파일의 닫히지 않은 HTML 태그 (`<div>`) |

원인을 못 찾겠으면 `git log`와 `git diff`로 마지막으로 정상이던 때 이후 바뀐 파일을 좁혀 갑니다.

## 알려진 문제와 정리할 것

고치면 이 목록에서 지웁니다.

- **템플릿 안내문이 실제 구조와 다릅니다.** 목록은 [01장](01-templates.md#템플릿-안내문과-실제가-다른-곳)에 있습니다.
- **`README.md`가 오래되었습니다.** `./faculty/index.md`, `./course/index.md`, `./_data/philosophy.yml` 기반 Philosophy 페이지처럼 지금은 없는 경로를 안내합니다.
- **Philosophy 페이지를 없애는 중입니다.** `philosophy/` 폴더 삭제와 메뉴 정리가 작업 폴더에 있고 아직 커밋되지 않았습니다 (2026-12-23 기준). `_data/philosophy.yml`은 남아 있고 내용은 Fraser Lab 원문입니다.
- **`sitemap.xml`이 2025년 5월에 손으로 만든 파일입니다.** 없어진 `/philosophy/` 주소가 들어 있습니다. `jekyll-sitemap` 플러그인이 켜져 있으므로 이 파일을 지우면 자동 생성본으로 대체됩니다 (지운 뒤 로컬에서 `/sitemap.xml`을 확인합니다).
- **`_includes/alumni_sidebar.md`는 Fraser Lab의 잔재입니다.** 현재 어느 페이지에서도 쓰지 않습니다. `_includes/twitter_sidebar.html`도 화면에는 나오지 않지만 **지우면 안 됩니다.** `_layouts/post.html`의 HTML 주석 안에서 include하고 있고, Liquid는 HTML 주석 안의 코드도 실행하므로 파일이 없으면 빌드가 실패합니다. 지우려면 `post.html`의 해당 줄을 먼저 지웁니다.
- **`talks/index.md`의 `group`이 `taks`로 오타가 나 있어** Teaching & Talks 메뉴가 강조되지 않습니다. `talks`로 고치면 됩니다.
- **`_facilities/` 안에 엑셀 파일**(`연구시설장비 목록_MICLab & ESVC_v2.3.xlsx`)이 있습니다. 공개 저장소에 둘 자료인지 확인이 필요합니다.
- **심사 중 논문의 PDF가 `static/pub/`에 올라가 있습니다.** [05장](05-publications.md#심사-중-논문의-공개-범위)을 봅니다.
- **사이트 주소가 `_config.yml`의 `url`에 고정되어 있습니다.** 도메인을 바꾸면 (주석으로 남아 있는 `kaistmic.com` 등) 이 값과 `sitemap.xml`을 함께 고칩니다.
