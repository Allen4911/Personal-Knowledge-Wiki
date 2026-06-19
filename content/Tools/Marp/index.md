---
title: Marp
tags:
  - Tools
  - Markdown
  - Presentation
  - Slide
draft: false
---

# Marp

> 마크다운으로 프레젠테이션을 만드는 도구 — 디자인 툴 없이 텍스트만으로 슬라이드를 작성한다.

관련 개념: [[VS Code]] · [[Markdown]] · [[Marp Slide]] · [[Presentation]] · [[Git]]

---

## 1. 개요

**Marp (Markdown Presentation Ecosystem)**은 마크다운 파일(`.md`)을 슬라이드 프레젠테이션으로 변환하는 오픈소스 도구다. PowerPoint나 Keynote처럼 GUI를 클릭하는 대신, 텍스트 편집만으로 슬라이드를 구성한다.

- 슬라이드 = `.md` 파일 → **버전 관리 가능** ([[Git]]으로 이력 추적)
- HTML / PDF / PPTX 세 가지 형식으로 내보내기
- CSS 테마로 디자인 커스터마이징
- [[VS Code]] 확장(Marp for VS Code)으로 실시간 미리보기

---

## 2. 슬라이드 기본 구조

마크다운 파일 맨 위에 frontmatter로 Marp를 활성화:

```markdown
---
marp: true
theme: default
paginate: true
---

# 첫 번째 슬라이드

내용을 여기에 작성한다.

---

## 두 번째 슬라이드

`---` 구분자가 슬라이드를 나눈다.
```

`---`로 슬라이드를 구분하는 것이 핵심 규칙.

---

## 3. Frontmatter 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `marp` | Marp 활성화 (필수) | `true` |
| `theme` | 테마 선택 | `default`, `gaia`, `uncover` |
| `paginate` | 페이지 번호 표시 | `true` |
| `header` | 모든 슬라이드 상단 텍스트 | `"내 발표"` |
| `footer` | 모든 슬라이드 하단 텍스트 | `"2026-06-15"` |
| `backgroundColor` | 배경색 | `"#ffffff"` |
| `color` | 글자색 | `"#333333"` |
| `size` | 슬라이드 비율 | `16:9`, `4:3` |

슬라이드별 지역 설정은 `<!-- _paginate: false -->` 형식의 HTML 주석으로 오버라이드.

---

## 4. 슬라이드 레이아웃 제어

### 배경 이미지

```markdown
![bg](이미지.jpg)           # 슬라이드 전체 배경
![bg left:40%](이미지.jpg)  # 왼쪽 40% 영역에 배경
![bg right](이미지.jpg)     # 오른쪽 절반에 배경
```

### 텍스트 정렬 (HTML 주석)

```markdown
<!-- class: lead -->   # 가운데 정렬 (제목 슬라이드용)
<!-- class: invert --> # 색상 반전
```

### 컬럼 레이아웃

CSS 커스터마이징이나 `columns` 디렉티브 활용:

```markdown
<div class="columns">
<div>

## 왼쪽 내용

텍스트

</div>
<div>

## 오른쪽 내용

텍스트

</div>
</div>
```

---

## 5. 내장 테마

### default

흰 배경·검정 글자. 심플하고 범용적. 발표·문서화 모두 무난.

### gaia

어두운 배경에 밝은 텍스트. 임팩트 있는 발표용.

### uncover

미니멀 스타일. 여백이 많고 콘텐츠 집중.

### 커스텀 테마

CSS 파일 직접 작성 후 frontmatter에서 참조:

```css
/* my-theme.css */
section {
  background: #1a1a2e;
  color: #e0e0e0;
  font-family: 'Pretendard', sans-serif;
}

h1 { color: #6c63ff; }
```

```markdown
---
marp: true
theme: my-theme
---
```

---

## 6. [[VS Code]] 확장: Marp for VS Code

**Marp for VS Code** 확장을 설치하면:

- 마크다운 편집 중 실시간 슬라이드 미리보기
- 명령 팔레트에서 `Marp: Export Slide Deck` 실행 → HTML/PDF/PPTX 저장
- 저장 시 자동 내보내기 설정 가능

```json
// settings.json
{
  "markdown.marp.enableHtml": true,
  "markdown.marp.exportType": "pdf"
}
```

---

## 7. CLI 사용법 (Marp CLI)

[[VS Code]] 없이 터미널에서 직접 변환:

```bash
# 설치
npm install -g @marp-team/marp-cli

# HTML로 변환
marp slide.md

# PDF로 변환
marp --pdf slide.md

# PPTX로 변환
marp --pptx slide.md

# 서버 실행 (실시간 미리보기)
marp -s .

# 테마 파일 지정
marp --theme my-theme.css slide.md
```

---

## 8. 수식·코드 하이라이팅

### 수식 (KaTeX)

```markdown
인라인: $E = mc^2$

블록:
$$
\sum_{i=1}^{n} x_i = \bar{x} \cdot n
$$
```

### 코드 블록

````markdown
```python
def hello(name: str) -> str:
    return f"Hello, {name}!"
```
````

언어 지정 시 구문 강조 자동 적용.

---

## 9. 실전 활용 사례

| 용도 | 방법 |
|------|------|
| 기술 발표 | 코드 블록 + 미니멀 테마 |
| 강의 자료 | paginate + header/footer |
| 제안서 | 배경 이미지 + 커스텀 테마 |
| 문서 대체 | HTML 내보내기 → 웹 공유 |
| 팀 공유 | [[Git]] 저장소 → 버전 관리·협업 |

[[Git]]으로 슬라이드 버전을 관리하면 발표 이력을 추적하고 팀원과 협업할 수 있다.

---

## 10. 장단점

### 장점

- 텍스트 기반 → [[Git]] 버전 관리, diff 가능
- 마크다운 학습 곡선 낮음
- HTML/PDF/PPTX 동시 지원
- CI/CD 파이프라인에서 자동 슬라이드 생성 가능

### 단점

- 복잡한 레이아웃(자유 배치, 애니메이션)은 제한적
- CSS 없이는 디자인 커스터마이징 어려움
- 실시간 협업 불가 (파일 기반)

---

## 참고

- [[VS Code]] — Marp for VS Code 확장 사용 환경
- [[Marp Slide]] — Marp 슬라이드 실전 예시·템플릿
- [[Presentation]] — 발표 전략·구성 방법
- [[Markdown]] — Marp의 기반 문법
- [[Git]] — 슬라이드 파일 버전 관리
