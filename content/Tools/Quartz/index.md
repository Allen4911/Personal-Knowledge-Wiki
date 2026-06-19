---
title: Quartz
tags:
  - Tools
  - Static Site Generator
  - PKM
  - Publishing
draft: false
---

# Quartz

> 마크다운 Vault를 웹 위키로 바꾸는 정적 사이트 생성기 — Obsidian 노트를 그대로 퍼블리싱한다.

관련 개념: [[Obsidian]] · [[Personal Wiki]] · [[Knowledge Graph]] · [[PKM Workflow]] · [[Git]]

---

## 1. 개요

**Quartz**는 마크다운 파일 폴더를 인터랙티브한 정적 웹사이트로 변환하는 오픈소스 도구다. [[Obsidian]]의 `[[wikilink]]` 문법, 백링크, 그래프 뷰를 웹에서도 그대로 사용할 수 있도록 렌더링해 준다.

- Hugo 기반에서 v4부터 **독자적 빌드 시스템**으로 전환
- Node.js + TypeScript로 구성
- `npx quartz build`로 빌드, GitHub Pages/Cloudflare Pages에 무료 배포 가능

---

## 2. 동작 원리

```
content/ (마크다운 파일)
    ↓ npx quartz build
public/ (정적 HTML/CSS/JS)
    ↓ git push / deploy
웹사이트 (검색·그래프·백링크 포함)
```

Quartz는 마크다운의 frontmatter를 읽어 메타데이터를 추출하고, `[[링크]]`를 HTML `<a>` 태그로 변환하며, 전체 노트 그래프를 JavaScript로 렌더링한다.

---

## 3. 핵심 파일 구조

```
quartz/
├── quartz.config.ts   # 사이트 설정 (이름, 색상, 플러그인)
├── quartz.layout.ts   # 레이아웃 구성 (헤더, 사이드바, 푸터)
content/               # 마크다운 노트 폴더
public/                # 빌드 결과물 (배포 대상)
```

### quartz.config.ts 주요 설정

```typescript
const config: QuartzConfig = {
  configuration: {
    pageTitle: "내 지식 위키",
    enableSPA: true,
    enablePopovers: true,
    locale: "ko-KR",
    baseUrl: "wiki.example.com",
    theme: {
      typography: { header: "Pretendard", body: "Noto Sans KR" },
      colors: {
        lightMode: { light: "#faf8f8", dark: "#282828" },
        darkMode:  { light: "#161618", dark: "#ebdbb2" },
      },
    },
  },
  plugins: { /* ... */ },
}
```

---

## 4. 주요 기능

### 4.1 Wikilink 렌더링

`[[노트 이름]]` → HTML 링크로 자동 변환. 존재하지 않는 링크는 시각적으로 구분되어 표시.

### 4.2 Backlink 패널

각 페이지 하단에 "이 페이지를 언급하는 노트" 목록 자동 생성. [[Obsidian]] 백링크와 동일한 경험을 웹에서 제공.

### 4.3 Graph View

전체 노트 연결 관계를 인터랙티브 그래프로 시각화. 로컬 그래프(현재 노트 기준)와 전체 그래프 모두 지원.

### 4.4 전문 검색 (Full-text Search)

Flexsearch 기반의 클라이언트 사이드 검색. 서버 없이 정적 파일만으로 빠른 검색 제공.

### 4.5 Callout / Admonition

```markdown
> [!NOTE] 참고
> Quartz는 Obsidian의 callout 문법을 그대로 지원한다.
```

`NOTE`, `WARNING`, `TIP`, `IMPORTANT` 등 다양한 타입.

### 4.6 LaTeX 수식

`$인라인 수식$`, `$$블록 수식$$` → KaTeX로 렌더링.

---

## 5. 플러그인 시스템

Quartz v4는 **Transformer → Filter → Emitter** 파이프라인 구조:

| 단계 | 역할 | 예시 |
|------|------|------|
| Transformer | 마크다운 파싱·변환 | FrontMatter, ObsidianFlavoredMarkdown |
| Filter | 발행할 노트 필터링 | RemoveDrafts (draft:true 제외) |
| Emitter | 출력 파일 생성 | ContentPage, AliasRedirects, Graph |

`quartz.config.ts`에서 플러그인 목록을 직접 조합해 파이프라인 구성.

---

## 6. 배포 방법

### GitHub Pages (가장 일반적)

```bash
# 저장소 GitHub Actions 워크플로 설정 후
git push origin main
# → 자동 빌드 + pages 배포
```

### Cloudflare Pages

Build command: `npx quartz build`
Output directory: `public`

### 로컬 미리보기

```bash
npx quartz build --serve
# http://localhost:8080 에서 확인
```

---

## 7. Frontmatter 활용

Quartz가 읽는 주요 frontmatter 필드:

| 필드 | 역할 |
|------|------|
| `title` | 페이지 제목 (없으면 파일명 사용) |
| `tags` | 태그 페이지 자동 생성 |
| `draft: true` | RemoveDrafts 플러그인으로 빌드에서 제외 |
| `aliases` | 대체 URL 자동 리다이렉트 생성 |
| `date` | 생성일 (게시 순서·RSS에 활용) |

---

## 8. [[Obsidian]] + Quartz 조합 워크플로

이 위키의 실제 운영 방식:

1. [[Obsidian]]에서 노트 작성·편집 (로컬)
2. `content/` 폴더를 [[Git]] 저장소로 관리
3. `git push` → GitHub Actions가 Quartz 빌드 자동 실행
4. 정적 파일이 GitHub Pages에 배포 → 웹 공개

---

## 9. 한계

- 동적 기능(댓글, 실시간 업데이트) 없음 — 정적 사이트의 본질적 제약
- Obsidian Canvas, Excalidraw 등 그래픽 노트는 웹 렌더링 안 됨
- 한글 폰트 기본 제공 안 됨 → `quartz.config.ts`에서 직접 설정 필요
- 빌드 시간: 노트 수가 많아지면 증가

---

## 참고

- [[Obsidian]] — 노트 작성·연결 편집 도구
- [[Personal Wiki]] — 개인 위키 구축 개념
- [[PKM Workflow]] — 전체 지식 관리 흐름
- [[Knowledge Graph]] — 노트 간 연결 시각화
- [[Git]] — 버전 관리 및 배포 트리거
