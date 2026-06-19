---
draft: false
---

# CI/CD

## 개요

CI/CD는 소프트웨어 변경사항을 자동으로 테스트·빌드·배포하는 실천 방법이자 파이프라인 체계다.

- **CI (Continuous Integration)**: 코드 변경 시 자동으로 빌드·테스트를 실행해 통합 결함을 조기 발견
- **CD (Continuous Delivery)**: CI를 통과한 아티팩트를 언제든 릴리스 가능한 상태로 유지
- **CD (Continuous Deployment)**: 승인 없이 프로덕션까지 완전 자동 배포

세 단계를 합쳐 "CI/CD 파이프라인"이라 부르며, 팀이 하루에 수십~수백 번 안전하게 배포할 수 있는 기반이 된다.

## CI/CD가 해결하는 문제

- 수동 배포의 인적 오류 — 스크립트 실수, 환경 변수 누락
- "내 환경에서는 됩니다" — 환경 불일치를 표준화된 컨테이너로 해결
- 긴 통합 주기 — 작은 단위로 자주 머지해 충돌 최소화
- 느린 피드백 루프 — Push 후 수 분 내에 테스트 결과 확인

## 파이프라인 단계

전형적인 파이프라인 흐름:

```
코드 Push
  → 트리거 (PR 오픈, 브랜치 Push)
    → 정적 분석 (Lint, Type Check)
      → 단위 테스트 (Unit Test)
        → 통합 테스트 (Integration Test)
          → 빌드 (Build / Docker Image)
            → 스테이징 배포 (Staging Deploy)
              → E2E 테스트
                → 프로덕션 배포 (Production Deploy)
```

각 단계가 실패하면 후속 단계는 실행되지 않는다.

## 주요 도구 비교

| 도구 | 특징 | 적합한 상황 |
|------|------|------------|
| [[GitHub Actions]] | GitHub 네이티브, YAML 워크플로우, 광범위한 마켓플레이스 | GitHub 기반 프로젝트 |
| GitLab CI/CD | GitLab 내장, 강력한 모노레포 지원 | GitLab 사용 조직 |
| Jenkins | 자체 호스팅, 플러그인 생태계 방대 | 온프레미스, 고도 커스터마이징 |
| CircleCI | 빠른 설정, 병렬화 우수 | SaaS 선호, 빠른 시작 |
| Tekton | Kubernetes 네이티브 파이프라인 | K8s 중심 인프라 |

## 환경(Environment) 전략

대부분의 팀은 세 환경을 운영한다:

| 환경 | 목적 | 배포 트리거 |
|------|------|------------|
| Development | 개발자 로컬 / 기능 브랜치 테스트 | PR 생성 시 자동 |
| Staging | QA, 제품 검증 | main 브랜치 머지 |
| Production | 실 사용자 트래픽 | 태그 생성 또는 수동 승인 |

Preview 환경([[Vercel]] Preview Deployment 등)을 PR마다 자동 생성하면 스테이징 혼잡 없이 기능별 검증이 가능하다.

## 아티팩트와 레지스트리

빌드 결과물(아티팩트)을 레지스트리에 저장하고 배포 환경이 가져가는 구조:

```
빌드 → Docker Image → Docker Hub / AWS ECR / GitHub Container Registry
빌드 → npm 패키지 → npm registry (라이브러리의 경우)
빌드 → 정적 파일 → S3 / Cloudflare R2 / CDN
```

이미지 태그 전략:
- `latest`: 항상 최신 (프로덕션 사용 비권장)
- `git SHA`: `my-app:abc1234` — 정확한 버전 추적
- Semver: `my-app:1.4.2` — 릴리스 관리

## 시크릿 관리

파이프라인에서 API 키, DB 비밀번호 등 민감 정보를 다루는 원칙:

- **절대 코드에 하드코딩 금지**
- CI 플랫폼의 시크릿 저장소 사용 (GitHub Secrets, GitLab Variables)
- 런타임에 환경 변수로 주입: `${{ secrets.DATABASE_URL }}`
- 장기적으로는 HashiCorp Vault, AWS Secrets Manager 도입

## 배포 전략

### Blue-Green 배포
- Blue(현재 프로덕션)와 Green(새 버전) 두 환경 운영
- 트래픽을 Green으로 전환 → 문제 시 Blue로 즉시 롤백
- 다운타임 없는 배포 가능

### Canary 배포
- 새 버전을 일부 트래픽(예: 5%)에만 먼저 노출
- 오류율·지연시간 모니터링 후 점진적으로 100%로 확대
- 실패 시 해당 비율만 롤백

### Rolling 배포
- 인스턴스를 순서대로 하나씩 새 버전으로 교체
- [[Kubernetes]] Deployment의 기본 전략
- 구버전과 신버전이 동시에 운영되는 구간 존재

## 모노레포에서의 CI/CD

대형 모노레포는 변경된 패키지만 빌드·테스트해야 효율적이다:

- **Turborepo**: 변경 감지 + 원격 캐시 → [[Vercel]] 네이티브 지원
- **Nx**: 영향 분석(affected commands)으로 필요한 앱만 CI 실행
- **GitHub Actions의 `paths` 필터**: 특정 경로 변경 시만 워크플로우 실행

```yaml
on:
  push:
    paths:
      - 'apps/api/**'
      - 'packages/shared/**'
```

## 품질 게이트 (Quality Gates)

배포 전 자동으로 검증하는 기준:

- 테스트 커버리지 임계값 (예: 80% 이상)
- 코드 스멜·복잡도 (SonarQube)
- 보안 취약점 스캔 (Snyk, Trivy)
- 번들 크기 예산 (Bundlesize)
- 성능 예산 (Lighthouse CI)

## DORA 메트릭

DevOps 팀 성과를 측정하는 4가지 지표:

| 메트릭 | 설명 | 엘리트 수준 |
|--------|------|------------|
| 배포 빈도 | 프로덕션 배포 횟수 | 하루 여러 번 |
| 변경 리드 타임 | 커밋 → 프로덕션 소요 시간 | 1시간 미만 |
| 변경 실패율 | 배포 후 롤백·핫픽스 비율 | 5% 미만 |
| 복구 시간 (MTTR) | 장애 감지 → 복구 시간 | 1시간 미만 |

## 관련 노트

- [[GitHub Actions]] — 가장 널리 쓰이는 CI/CD 구현체
- [[Docker]] — 파이프라인 환경 표준화, 아티팩트 컨테이너화
- [[Kubernetes]] — 프로덕션 오케스트레이션, Rolling/Canary 배포
- [[Vercel]] — 프론트엔드 특화 CD, Preview 배포
- [[Next.js Deployment]] — Next.js 앱 CI/CD 구성
- [[Infrastructure as Code]] — 인프라 변경도 파이프라인으로 관리
- [[AWS]] — CodePipeline, CodeDeploy 등 AWS 네이티브 CI/CD
