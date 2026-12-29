# 02. 멤버 관리

멤버 한 명은 `_members/` 안의 파일 하나입니다. 재학생과 졸업생이 같은 폴더에 있고, 파일 안의 값에 따라 Current Members 또는 Alumni 페이지로 나뉩니다.

| 화면 | 주소 | 코드 |
|---|---|---|
| Current Members와 연혁 타임라인 | `/members/researcher/` | `members/researcher.html`, `_includes/member_diagram.html` |
| Alumni | `/members/alumni/` | `members/alumni.html` |
| 개인 페이지 | `/members/<ID>/` | `_layouts/members.html` |

## 새 멤버 추가

1. `_templates/_member.md`를 `_members/<ID>.md`로 복사합니다. ID는 이름 이니셜과 성입니다 (Myeongseok Ryu → `msRyu`, Niklas Monzen → `nMonzen`).
2. front matter를 채웁니다 (아래 [항목 설명](#항목-설명)). `#` 주석은 지우지 않아도 됩니다.
3. 사진을 준비합니다 (아래 [사진](#사진)).
4. 본문(front matter 아래의 HTML)에 Education, Professional Experience, Grants and Awards를 적습니다. 해당 없는 섹션은 지웁니다.
5. 로컬에서 Current Members 페이지, 개인 페이지, 타임라인을 확인합니다.

새 멤버의 `name`이 기존 논문, 프로젝트, 뉴스에 이미 쓰여 있었다면 그 항목들에 프로필 링크가 자동으로 걸립니다.

## 항목 설명

| 항목 | 필수 | 설명 |
|---|---|---|
| `layout`, `group` | 필수 | `members`. 바꾸지 않습니다 |
| `title` | 필수 | 브라우저 탭 제목 |
| `name` | 필수 | 영문 이름. **논문, 프로젝트, 뉴스에서 이 이름으로 사람을 찾습니다** |
| `kr_name` | 선택 | 한글 이름 |
| `timeline_name` | 필수 | 타임라인에 표시할 짧은 이름. 비우면 타임라인에 이름이 나오지 않습니다 |
| `sortdate` | 필수 | `[2023-03-01]` 형식. 같은 직위 안에서의 순서와 타임라인의 줄 순서를 정합니다. 보통 연구실에 들어온 날짜입니다 |
| `positions` | 필수 | 직위 이력. 아래 참고 |
| `image`, `altimage` | 선택 | 프로필 사진과, 마우스를 올렸을 때 보이는 사진. `altimage`가 없으면 `image`와 같은 값을 씁니다. `image`를 비우면 "will be added." 상자가 나옵니다 |
| `subsequent` | 재학 중에는 비움 | **값이 있으면 Alumni로 분류됩니다.** 졸업 후 진로를 적습니다 |
| `email` | 필수 | 공개해도 되는 메일 주소 |
| `scholar`, `github`, `linkedin`, `orcid`, `researchgate`, `website`, `iris` | 선택 | 주소 전체가 아니라 ID만 적습니다 (템플릿 주석에 찾는 방법이 있습니다). 비우면 표시되지 않습니다 |
| `cv` | 선택 | `/static/members/<ID>.pdf` |
| `description` | 필수 | 소개 글. 마크다운을 쓸 수 있습니다. 목록 페이지와 개인 페이지에 모두 나옵니다 |

### 직위(`positions`)에 쓸 수 있는 값

`positions`는 시간 순서로 적는 목록이고, **마지막 항목이 현재 직위**로 표시됩니다.

```yaml
positions:
  - name: "Master's Student"
    startdate: [2023-03-01]
    enddate: [2025-03-01]
  - name: "Ph.D. Student"
    startdate: [2025-03-01]
    enddate: []          # 재학 중이면 비움
```

`name`은 아래 값 중 하나를 철자 그대로 씁니다. 다른 값을 쓰면 어느 그룹에도 들어가지 않아 **페이지에서 사라집니다.**

| 값 | Current Members | Alumni |
|---|---|---|
| `Principal Investigator` | 표시 | 해당 없음 |
| `Postdoctoral Researcher` | 표시 | 표시 |
| `Ph.D. Student` | 표시 | 표시 |
| `Integrated M.S./Ph.D. Student` | 표시 | 표시 |
| `Master's Student` | 표시 | 표시 |
| `Researcher` | 표시 (해당 멤버가 없으면 제목과 Quick Links 항목까지 숨김) | 바로 앞 직위의 그룹에 표시 |
| `Undergraduate Intern` | 표시 | 표시 |

- 새 직위 종류(예: `Visiting Researcher`)가 필요하면 `members/researcher.html`과 `members/alumni.html`의 `Positions` 목록, `_includes/member_diagram.html`의 색 지정과 범례에 추가해야 합니다.
- 중간에 쉬었다가 돌아온 경우 한 직위에 기간을 여러 개 적을 수 있습니다: `startdate: [2022-09-01, 2024-03-01]`, `enddate: [2023-02-28, 2025-02-28]`.

## 사진

1. 원본을 `static/members/original_pics/<ID>.jpg`로 저장합니다. 대체 사진은 `<ID>-alt.jpg`입니다.
2. 4:5 비율로 자릅니다.

   ```bash
   cd static/members
   python crop.py      # Pillow 필요: pip install pillow
   ```

   `original_pics/`의 **모든** 사진을 가운데 기준 4:5로 잘라 `static/members/`에 `.jpg`로 다시 저장합니다. 다른 멤버의 사진도 덮어쓰지만 원본이 같으면 결과도 같습니다.
3. front matter의 `image`, `altimage`에 `/static/members/<ID>.jpg` 형식으로 적습니다.

얼굴이 가운데에 오지 않는 사진은 잘린 결과가 어색하므로 원본을 먼저 손봅니다.

## 과정 변경 (예: 석사 → 박사)

1. 기존 직위의 `enddate`에 끝난 날짜를 넣습니다.
2. `positions` 맨 아래에 새 직위를 추가하고 `enddate`는 비워 둡니다.
3. `description`과 본문의 Education을 고칩니다. 직위를 추가하다가 front matter 아래의 본문을 함께 지우지 않도록 주의합니다.

타임라인에서는 직위별로 색이 바뀌어 이어집니다. `sortdate`는 바꾸지 않습니다 (바꾸면 순서가 달라집니다).

새 직위의 `startdate`가 미래여도 배포하면 바로 현재 직위로 표시됩니다. 목록 페이지가 날짜를 보지 않고 `positions`의 마지막 항목을 쓰기 때문입니다. 미리 보이면 안 되는 경우에는 시작일에 맞춰 배포합니다.

## 졸업/퇴실 처리 (Alumni 전환)

1. 마지막 직위의 `enddate`에 나간 날짜를 넣습니다.
2. `subsequent`에 진로를 적습니다 (예: `Ph.D. Student at KAIST, ACL`). 아직 모르면 `TBA`라고 적습니다. **이 값이 비어 있으면 Alumni로 넘어가지 않습니다.**
3. `email`을 졸업 후에도 받을 수 있는 주소로 바꿉니다.
4. `description`의 "is currently pursuing ..." 같은 문장을 과거형으로 고칩니다.
5. 학위논문이 있으면 논문으로 등록합니다 ([05장](05-publications.md#학위논문)).
6. 이 사람이 참여자로 들어간 진행 중 프로젝트가 있으면 [03장](03-projects.md#참여자-변경)을 봅니다.

파일은 지우지 않습니다. 지우면 과거 논문과 뉴스의 프로필 링크가 끊어집니다.

본문의 Education, Professional Experience 등도 지우지 않고 그대로 둡니다. Alumni의 개인 페이지에도 계속 표시되는 내용이기 때문입니다.

Alumni 페이지에서는 직위 자리에 `subsequent`의 내용이 표시됩니다. 타임라인에서는 졸업생의 막대가 점무늬로 바뀝니다.

## 자동으로 연결되는 것

개인 페이지 아래쪽의 세 섹션은 직접 쓰지 않습니다. 다른 파일에서 `name`으로 찾아 모읍니다.

| 섹션 | 가져오는 곳 | 조건 |
|---|---|---|
| News & Events | `_posts/` | 글의 `related_members`에 이름이 있을 때 (글쓴이인 것만으로는 안 나옵니다) |
| Projects | `_projects/` | `participants`의 `name`에 이름이 있을 때 |
| Publications | `_publications/` | `authors`의 `name`에 이름이 있을 때 |

**멤버의 영문 이름 표기를 바꾸면** 그 이름이 쓰인 모든 논문, 프로젝트, 뉴스 파일도 함께 바꿔야 합니다. 저장소 전체에서 옛 이름을 검색해 확인합니다.

## 타임라인 (History of MIC Lab)

Current Members 페이지 아래의 막대 그래프입니다. `_members/`의 `positions` 날짜로 자동 생성되므로 평소에는 손댈 일이 없습니다.

- 시작 연도(2022)와 "Moved from GIST to KAIST" 표시선(2025년 5월)은 `_includes/member_diagram.html`에 고정값으로 들어 있습니다.
- 막대가 이상하면 해당 멤버의 `startdate`, `enddate` 형식(`[YYYY-MM-DD]`)을 먼저 확인합니다.
