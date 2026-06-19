---
title: Documentation
date: 2026-06-15
draft: false
tags:
  - writing
  - documentation
  - software
  - technical
---

# Documentation

소프트웨어 문서화(Documentation)는 코드, 시스템, API, 프로세스를 글로 설명하는 행위다. 좋은 문서는 팀의 생산성을 높이고, 신규 멤버의 온보딩을 단축시키며, 코드 못지않은 핵심 자산이 된다.

## 문서의 종류

### 사용자 문서 (User Documentation)
최종 사용자를 대상으로 제품 사용법을 설명한다.
- **빠른 시작 가이드 (Quick Start)**: 핵심 기능만 추려 빠르게 시작하게 함
- **튜토리얼 (Tutorial)**: 단계별 학습 목적, 결과물이 명확
- **How-to Guide**: 특정 목표 달성을 위한 실용적 절차
- **Reference**: API 레퍼런스, 옵션 목록 등 완전한 명세

### 개발자 문서 (Developer Documentation)
- **API 문서**: 엔드포인트, 파라미터, 응답 형식, 인증 방법
- **아키텍처 문서**: 시스템 구조, 컴포넌트 관계, 설계 결정 근거
- **코드 주석**: 함수·클래스의 목적, 파라미터, 반환값
- **CHANGELOG**: 버전별 변경 사항 기록

### 내부 문서 (Internal Documentation)
- **온보딩 가이드**: 신규 팀원을 위한 환경 설정, 워크플로우
- **런북 (Runbook)**: 운영 절차, 장애 대응 방법
- **ADR (Architecture Decision Record)**: 설계 결정과 그 이유를 기록

## Diátaxis 프레임워크

소프트웨어 문서 설계에 널리 쓰이는 4분면 체계다.

```
            학습 지향 ←————————→ 작업 지향
실용       Tutorial          How-to Guide
이론       Explanation       Reference
```

| 유형 | 목적 | 핵심 특성 |
|------|------|-----------|
| Tutorial | 배우기 | 실습 중심, 결과 보장 |
| How-to | 문제 해결 | 목표 달성 절차 |
| Reference | 정보 조회 | 완전하고 정확한 명세 |
| Explanation | 이해 | 배경, 맥락, 설계 이유 |

## README 잘 쓰기

README는 프로젝트의 첫인상이다. [[GitHub]] 저장소 방문자가 가장 먼저 보는 문서.

### 필수 섹션

```markdown
# 프로젝트 이름

한 줄 설명

## 설치

## 빠른 시작

## 사용법

## 기여 방법

## 라이선스
```

### 좋은 README의 특징
- 설치부터 첫 실행까지 5분 안에 가능하게
- 코드 예시는 복사해서 바로 실행 가능해야 함
- 전제 조건(환경, 버전)을 명확히 명시

## API 문서 작성

### OpenAPI(Swagger) 명세 예시

```yaml
openapi: 3.0.0
info:
  title: Sample API
  version: 1.0.0
paths:
  /users/{id}:
    get:
      summary: 사용자 조회
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 성공
        '404':
          description: 사용자 없음
```

## 문서 작성 도구

- **[[Markdown]]**: 가장 널리 쓰이는 경량 마크업. [[GitHub]], [[Obsidian]], 대부분의 문서 플랫폼 지원
- **[[Quartz]]**: Markdown 기반 정적 사이트 생성기. 기술 위키·개인 문서 사이트로 적합
- **Docusaurus**: Meta가 만든 문서 사이트 프레임워크. 버전 관리, i18n 지원
- **MkDocs**: Python 기반. Material 테마가 유명
- **Confluence**: 팀 내부 문서에 많이 쓰이는 위키 플랫폼
- **Notion**: 비기술직 협업 문서에 적합

## 문서 관리 모범 사례

### 코드와 함께 관리
문서를 별도 위키가 아닌 코드 저장소([[Git]])에 함께 보관하면, 코드 변경 시 문서도 같이 업데이트하기 쉽다.

```
project/
├── src/
├── tests/
└── docs/
    ├── getting-started.md
    ├── api-reference.md
    └── architecture.md
```

### Docs as Code
- 문서를 코드처럼 버전 관리 ([[Git]])
- PR 리뷰 프로세스에 문서 포함
- CI/CD로 문서 빌드·배포 자동화 ([[GitHub Actions]])
- Lint 도구로 문서 품질 자동 검사 (Vale, markdownlint)

### 문서 부패(Documentation Rot) 방지
- 오래된 문서는 없는 것보다 나쁘다 (잘못된 정보 제공)
- 주기적인 문서 감사 일정 수립
- 코드 리뷰 체크리스트에 "문서 업데이트 필요 여부" 포함

## AI를 활용한 문서화

[[AI Coding Assistant]]를 활용하면 코드에서 문서를 자동 생성하거나, 기존 문서의 빈틈을 찾아낼 수 있다.

```python
def calculate_checksum(data: bytes, algorithm: str = "sha256") -> str:
    """
    주어진 데이터의 체크섬을 계산한다.

    Args:
        data: 체크섬을 계산할 바이트 데이터
        algorithm: 해시 알고리즘 이름 (기본값: sha256)

    Returns:
        16진수 문자열 형태의 체크섬

    Raises:
        ValueError: 지원하지 않는 알고리즘 지정 시
    """
```

## 관련 노트

- [[Technical Writing]] — 기술 문서 작성의 원칙과 스타일
- [[Markdown]] — 문서 작성 마크업 언어
- [[Git]] — 문서 버전 관리
- [[GitHub]] — README 및 위키 호스팅
- [[GitHub Actions]] — 문서 빌드·배포 자동화
- [[Quartz]] — Markdown 기반 문서 사이트 생성
- [[Obsidian]] — 로컬 Markdown 문서 관리
- [[AI Coding Assistant]] — AI 보조 문서 생성
