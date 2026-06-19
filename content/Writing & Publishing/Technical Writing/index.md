---
title: Technical Writing
date: 2026-06-15
draft: false
tags:
  - writing
  - technical
  - communication
  - documentation
---

# Technical Writing

기술 문서 작성(Technical Writing)은 복잡한 기술 정보를 특정 독자가 이해하고 행동할 수 있도록 명확하게 전달하는 글쓰기 분야다. 코딩과 마찬가지로 독자를 위한 설계가 핵심이다.

## 핵심 원칙

### 1. 독자 중심 (Audience First)
글을 쓰기 전에 반드시 물어야 할 질문:
- **누가 읽는가?** (입문자 / 숙련 개발자 / 비기술직 관리자)
- **무엇을 알고 싶은가?** (개념 이해 / 문제 해결 / 레퍼런스 조회)
- **어떤 환경에서 읽는가?** (빠른 스캔 / 깊이 있는 학습)

독자 수준에 따라 전문 용어 사용과 설명 깊이를 조절해야 한다.

### 2. 명확성 (Clarity)
- 한 문장에 한 가지 아이디어만
- 능동태 선호 (수동태는 행위자를 숨김)
- 모호한 대명사 피하기

```
✗ "이것을 실행하면 그것이 생성된다."
✓ "install 명령을 실행하면 node_modules 디렉토리가 생성된다."
```

### 3. 간결성 (Conciseness)
독자의 시간은 소중하다. 필요 없는 단어는 제거한다.

```
✗ "다음과 같은 방법으로 설치를 진행할 수 있다."
✓ "다음과 같이 설치한다."
```

**자주 쓰는 군더더기**:
- "~라는 점을 유의하기 바란다" → 삭제하거나 경고 블록으로
- "~할 수 있다" → "~한다"로 직접 표현
- "기본적으로", "일반적으로" → 대부분 삭제 가능

### 4. 일관성 (Consistency)
동일한 개념은 동일한 용어로. 같은 문서에서 "설정"과 "설정값"을 혼용하지 않는다.

**용어 사전(Glossary)**을 만들어 팀 전체가 공유하면 효과적이다.

### 5. 정확성 (Accuracy)
- 코드 예시는 반드시 실행 테스트
- 버전 정보 명시 (v2.3.1 기준 등)
- 스크린샷은 최신 UI 반영

## 기술 문서 스타일 가이드

주요 기업들은 자체 스타일 가이드를 공개한다. 참고 기준으로 활용하면 좋다.

| 스타일 가이드 | 운영 | 특징 |
|--------------|------|------|
| Google Developer Documentation Style Guide | Google | 웹 개발자 대상, 현대적 스타일 |
| Microsoft Writing Style Guide | Microsoft | UI 문서, 포용적 언어 |
| Apple Style Guide | Apple | macOS/iOS 생태계 |
| Divio Documentation System | Divio | Diátaxis 원형 |

## 구조 잡기: 역피라미드 원칙

독자는 처음부터 끝까지 읽지 않는다. 중요한 정보를 앞에 배치한다.

```
[핵심 결론 / 가장 중요한 정보]
        ↓
[배경 및 맥락]
        ↓
[세부 사항 및 보충 정보]
```

## 절차 문서 (Procedural Writing) 작성법

단계별 절차를 설명할 때의 규칙:

1. **동사로 시작**: 각 단계는 행동으로 시작한다
   - ✗ "다음으로 config 파일을 열어야 한다"
   - ✓ "config.yml 파일을 연다"

2. **단계 하나에 행동 하나**: 여러 행동을 한 단계에 묶지 않는다

3. **결과 명시**: 독자가 올바르게 수행했는지 확인할 수 있도록
   ```
   3. `npm install`을 실행한다.
      → 설치가 완료되면 "added N packages" 메시지가 출력된다.
   ```

4. **전제 조건 먼저**: 필요한 권한, 설치된 도구, 환경 변수를 단계 진행 전에 명시

## 코드 예시 작성 원칙

```python
# 좋은 코드 예시의 특성:
# 1. 복사해서 바로 실행 가능
# 2. 불필요한 코드 없음 (최소 재현 예시)
# 3. 예상 출력 포함

import hashlib

data = b"hello world"
checksum = hashlib.sha256(data).hexdigest()
print(checksum)
# 출력: b94d27b9934d3e08a52e52d7da7dabfac484efe04294e576...
```

- 언어 명시: ````python`, ````bash`, ````yaml`
- 실행 불가능한 플레이스홀더는 명확히 표시: `<your-api-key>`
- 긴 출력은 `...`으로 생략하고 명시

## 경고·주의·팁 블록

독자의 주의를 끌어야 할 때 시각적 블록을 사용한다.

```markdown
> [!NOTE]
> 일반적인 보충 정보. 알면 좋지만 놓쳐도 무방.

> [!WARNING]
> 놓치면 오작동할 수 있는 정보.

> [!DANGER]
> 데이터 손실이나 보안 위험을 초래할 수 있는 행동.
```

[[Obsidian]]과 [[Quartz]]는 이러한 callout 블록을 렌더링으로 지원한다.

## AI 보조 기술 문서 작성

[[Prompt Engineering]]을 잘 활용하면:
- 초안 작성 속도 향상
- 어조와 난이도 일관성 유지
- 빠진 섹션 탐지

**주의**: AI 생성 코드 예시는 반드시 직접 실행 테스트 필요.

```
프롬프트 예시:
"다음 함수의 API 문서를 작성해줘. 독자는 Python 중급자이고,
Google Developer Documentation Style Guide 스타일로.
파라미터, 반환값, 예외, 사용 예시를 포함할 것."
```

## 문서 품질 검사 도구

- **Vale**: Markdown/HTML 문서 Linter. 스타일 가이드 규칙 자동 적용
- **markdownlint**: [[Markdown]] 문법 및 스타일 검사
- **Grammarly**: 영문 문법·가독성 검사
- **Hemingway Editor**: 문장 복잡도 분석, 수동태 탐지

## 관련 노트

- [[Documentation]] — 소프트웨어 문서화 종류 및 체계
- [[Blog]] — 기술 블로그 작성법
- [[Markdown]] — 기술 문서 작성 마크업
- [[Obsidian]] — 로컬 문서 작성 환경
- [[Quartz]] — 문서 사이트 퍼블리시
- [[Prompt Engineering]] — AI 보조 문서 작성
- [[Second Brain]] — 지식 축적과 문서 시스템 연결
