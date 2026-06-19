---
title: Marp Slide
date: 2026-06-15
draft: false
tags:
  - marp
  - slide
  - markdown
  - presentation
---

# Marp Slide

Marp(Markdown Presentation Ecosystem)는 [[Markdown]] 문법으로 프레젠테이션 슬라이드를 만드는 오픈소스 도구다. 별도의 GUI 없이 텍스트 파일 하나로 HTML, PDF, PPTX 슬라이드를 생성할 수 있어 개발자와 기술 문서 작성자에게 특히 유용하다. [[Marp]]는 CLI 도구이며, [[VS Code]] 확장을 통해 실시간 미리보기도 지원한다.

## 핵심 개념

### 슬라이드 구분자

마크다운 파일에서 `---`(수평선)으로 슬라이드를 구분한다.

```markdown
---
marp: true
---

# 첫 번째 슬라이드

내용을 여기에 작성한다.

---

# 두 번째 슬라이드

새로운 슬라이드가 시작된다.
```

### Front Matter 설정

파일 최상단의 YAML front matter에서 발표 전체 설정을 정의한다.

```yaml
---
marp: true
theme: default        # default | gaia | uncover
paginate: true        # 페이지 번호 표시
header: "발표 제목"   # 모든 슬라이드 상단 헤더
footer: "2026-06-15" # 모든 슬라이드 하단 푸터
size: 16:9            # 16:9 | 4:3 | A4
---
```

### 슬라이드별 지시어 (Directives)

개별 슬라이드에 HTML 주석 형태로 지시어를 삽입한다.

```markdown
<!-- _class: lead -->
# 이 슬라이드는 lead 스타일 적용

---

<!-- _backgroundColor: #1a1a2e -->
<!-- _color: white -->

# 배경색과 글자색 개별 지정
```

`_`(언더스코어) 접두사는 해당 슬라이드에만 적용하고, 접두사 없이 쓰면 이후 모든 슬라이드에 적용된다.

## 테마 시스템

Marp는 기본 제공 테마 3가지와 커스텀 CSS 테마를 지원한다.

| 테마 | 특징 |
|------|------|
| `default` | 흰 배경, 심플한 스타일 |
| `gaia` | 컬러풀한 배경, 발표용 |
| `uncover` | 어두운 배경, 그라데이션 |

### 커스텀 테마 작성

`custom.css` 파일을 만들고 front matter에 경로를 지정한다.

```yaml
---
marp: true
theme: custom
---
```

```css
/* @theme custom */
section {
  background-color: #0f0f0f;
  color: #e0e0e0;
  font-family: 'Pretendard', sans-serif;
}

section.lead h1 {
  font-size: 3em;
  color: #7eb8f7;
}
```

## 이미지와 레이아웃

### 이미지 크기 조절

마크다운 이미지 문법에 `w:` `h:` 속성을 추가한다.

```markdown
![w:400](image.png)          <!-- 폭 400px -->
![h:300](image.png)          <!-- 높이 300px -->
![w:50%](image.png)          <!-- 폭 50% -->
![bg](image.png)             <!-- 슬라이드 배경으로 사용 -->
![bg left:40%](image.png)    <!-- 왼쪽 40% 영역을 배경으로 -->
```

### 2단 레이아웃

```markdown
<div class="columns">
<div>

## 왼쪽 내용
- 항목 A
- 항목 B

</div>
<div>

## 오른쪽 내용
- 항목 C
- 항목 D

</div>
</div>
```

CSS에서 `.columns`를 grid로 정의하면 2단 레이아웃이 완성된다.

## CLI 사용법

[[Marp]] CLI를 설치하면 터미널에서 직접 변환한다.

```bash
# 설치
npm install -g @marp-team/marp-cli

# HTML로 변환
marp slides.md

# PDF로 변환
marp --pdf slides.md

# PPTX로 변환
marp --pptx slides.md

# 미리보기 서버 실행
marp --preview slides.md

# 커스텀 테마 적용
marp --theme custom.css --pdf slides.md
```

## VS Code 연동

[[VS Code]] Marp 확장(Marp for VS Code)을 설치하면 편집과 미리보기를 나란히 볼 수 있다.

1. 확장 마켓플레이스에서 "Marp for VS Code" 설치
2. `.md` 파일 열고 front matter에 `marp: true` 추가
3. 우측 상단 미리보기 버튼 클릭 또는 `Ctrl+Shift+P` → "Marp: Open Preview"
4. PDF/HTML/PPTX 내보내기: 명령 팔레트 → "Marp: Export Slide Deck"

## Git 기반 버전 관리

Marp 슬라이드는 텍스트 파일이므로 Git으로 버전을 관리할 수 있다. [[Documentation]]이나 [[Technical Writing]] 프로젝트와 동일한 저장소에 슬라이드를 함께 관리하면 문서와 발표 자료의 내용 일관성을 유지하기 쉽다.

```
project/
├── docs/
│   └── README.md
├── slides/
│   ├── intro.md       ← Marp 슬라이드
│   └── deep-dive.md   ← Marp 슬라이드
└── assets/
    └── images/
```

## 실전 팁

- **페이지 번호**: `paginate: true` + `<!-- _paginate: false -->` 조합으로 표지에서만 숨기기
- **수식**: KaTeX 지원으로 `$E=mc^2$` 등 수식 삽입 가능
- **코드 블록**: 언어 지정 시 신택스 하이라이팅 자동 적용
- **발표자 노트**: 슬라이드 구분자 뒤에 HTML 주석 `<!-- 노트 내용 -->` 작성

## 관련 노트

- [[Marp]]
- [[Markdown]]
- [[Presentation]]
- [[VS Code]]
- [[Technical Writing]]
- [[Documentation]]
- [[Content Planning]]
