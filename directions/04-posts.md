# 04. 뉴스 포스팅

뉴스 글 하나는 `_posts/` 안의 파일 하나입니다. News & Events 페이지(`/news/`, 코드는 `news/index.html`)에 최신순으로 한 페이지에 10개씩 나오고, 언급된 멤버의 개인 페이지에도 자동으로 나옵니다.

## 새 글 작성

1. `_templates/_post.md`를 `_posts/YYYY-MM-DD-제목.md`로 복사합니다 (예: `2026-12-04-ITEC-AP.md`). **이 이름 형식이 아니면 Jekyll이 글로 인식하지 않습니다.** 날짜는 행사 날짜이고 글의 게시일이 됩니다.
2. 맨 위 안내문을 지웁니다 ([01장](01-templates.md#사용-순서)).
3. 사진을 `static/posts/`에 글과 같은 이름으로 저장합니다. 여러 장이면 뒤에 번호를 붙입니다 (`2026-12-04-ITEC-AP1.jpg`, `...2.jpg`).
4. front matter와 본문을 씁니다.
5. 로컬에서 News 목록, 글 페이지, 관련 멤버의 개인 페이지를 확인합니다.

## 항목 설명

```yaml
---
published: True
title: IEEE Transportation Electrification Conference & Expo (ITEC) Asia-Pacific
author: Myeongseok Ryu
author_link: msRyu
related_members:
  - Changeun Park
  - Kyunghwan Choi
layout: post
group: news
tags: conference
img: /static/posts/2026-12-04-ITEC-AP.jpg
---
```

| 항목 | 필수 | 설명 |
|---|---|---|
| `published` | 필수 | `True`면 게시, `False`면 숨김 |
| `title` | 필수 | 글 제목 |
| `author`, `author_link` | 필수 | 글쓴이의 이름과 멤버 ID (`_members/` 파일 이름). 목록에서 글쓴이 링크가 됩니다 |
| `related_members` | 필수 | 글에 등장하는 사람들의 `name` 목록. 이 사람들의 개인 페이지 News & Events에 글이 나옵니다. 해당자가 없으면 `related_members: []` |
| `layout`, `group` | 필수 | `post`, `news`. 바꾸지 않습니다 |
| `tags` | 필수 | 아래 [태그](#태그) 참고. 여러 개면 공백으로 구분합니다 (`tags: award conference`) |
| `img` | 선택 | News 목록에서 글 옆에 나오는 썸네일. 템플릿에 빠져 있으므로 직접 추가합니다. 없으면 썸네일 없이 나옵니다 |

- 글쓴이도 글에 등장한다면 `related_members`에 따로 넣어야 그 사람 페이지에 나옵니다.
- 아직 프로필이 없는 사람의 이름도 넣어 둘 수 있습니다. 나중에 같은 `name`으로 프로필이 생기면 자동으로 연결됩니다.

## 본문 작성

본문은 마크다운과 HTML을 섞어 씁니다. 기존 글의 형식을 따르면 됩니다.

```html
<div class="container-fluid">

We participated in the **2026 IEEE ... (ITEC) Asia-Pacific** held at ... from **December 01 to 04, 2026**.

Integrated M.S./Ph.D. student <a href="{{site.url}}/members/cePark">**Changeun Park**</a> presented a paper titled
<a href="{{site.url}}/publications/2026-online-adaptive/">**Online Adaptive Differentiable Predictive Control ...**</a>.

<div style="text-align: center;">
<img class="img-fluid" src="/static/posts/2026-12-04-ITEC-AP.jpg" style="width: 60%; height: auto;">
</div>

</div>
```

- 멤버 링크: `{{site.url}}/members/<ID>`
- 논문 링크: `{{site.url}}/publications/<논문 파일 이름>/`. 학회 발표 글에서는 발표한 논문을 링크합니다. 논문이 아직 등록되지 않았다면 먼저 등록합니다 ([05장](05-publications.md)).
- 사진 크기는 `width: 60%`처럼 비율로 정합니다.
- 사진 파일은 올리기 전에 크기를 줄입니다. 원본 그대로(수 MB) 올리면 페이지가 느려지고 저장소가 커집니다. 휴대폰 사진에는 촬영 위치(GPS)가 들어 있을 수 있으므로 함께 지웁니다. ImageMagick이 있으면 `magick 원본.jpg -auto-orient -resize 1600x -strip -quality 85 결과.jpg`로 둘 다 처리됩니다.
- 사진을 감싸는 `<div>`, `<img>`, `</div>`는 각각 다른 줄에 씁니다. 한 줄에 모두 쓰면 화면에 `</div>`라는 글자가 나오고 배치가 깨집니다. 여러 장을 2열로 놓는 예시는 `_posts/2026-12-22-Jeju-Workshop.md`에 있습니다.

## 태그

| 태그 | 쓰는 경우 |
|---|---|
| `award` | 수상 |
| `conference` | 학회 참석 |
| `talk` | 초청 세미나, 연구실 주관 또는 참석 학술 행사 |
| `publication` | 학회, 저널 논문 채택 |
| `service` | 보직, 위원회 등 |
| `media` | 언론 보도 |
| `life` | 연구실 일상 |

기준은 `_tags/_which_tag_should_I_use.md`에 있습니다.

같은 학회에서 수상도 했다면 기존에는 학회 참석 글(`conference`)과 수상 글(`award conference`)을 따로 썼습니다 (예: `2026-07-03-ICROS.md`, `2026-07-03-ICROS-Award.md`).

**새 태그를 만들려면** `_tags/<태그>.md`를 추가합니다. 이 파일이 있어야 태그 페이지(`/tags/<태그>/`)가 생기고 News 페이지의 태그 목록에 나옵니다.

```yaml
---
layout: tags
tag-name: award
priority: 2
---
```

## 알아둘 동작

- **[New] 표시**는 글 날짜로부터 30일 동안 붙습니다. 사이트가 다시 빌드될 때 계산되므로, 30일이 지나도 그 사이 배포가 없었다면 남아 있습니다.
- **날짜가 미래인 글은 게시되지 않습니다.** 그 날짜가 지난 뒤 다시 배포해야 나옵니다. GitHub의 빌드 시각은 UTC 기준이라, 오늘 날짜의 글을 한국 시간 오전 9시 전에 배포하면 빠질 수 있습니다. 안 보이면 오전 9시 이후에 다시 배포합니다.
- 파일 이름 앞에 `_`를 붙이거나 `published: False`로 하면 숨겨집니다.
- RSS 피드(`/news.xml`)는 최근 글 20개로 자동 생성됩니다.
