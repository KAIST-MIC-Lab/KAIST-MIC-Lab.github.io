# 03. 프로젝트 관리

과제 하나는 `_projects/` 안의 파일 하나입니다. Research Projects 페이지(`/research/projects/`, 코드는 `research/projects.html`)에 Ongoing과 Completed로 나뉘어 표시되고, 참여자의 개인 페이지에도 자동으로 나옵니다.

## 새 프로젝트 추가

1. `_templates/_project.md`를 `_projects/<시작연도>-<키워드>.md`로 복사합니다 (예: `2026-VLM.md`). 기존 파일은 한글 키워드도 씁니다 (`2025-안정성.md`).
2. 맨 위 안내문을 지웁니다 ([01장](01-templates.md#사용-순서)).
3. front matter를 채웁니다. 본문은 쓰지 않습니다.
4. 대표 그림이 있으면 `static/projects/img/<파일이름>.jpg`로 저장하고 `image`에 적습니다.
5. 로컬에서 Projects 페이지와 참여자 개인 페이지를 확인합니다.

## 항목 설명

```yaml
---
state: 'ongoing'
krtitle: "비정형 농업 환경 자율주행을 위한 VLM 기반 상황인식 및 경로 플래닝 기술 개발"
engtitle: "Development of VLM-Based Situational Awareness and Path Planning Technologies ..."
participants:
  - name: "Kyunghwan Choi"
    role: "Principal Investigator"
  - name: "Jiyun Kim"
    role: "Lead Researcher"
krsponsor: "KAIST 모빌리티 AX 연구소"
engsponsor:
startdate: '2026.07.01'
enddate: '2027.05.31'
pmid: '2026-VLM'
image: '/static/projects/img/2026-VLM.jpg'
---
```

| 항목 | 필수 | 설명 |
|---|---|---|
| `state` | 필수 | `ongoing` 또는 `completed`. **날짜가 지나도 자동으로 바뀌지 않습니다** |
| `krtitle`, `engtitle` | 둘 중 하나 이상 | 둘 다 있으면 영문이 제목, 국문이 그 아래 작은 글씨로 나옵니다 |
| `participants` | 필수 | `name`과 `role`의 목록. `name`이 멤버 파일의 `name`과 같으면 프로필 링크가 걸리고 그 멤버 페이지에 과제가 나옵니다 |
| `krsponsor`, `engsponsor` | 둘 중 하나 이상 | Projects 페이지는 국문을 우선, 멤버 개인 페이지는 영문을 우선 표시합니다 |
| `startdate`, `enddate` | 필수 | `'YYYY.MM.DD'` 형식의 문자열. 정렬에 쓰이므로 `2026.7.1`처럼 쓰지 않고 `2026.07.01`로 씁니다 |
| `pmid` | 필수 | **파일 이름과 같게** 씁니다 (확장자 제외). 멤버 페이지에서 이 과제로 건너뛰는 링크의 주소가 됩니다. 겹치면 안 됩니다 |
| `image` | 선택 | 비우면 "will be added." 상자가 나옵니다 |
| `link` | 선택 | 관련 링크 목록. 각 항목에 `name`과 `url` |
| `amount`, 참여자의 `email` | 선택 | 템플릿에 있지만 **화면에 표시되지 않습니다.** 저장소가 공개이므로 금액은 적지 않는 편이 안전합니다 |

### 참여자(`participants`) 작성 요령

- Projects 페이지에서는 `role`이 같은 사람끼리 묶여 표시됩니다. 묶음의 순서는 파일에 처음 나온 순서입니다. 기존 과제에서 쓰는 역할은 `Principal Investigator`, `Lead Researcher`, `Researcher` 등입니다. 표기를 통일합니다 (`researcher`와 `Researcher`는 다른 묶음이 됩니다).
- `All members of the MIC Lab` 같은 일반 표기는 그대로 글자로만 나오고 개인 페이지에는 연결되지 않습니다.
- 프로필이 없는 외부 참여자의 이름도 적을 수 있습니다. 링크 없이 이름만 나옵니다.

## 참여자 변경

`participants` 목록에서 추가하거나 지웁니다.

졸업한 멤버를 진행 중 과제에서 어떻게 둘지는 정해진 규칙이 없습니다. 지우면 그 멤버의 개인 페이지에서 과제가 사라지고, 남겨 두면 계속 참여 중인 것처럼 보입니다. 교수님께 확인하고 결정합니다.

## 종료 처리

과제가 끝나면 `state`를 `completed`로 바꿉니다. 그러면

- Projects 페이지에서 Completed 섹션으로 이동하고,
- 멤버 개인 페이지의 기간 표시가 `시작일 - Ongoing`에서 `시작일 - 종료일`로 바뀝니다.

기간이 연장되면 `enddate`만 고칩니다.

학기 초에 `state: 'ongoing'`인 파일들의 `enddate`를 훑어보고, 지난 과제가 있으면 교수님께 종료 여부를 확인하는 것을 권합니다.

## 표시 순서

각 섹션 안에서 `enddate`가 늦은 과제가 위에 옵니다. 멤버 개인 페이지에서는 `startdate`가 늦은 과제가 위에 옵니다.
