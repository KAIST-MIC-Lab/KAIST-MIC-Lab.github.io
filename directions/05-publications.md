# 05. 논문 관리

논문 하나는 `_publications/` 안의 파일 하나입니다. 손이 가장 많이 가는 부분입니다. 논문은 투고, 채택, 출판을 거치면서 같은 파일을 여러 번 고치게 됩니다.

| 화면 | 주소 | 코드 |
|---|---|---|
| Publications 목록 | `/publications/` | `publications/index.html`, `_includes/publication_with.html`, `_includes/publication_sort_year.html` |
| 논문 상세 페이지 | `/publications/<파일 이름>/` | `_layouts/publication.html` |
| 멤버 개인 페이지의 Publications | `/members/<ID>/` | 위와 같은 include를 사용 |

## 새 논문 추가

1. `_templates/_publication.md`를 `_publications/<연도>-<제목 첫 한두 단어>.md`로 복사합니다 (예: `2025-imposing.md`). 연도는 출판(예정) 연도입니다. 파일 이름이 논문 상세 페이지의 주소가 되므로 **한번 정하면 바꾸지 않습니다** (뉴스 글에서 링크하기 때문입니다).
2. 맨 위 안내문을 지웁니다 ([01장](01-templates.md#사용-순서)).
3. 대표 그림을 `static/pub/<파일 이름>.png`로 저장합니다.
4. front matter를 채웁니다. 본문은 쓰지 않습니다.
5. 로컬에서 Publications 목록, 상세 페이지, 저자의 개인 페이지를 확인합니다.

## 항목 설명

```yaml
---
type: "Conference Paper"
layout: publication
group: publications
title: "Imposing a Weight Norm Constraint for Neuro-Adaptive Control"
authors:
  - name: "Myeongseok Ryu"
  - name: "Jiyun Kim"
  - name: "Kyunghwan Choi"
    corresponding: true
domestic_or_international: "International"
preprint:
  - name: Techrxiv
    doi: "10.36227/techrxiv.173014412.26480551/v1"
    year: "2024"
    pdf: "/static/pub/2025-imposing-Techrxiv.pdf"
    state: "published"
pub:
  - name: "European Control Conference (ECC)"
    pub_url: "https://ecc25.euca-ecc.org"
    pdf: "/static/pub/2025-imposing.pdf"
    doi:
    vol:
    num:
    pp: "380-385"
    year: "2025"
    state: "published"
    bib: "/static/pub/2025-imposing.bib"
pub_date: "2025-06-30"
image: "/static/pub/2025-imposing.png"
abstract: "
  In this paper, a **neuro–adaptive controller** ...
"
---
```

| 항목 | 필수 | 설명 |
|---|---|---|
| `type` | 필수 | 아래 [type 값](#type-값) |
| `layout`, `group` | 필수 | `publication`, `publications`. 바꾸지 않습니다 |
| `title` | 필수 | 영문 제목 |
| `krtitle` | 국내 논문만 | 국문 제목. `domestic_or_international`이 `Domestic`일 때 제목 아래에 나옵니다 |
| `authors` | 필수 | 저자 순서대로 `name` 목록. 교신저자에 `corresponding: true`를 붙이면 이름 뒤에 `*`가 붙습니다 |
| `domestic_or_international` | 학위논문 외 필수 | `"International"` 또는 `"Domestic"`. 대소문자까지 정확히 |
| `pub` | 학위논문과 일반 논문 | 게재처 정보. 아래 표 |
| `preprint` | 선택 | 프리프린트 정보. `pub`과 같은 구조. 없으면 항목째로 지웁니다 |
| `pub_date` | 필수 | `"YYYY-MM-DD"`. 정렬과 연도 구분, [New] 표시의 기준입니다 |
| `image` | 선택 | 비우면 "will be added." 상자가 나옵니다 |
| `abstract` | 필수 | 마크다운 가능. 핵심어는 `**굵게**` |
| `github` | 선택 | 코드 저장소 목록. `name`, `url`(`github.com/` 뒤의 경로만), `description` |
| `Youtube` | 선택 | 영상 목록. `name`, `url`. **`url`에는 영상 ID만** 적습니다 (예: `9s8VQOyphyA`). 주소 전체를 적으면 목록 페이지의 링크가 깨집니다. 대문자 `Y`입니다 |
| `additional` | 선택 | 수상 등 추가 정보. 목록의 논문 아래에 나옵니다. 예: `"📄 Awarded **Best Paper Award** at the _2026 ICROS Conference_."` |
| `links` | 선택 | 그 밖의 링크 목록. `name`, `url` |
| `comments` | 선택 | 상세 페이지의 Additional Comments. 과제 사사, 외부 저자 소개 등 |

`pub` (그리고 `preprint`) 안의 항목:

| 항목 | 설명 |
|---|---|
| `name` | 학회 또는 저널 이름. 연도는 넣지 않고 `year`에 씁니다 |
| `pub_url` | 학회 또는 저널의 홈페이지 (논문 주소가 아님) |
| `doi` | DOI. `10.xxxx/...` 부분만. `[🌐 Online]` 링크가 됩니다 |
| `url` | **국내 논문 전용.** DBpia 주소. `[🌐 DBpia Online]` 링크가 됩니다 |
| `pdf` | `/static/pub/<파일 이름>.pdf`. `[📃 Full-Text]` 링크가 됩니다 |
| `pres` | 발표 자료나 포스터 PDF. `[🎥 Presentation]` 링크가 됩니다 |
| `bib` | BibTeX 파일. `[💾 Cite]` 링크가 됩니다 |
| `vol`, `num`, `pp`, `year` | 권, 호, 쪽, 연도. 모르면 비웁니다 |
| `state` | `submitted`, `accepted`, `published` 중 하나 |

`pub`은 목록이지만 **마지막 항목만** 사용됩니다. 보통 하나만 씁니다.

### type 값

| 값 | 분류되는 섹션 |
|---|---|
| `"Journal Paper"` | International 또는 Domestic Journal Papers |
| `"Conference Paper"` | International 또는 Domestic Conference Papers |
| `"Master's Thesis"` | Master's Theses |
| `"Ph.D. Dissertation"` | Ph.D. Dissertations |

템플릿 주석에는 `Ph.D. Thesis`라고 되어 있지만 코드는 `Ph.D. Dissertation`만 인식합니다. `Ph.D. Thesis`로 쓰면 어느 섹션에도 나오지 않습니다. (아직 등록된 박사 학위논문이 없어 드러나지 않은 문제입니다.)

### 어느 섹션에 들어가는가

위에서부터 순서대로 판정합니다.

1. `pub` 항목이 없다 → **Preprints**
2. `pub`의 `state`가 `submitted` → **Papers Under Review**
3. `domestic_or_international`과 `type`의 조합 → 국제/국내, 저널/학회 네 섹션 중 하나
4. `type`이 학위논문 → Ph.D. Dissertations 또는 Master's Theses

어느 조건에도 맞지 않으면 (예: `"international"`처럼 소문자로 씀) **목록에서 조용히 빠집니다.** 추가한 논문이 안 보이면 이 값들의 철자부터 확인합니다.

## 상태 변경 (투고 → 채택 → 출판)

| 단계 | 고칠 내용 | 화면 |
|---|---|---|
| 투고 | `state: "submitted"`. `pub_date`는 투고일 또는 예상 출판일 | Papers Under Review에 나옵니다. 항상 [New]가 붙고, PDF, 발표 자료, BibTeX, GitHub 링크와 초록이 숨겨집니다 (초록 자리에 "To be added.") |
| 채택 | `state: "accepted"`. `pub_date`를 채택일이나 예상 출판일로 | 해당 섹션으로 이동합니다. 게재처 뒤에 "(accepted, in press)"가 붙고 초록과 링크가 공개됩니다 |
| 출판 | `state: "published"`. `doi`, `vol`, `num`, `pp`, `year`를 채우고 `pub_date`를 실제 출판일로. 최종본 `pdf`, `bib` 추가 | 완전한 서지 정보로 표시됩니다 |

- 채택되면 `publication` 태그로 뉴스 글을 쓸 수 있습니다 ([04장](04-posts.md)).
- 리젝 후 다른 곳에 다시 투고하면 `pub`의 `name`, `pub_url`, `year`와 `pub_date`를 새 투고처로 바꿉니다. 파일 이름은 그대로 둡니다.
- 프리프린트가 있던 논문이 출판되면 `preprint`는 남겨 두고 `pub`을 채웁니다. `pub_date`는 저널 출판일로 바꿉니다.
- 투고를 철회했거나 잠시 내려야 하면 파일 이름 앞에 `_`를 붙입니다.

### 심사 중 논문의 공개 범위

`state: "submitted"`이면 화면에서 초록과 PDF 링크는 숨겨지지만, **제목, 저자, 투고처 이름은 그대로 공개됩니다.**

- double-blind 심사라면 투고처를 가립니다. 기존 예: `name: Withheld during double-blind review`. 제목과 저자가 공개되는 것 자체가 문제인지는 저자와 교수님께 확인합니다. 문제가 되면 채택될 때까지 파일 이름 앞에 `_`를 붙여 숨깁니다.
- **PDF 파일을 `static/pub/`에 커밋하면 링크가 없어도 주소를 직접 입력해 받을 수 있고, 공개 저장소에서도 보입니다.** 공개하면 안 되는 원고는 채택 후에 올립니다. 지금 `static/pub/`에는 심사 중 논문의 PDF가 일부 들어 있습니다 (예: `2027-full-horizon.pdf`, `2026-CAR-Planner.pdf`). 내려야 하는지 저자에게 확인이 필요합니다.
- 출판된 논문도 출판사 저작권 정책상 최종본 PDF를 공개할 수 없는 경우가 있습니다. 확실하지 않으면 `pdf`를 비우고 `doi`만 둡니다.

## 학위논문

```yaml
type: "Master's Thesis"
title: "Integral Error-Based Adaptive Neural Identifier ..."
krtitle: "불확실한 비선형시스템을 위한 ..."
authors:
  - name: "Donghwa Hong"
  - name: "Kyunghwan Choi"
    corresponding: true
pub:
  - name: Gwangju Institute of Science and Technology (GIST) Library
    pdf: "/static/pub/2026-dhHong-Master.pdf"
    year: "2026"
    state: "published"
pub_date: "2026-03-01"
```

- 파일 이름은 `<연도>-<멤버 ID>-Master.md` 형식입니다.
- `domestic_or_international`은 쓰지 않아도 됩니다. 학위논문은 `type`만으로 분류됩니다.
- 박사 학위논문은 `type: "Ph.D. Dissertation"`으로 씁니다.

## 알아둘 동작

- **Publications 메인 목록에는 저자에 `Kyunghwan Choi`가 있는 논문만 나옵니다** (`publications/index.html`의 `targetName`). 교수님이 저자가 아닌 논문은 해당 멤버의 개인 페이지에만 나옵니다.
- 저자 이름이 멤버의 `name`과 같으면 프로필 링크가 걸리고, 그 멤버 페이지의 Publications에 나옵니다. 외부 저자는 회색 글씨로만 나옵니다.
- 각 섹션 안에서는 `pub_date`가 최신인 논문이 위에 오고 연도별로 묶입니다. 번호는 자동으로 역순으로 매겨집니다.
- [New]는 `pub_date`로부터 30일 동안 붙습니다 (빌드 시점에 계산). 심사 중 논문에는 항상 붙습니다.
- **특허**는 논문 파일이 아니라 `publications/index.html` 아래쪽에 HTML로 직접 적혀 있습니다. 추가할 때는 그 파일의 목록에 `<li>`를 추가합니다.

## 유지보수 점검

학기에 한 번 정도 아래를 확인합니다.

- `state: "submitted"`인 논문 중 결과가 나온 것이 있는지 (저자들에게 확인)
- `state: "accepted"`인 논문 중 출판되어 DOI와 쪽수가 나온 것이 있는지
- `pub_date`가 임시 날짜로 남아 있는 논문 (예: 연말 날짜 `2026-12-31`)
- `image`나 `pdf`가 가리키는 파일이 실제로 `static/pub/`에 있는지
- `_`로 숨겨 둔 파일 중 다시 공개하거나 지워도 되는 것

저장소 루트에서 아래 명령으로 상태별 목록을 뽑을 수 있습니다.

```bash
grep -l 'state: "submitted"' _publications/[0-9]*.md
grep -l 'state: "accepted"'  _publications/[0-9]*.md
```

## 보조 스크립트

| 스크립트 | 용도 | 실행 |
|---|---|---|
| `pub2tex.py` | 특정 저자의 논문 목록을 CV용 LaTeX(`publications.tex`)로 만듭니다 | 파일 위쪽의 `WHO_ARE_YOU`를 본인 `name`으로 바꾸고, 저장소 루트에서 `python pub2tex.py`. PyYAML이 필요합니다. 결과물은 LaTeX의 `etaremune` 패키지를 씁니다 |
| `ach_check/ach.py` | 교수님의 국제 저널 논문을 저널 지표(IF, Quartile)와 맞춰 최근 5년 실적을 집계합니다 | `ach_check/` 폴더 안에서 `python ach.py`. pandas와 openpyxl이 필요합니다. `publications_metrics.xlsx`의 `Journal` 열이 논문 파일의 `pub`의 `name`과 **정확히 같아야** 매칭됩니다. 새 저널에 게재하면 엑셀에 행을 추가합니다 |

두 스크립트 모두 `_`로 시작하는 파일은 건너뜁니다. 사이트 빌드와는 무관하므로 실행하지 않아도 사이트에는 영향이 없습니다.
