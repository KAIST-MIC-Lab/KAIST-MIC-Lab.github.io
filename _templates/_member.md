---
# ===== 새 멤버 등록 템플릿 =====
# 1. 이 파일을 _members 폴더에 <ID>.md로 복사한 뒤 복사본을 채웁니다. 이 파일 자체는 고치지 않습니다.
#    ID는 이름 이니셜 + 성입니다. 예: Yejin Jang -> yjJang.md
#    파일 이름이 _로 시작하면 홈페이지에 나오지 않습니다. 맨 앞에 _를 붙이지 마세요.
# 2. [필수] 항목은 모두 채우고, [선택] 항목은 해당 없으면 비워 둡니다.
# 3. 맨 아래 본문의 Education 등을 채우고, 해당 없는 섹션은 지웁니다.
# #으로 시작하는 설명은 홈페이지에 나오지 않으므로 지우지 않아도 됩니다.
# 자세한 설명: directions/02-members.md

layout: members # 수정 금지
group: members # 수정 금지

# ----- 이름 -----
title: Gildong Hong # [필수] 브라우저 탭 제목. name과 같게 적습니다
name: Gildong Hong # [필수] 영문 이름. 논문, 프로젝트, 뉴스에 적는 이름과 철자가 같아야 자동으로 연결됩니다
kr_name: 홍길동 # [선택] 한글 이름
timeline_name: Gildong # [필수] 연혁 타임라인에 표시할 짧은 이름

# ----- 직위 -----
sortdate: [2027-03-01] # [필수] 연구실에 들어온 날짜. 멤버 표시 순서를 정합니다
# name에는 아래 값 중 하나를 철자 그대로 적습니다. 다른 값을 쓰면 멤버 페이지에 나오지 않습니다.
#   Postdoctoral Researcher / Ph.D. Student / Integrated M.S./Ph.D. Student
#   Master's Student / Researcher / Undergraduate Intern
# 직위가 바뀌면 이전 직위의 enddate를 채우고, 바로 아래에 새 직위를 추가합니다.
positions:
  - name: "Master's Student" # [필수]
    startdate: [2027-03-01] # [필수] 시작일
    enddate: [] # 재직(재학) 중이면 [] 그대로 둡니다
subsequent: # 비워 둡니다. 연구실을 나갈 때 진로를 적으면 Alumni로 옮겨집니다

# ----- 사진 -----
image: # [선택] 예: /static/members/yjJang.jpg
altimage: # [선택] 마우스를 올리면 보이는 사진. 따로 없으면 image와 같은 값을 적습니다

# ----- 연락처와 링크 (주소 전체가 아니라 ID만 적습니다) -----
pronouns: # [선택] he/him/his, she/her/hers, they/them/theirs
email: example@kaist.ac.kr # [필수] 홈페이지에 공개됩니다
scholar: # [선택] Google Scholar 프로필 주소에서 user= 뒤의 값. 예: gUHuDJ4AAAAJ
github: # [선택] GitHub ID
linkedin: # [선택] LinkedIn 프로필 주소에서 /in/ 뒤의 값
orcid: # [선택] 예: 0000-0000-0000-0000
researchgate: # [선택] ResearchGate 프로필 주소에서 /profile/ 뒤의 값
iris: # [선택] IRIS 연구자 번호
website: # [선택] 개인 홈페이지. 이 항목은 https://를 포함한 주소 전체를 적습니다
cv: # [선택] PDF를 static/members/에 넣고 경로를 적습니다. 예: /static/members/msRyu.pdf

# ----- 소개 글 [필수] -----
# **굵게**처럼 마크다운을 쓸 수 있습니다. 문단을 나눌 때는 빈 줄을 두 줄 넣습니다.
# 글 안에 큰따옴표(")를 쓰면 페이지가 깨집니다. 작은따옴표(')를 쓰세요.
description: "
**Gildong Hong** received a B.S. degree in Mechanical Engineering from **OO University**, South Korea, in 2027.
Gildong is currently pursuing an M.S. degree at the Cho Chun Shik Graduate School of Mobility, **KAIST**, Daejeon, South Korea, and is a member of the MIC Lab.


Research interests include **keyword 1**, **keyword 2**, and **keyword 3**.
"
---
<div class="row">
<div>

<h3>Education</h3>
<ul>
    <li>March 2027 - Present, M.S. in CCS Graduate School of Mobility, <b>KAIST</b>, South Korea</li>
    <li>March 2023 - February 2027, B.S. in Mechanical Engineering, <b>OO University</b>, South Korea</li>
</ul>

<h3>Professional Experience</h3>
<ul>
    <li>July 2026 - August 2026, Undergraduate Intern, <b>KAIST</b>, South Korea</li>
</ul>

<h3>Grants and Awards</h3>
<ul>
    <li>2026, <b>Award Name</b>, Organization</li>
</ul>

</div>
</div>
