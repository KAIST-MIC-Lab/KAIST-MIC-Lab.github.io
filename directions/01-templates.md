# 01. 템플릿 사용법

새 항목은 항상 `_templates/`의 템플릿을 복사해서 만듭니다.

| 템플릿 | 복사해 넣을 곳 | 파일 이름 규칙 | 자세한 설명 |
|---|---|---|---|
| `_templates/_member.md` | `_members/` | `msRyu.md` (이름 이니셜 + 성) | [02장](02-members.md) |
| `_templates/_project.md` | `_projects/` | `2026-키워드.md` (시작 연도 + 짧은 키워드) | [03장](03-projects.md) |
| `_templates/_post.md` | `_posts/` | `2026-12-04-ITEC-AP.md` (날짜 + 제목) | [04장](04-posts.md) |
| `_templates/_publication.md` | `_publications/` | `2025-imposing.md` (연도 + 제목 첫 한두 단어) | [05장](05-publications.md) |

## 사용 순서

1. 템플릿을 대상 폴더로 복사하고 규칙에 맞게 이름을 바꿉니다.
2. **파일 맨 위의 안내문을 지웁니다.**
   템플릿은 `***           Erase From...           ***`부터 `*** here, after you read every directions. ***`까지가 안내문입니다. 이 부분을 지워서 파일의 첫 줄이 `---`가 되게 합니다. 안내문이 남아 있으면 Jekyll이 설정 블록을 인식하지 못해 페이지가 깨집니다.
3. front matter의 값을 채웁니다. 각 줄 끝의 `#` 주석이 설명입니다. 해당 없는 항목은 비워 두거나 줄을 지웁니다.
4. 사진과 PDF를 `static/` 아래의 맞는 폴더에 넣습니다.
5. 로컬에서 확인한 뒤 배포합니다 ([00장](00-getting-started.md#배포)).

템플릿을 그대로 쓰는 것보다 **가장 최근에 만든 비슷한 항목을 함께 열어 놓고 비교**하면 빠릅니다. 템플릿의 예시 값은 실제 논문과 실제 멤버의 것이므로 빠짐없이 바꿨는지 확인합니다.

## 템플릿 안내문과 실제가 다른 곳

템플릿의 안내문 일부는 예전 구조 기준입니다. 아래 표의 오른쪽이 현재 맞는 내용입니다.

| 템플릿 | 안내문에 적힌 내용 | 실제 |
|---|---|---|
| `_member.md` | 사진을 `static/img/members/original_pics`에 저장 | `static/members/original_pics/` |
| `_member.md` | Required: `startdate`, `position` | 지금은 `positions` 목록 안에 `name`, `startdate`, `enddate`를 씁니다 |
| `_member.md` | 직위에 `Visiting Researcher`, `Intern` 사용 가능 | Current Members 페이지는 이 두 값을 표시하지 않습니다. 쓸 수 있는 값은 [02장](02-members.md#직위positions에-쓸-수-있는-값)에 있습니다 |
| `_project.md` | 그림을 `static/img/research/projects`에 저장 | `static/projects/img/` |
| `_project.md` | Required: Published, Title, Author, Tags | 뉴스 템플릿에서 잘못 복사된 문장입니다. 실제 필수 항목은 [03장](03-projects.md#항목-설명)에 있습니다 |
| `_post.md` | Available tags: general | 실제 태그는 [04장](04-posts.md#태그)에 있습니다. 목록의 썸네일을 정하는 `img` 항목이 템플릿에 빠져 있습니다 |
| `_publication.md` | type에 `Ph.D. Thesis` 사용 가능 | 코드가 인식하는 값은 `Ph.D. Dissertation`입니다 ([05장](05-publications.md#type-값)) |

템플릿을 고치면 이 표에서 해당 줄을 지웁니다.

## 템플릿을 고칠 때

- 템플릿에 항목을 추가하는 것만으로는 화면에 나오지 않습니다. 그 항목을 읽어 표시하는 코드가 `_layouts/` 또는 `_includes/`에 있어야 합니다.
- 반대로 레이아웃에 새 항목을 추가했다면 템플릿과 이 문서의 해당 장에도 적습니다.
- 안내문 끝의 작성자와 날짜 줄(`This template is made by ...`)은 고친 사람과 날짜로 갱신합니다.
