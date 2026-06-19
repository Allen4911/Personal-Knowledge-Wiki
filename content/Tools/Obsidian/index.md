---
title: Obsidian
tags:
  - Tools
  - PKM
  - Markdown
  - Knowledge Management
draft: false
---

# Obsidian

> 로컬 파일 기반 마크다운 PKM 도구 — 폴더가 아닌 링크로 지식을 연결한다.

관련 개념: [[Note Taking]] · [[PKM Workflow]] · [[Personal Wiki]] · [[Second Brain]] · [[Zettelkasten]] · [[Quartz]]

---

## 1. 개요

**Obsidian**은 마크다운 파일을 로컬에 저장하면서 노트 간 **양방향 링크(Backlink)**와 **그래프 뷰**로 지식 네트워크를 구축하는 PKM 도구다. 모든 데이터가 사용자 컴퓨터에 `.md` 파일로 존재하므로 서비스 종료나 데이터 유출 걱정 없이 장기 사용이 가능하다.

핵심 철학: **연결이 없는 노트는 죽은 노트다.**

---

## 2. 핵심 개념

### 2.1 Vault (볼트)

Obsidian에서 작업 공간의 단위. 하나의 폴더가 Vault가 된다. 모든 설정, 플러그인, 노트가 이 폴더 안에 존재한다.

- `.obsidian/` 폴더에 설정 저장
- 여러 Vault를 목적별로 분리 가능 (업무 / 개인 / 프로젝트)

### 2.2 Internal Link (내부 링크)

`[[노트 이름]]` 문법으로 다른 노트를 연결. 링크 대상이 없으면 자동으로 미생성 노트(dangling link)로 표시된다.

```markdown
[[Zettelkasten]]           # 기본 링크
[[Zettelkasten|제텔카스텐]]  # 표시 텍스트 변경
[[Zettelkasten#원자적 노트]] # 특정 섹션 링크
```

### 2.3 Backlink (백링크)

어떤 노트가 현재 노트를 링크하는지 자동으로 추적한다. 사이드 패널에서 **"이 노트를 언급한 노트 목록"**을 확인할 수 있어 아이디어 간 관계를 역방향으로 탐색할 수 있다.

[[Knowledge Graph]]의 핵심 원리.

### 2.4 Graph View (그래프 뷰)

모든 노트와 링크를 시각화한 인터랙티브 그래프. 연결이 많은 노트(허브)를 파악하고, 고립된 노트를 발견하는 데 유용하다.

---

## 3. 주요 기능

### 3.1 Canvas

노트, 이미지, 웹 링크를 자유롭게 배치하는 무한 화이트보드. 아이디어 매핑과 프로젝트 시각화에 활용.

### 3.2 Templates (템플릿)

`{{title}}`, `{{date}}` 등 변수를 포함한 노트 템플릿을 미리 정의. 일관된 구조의 노트를 빠르게 생성.

### 3.3 Tags (태그)

`#태그명`으로 노트를 분류. 중첩 태그(`#AI/LLM`)로 계층 분류 가능. 태그 패널에서 전체 태그 목록과 노트 수를 확인.

### 3.4 Dataview 플러그인

마크다운 내에서 SQL 유사 쿼리로 노트를 동적으로 나열:

```dataview
TABLE tags, date FROM "content/AI"
WHERE draft = false
SORT date DESC
```

### 3.5 Frontmatter (YAML)

노트 상단에 메타데이터 블록:

```yaml
---
title: 노트 제목
tags: [AI, Tool]
draft: false
date: 2026-06-15
---
```

---

## 4. 플러그인 생태계

| 플러그인 | 용도 |
|---------|------|
| Dataview | 노트 데이터베이스화, 동적 목록 |
| Templater | 고급 템플릿 (JS 함수 포함) |
| Calendar | 일간 노트 달력 뷰 |
| Git | 자동 Git 백업 |
| Excalidraw | 손그림 스타일 다이어그램 |
| Kanban | 칸반 보드 뷰 |

커뮤니티 플러그인은 `설정 > 커뮤니티 플러그인`에서 검색·설치.

---

## 5. [[Zettelkasten]] 워크플로와 결합

[[Zettelkasten]] 방식을 Obsidian으로 구현하는 일반적인 흐름:

1. **Fleeting Note**: 아이디어 떠오를 때 빠르게 캡처 (`inbox/` 폴더)
2. **Literature Note**: 책·글에서 핵심 요약 (`sources/` 폴더)
3. **Permanent Note**: 자신의 언어로 재서술, 기존 노트에 링크 (`notes/` 폴더)
4. **Evergreen Note**: 반복 검토·업데이트로 성숙한 지식 단위 형성

[[Second Brain]] 구축의 실천 도구로 가장 많이 활용된다.

---

## 6. [[Quartz]]와 연동 — 위키 퍼블리싱

Obsidian Vault를 [[Quartz]]로 정적 사이트로 변환하면 웹에서 읽을 수 있는 지식 위키가 된다.

- Obsidian: **편집·링크 구축** 도구
- [[Quartz]]: **퍼블리싱·공유** 도구

두 도구의 조합이 이 위키의 기반 스택.

---

## 7. 단점과 한계

- 모바일 앱(iOS/Android)은 기능이 데스크탑 대비 제한적
- 실시간 협업 기능 없음 (동시 편집 불가)
- Sync 기능은 유료 ($8~10/월)
- 대규모 Vault(수천 노트)에서 그래프 뷰 성능 저하

---

## 참고

- [[Note Taking]] — 효과적인 노트 방법론
- [[PKM Workflow]] — 지식 관리 전체 프로세스
- [[Second Brain]] — 디지털 두 번째 뇌 개념
- [[Zettelkasten]] — 원자적 노트 연결 기법
- [[Knowledge Graph]] — 지식 그래프 이론
- [[Quartz]] — Obsidian Vault 퍼블리싱 도구
