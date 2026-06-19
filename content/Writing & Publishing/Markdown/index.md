---
title: Markdown
date: 2026-06-15
draft: false
tags:
  - markdown
  - writing
  - markup
  - formatting
---

# Markdown

Markdown은 2004년 John Gruber가 만든 경량 마크업 언어다. 일반 텍스트로 서식 있는 문서를 작성하고, HTML이나 PDF로 변환할 수 있다. [[GitHub]], [[Obsidian]], [[Quartz]] 등 대부분의 현대 문서 도구가 기본 지원한다.

## 핵심 문법

### 제목

```markdown
# H1 제목
## H2 제목
### H3 제목
#### H4 제목
```

### 텍스트 강조

```markdown
**굵게**
*기울임*
~~취소선~~
`인라인 코드`
```

### 링크와 이미지

```markdown
[링크 텍스트](https://example.com)
![이미지 alt](./image.png)
[위키링크]([[노트 이름]])   ← Obsidian 등 위키 환경
```

### 목록

```markdown
- 순서 없는 목록
- 항목 2
  - 중첩 항목

1. 순서 있는 목록
2. 항목 2
   1. 중첩 항목
```

### 인용

```markdown
> 인용문
> 여러 줄 가능
>
> > 중첩 인용
```

### 코드 블록

````markdown
```python
def hello():
    print("Hello, World!")
```
````

언어 식별자를 지정하면 구문 강조(Syntax Highlighting)가 적용된다.

### 표

```markdown
| 열 1 | 열 2 | 열 3 |
|------|:----:|-----:|
| 좌정렬 | 중앙 | 우정렬 |
| 데이터 | 데이터 | 데이터 |
```

### 구분선

```markdown
---
```

### 체크박스 (작업 목록)

```markdown
- [x] 완료된 항목
- [ ] 미완료 항목
```

## Markdown 표준과 방언

Markdown에는 통일된 단일 표준이 없어 플랫폼마다 지원 범위가 다르다.

| 방언 | 주요 추가 기능 | 사용 환경 |
|------|--------------|----------|
| **CommonMark** | 엄격한 명세로 파서 일관성 확보 | 범용 기준 |
| **GitHub Flavored Markdown (GFM)** | 표, 체크박스, 자동 링크, strikethrough | [[GitHub]] |
| **Obsidian Markdown** | 위키링크 `[[]]`, callout, 임베드 | [[Obsidian]] |
| **MDX** | Markdown 내 JSX 컴포넌트 사용 | React 문서 사이트 |

## 확장 기능

### Frontmatter (YAML)
Markdown 파일 최상단에 메타데이터를 정의하는 표준 관행이다.

```yaml
---
title: 내 노트 제목
date: 2026-06-15
draft: false
tags:
  - markdown
  - writing
---
```

[[Quartz]], [[Obsidian]], Jekyll, Hugo 등이 이 메타데이터를 파싱해 정렬·필터링에 활용한다.

### Callout (경고 블록)

[[Obsidian]]과 [[Quartz]]에서 지원하는 시각적 강조 블록:

```markdown
> [!NOTE]
> 보충 정보

> [!WARNING]
> 주의 사항

> [!TIP]
> 유용한 팁
```

### Mermaid 다이어그램

[[Marp]], [[Obsidian]], [[GitHub]] 등에서 Markdown 내 다이어그램 렌더링을 지원한다.

```mermaid
graph LR
    A[작성] --> B[커밋]
    B --> C[빌드]
    C --> D[발행]
```

## 도구 생태계

### 편집기

| 도구 | 특징 |
|------|------|
| [[Obsidian]] | 로컬 기반, 위키링크, 플러그인 생태계 |
| [[VS Code]] | 확장 풍부, 개발자 친화적 |
| Typora | WYSIWYG 편집, 간편한 UI |
| iA Writer | 집중 글쓰기 환경 |

### 변환 및 퍼블리시

| 도구 | 용도 |
|------|------|
| [[Quartz]] | Obsidian 노트 → 정적 사이트 |
| Pandoc | Markdown → PDF, DOCX, HTML 등 다양한 포맷 변환 |
| [[Marp]] | Markdown → 프레젠테이션 슬라이드 |
| Hugo / Jekyll | Markdown → 블로그/사이트 |

### Lint 및 검사

- **markdownlint**: 문법 규칙 검사 (빈 줄, 헤딩 레벨, 일관성)
- **Vale**: 스타일 가이드 기반 문체 검사
- **Prettier**: 자동 포맷팅 (테이블 정렬 등)

## [[Git]]과 함께 사용하기

Markdown은 일반 텍스트이므로 [[Git]] 버전 관리와 궁합이 완벽하다.

```bash
# 문서 변경 이력 확인
git log --oneline docs/api-reference.md

# 두 버전 차이 비교
git diff HEAD~1 docs/api-reference.md
```

바이너리 포맷(Word, PDF)은 diff가 불가능하지만 Markdown은 줄 단위 변경 추적이 가능하다.

## 모범 사례

- **헤딩 계층 지키기**: H1은 문서당 하나, 순서 건너뛰지 않기 (H1 → H3 금지)
- **코드 블록 언어 명시**: ` ```python ` 처럼 언어 태그 항상 포함
- **링크 텍스트 의미있게**: "여기를 클릭" 대신 "설치 가이드 참고"
- **긴 줄 피하기**: 80~120자 권장, Git diff 가독성 향상
- **이미지 alt 텍스트**: 접근성과 SEO를 위해 반드시 작성

## 관련 노트

- [[Obsidian]] — Markdown 기반 노트 앱
- [[Quartz]] — Markdown 정적 사이트 빌더
- [[Marp]] — Markdown 슬라이드 도구
- [[GitHub]] — GFM 지원, README 및 위키
- [[VS Code]] — Markdown 편집 및 미리보기
- [[Git]] — Markdown 파일 버전 관리
- [[Technical Writing]] — Markdown을 활용한 기술 문서 작성
- [[Documentation]] — Markdown 기반 문서 체계
- [[Blog]] — Markdown 기반 블로그 작성
