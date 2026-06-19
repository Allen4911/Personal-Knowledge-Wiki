---
draft: false
---

# GitHub Actions

## 개요

GitHub Actions는 GitHub 저장소에 내장된 CI/CD 자동화 플랫폼이다. YAML 파일로 워크플로우를 정의하고, 코드 Push·PR·Issue 생성·스케줄 등 다양한 이벤트에 반응해 자동으로 실행된다. 별도 CI 서버 없이 GitHub 계정만으로 사용할 수 있으며, 퍼블릭 저장소는 무료로 무제한 사용 가능하다.

## 핵심 개념

| 용어 | 설명 |
|------|------|
| **Workflow** | `.github/workflows/*.yml` 파일로 정의하는 자동화 단위 |
| **Event** | 워크플로우를 시작시키는 트리거 (push, pull_request, schedule 등) |
| **Job** | 워크플로우 내 실행 단위, 독립적인 Runner에서 실행됨 |
| **Step** | Job 내의 개별 명령어 또는 Action |
| **Action** | 재사용 가능한 Step 묶음 (GitHub Marketplace에서 공유) |
| **Runner** | Job을 실행하는 가상 머신 (GitHub 호스팅 또는 자체 호스팅) |

## 워크플로우 파일 구조

```yaml
# .github/workflows/ci.yml
name: CI                          # 워크플로우 이름

on:                               # 트리거 정의
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:                              # 전역 환경 변수
  NODE_VERSION: '20'

jobs:
  test:                           # Job 이름
    runs-on: ubuntu-latest        # Runner OS

    steps:
      - name: 코드 체크아웃
        uses: actions/checkout@v4

      - name: Node.js 설정
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: 의존성 설치
        run: npm ci

      - name: 테스트 실행
        run: npm test
```

## 이벤트(Trigger) 종류

```yaml
on:
  push:                        # Push 시
    branches: [main]
    paths: ['src/**', 'package.json']  # 특정 경로 변경 시만
  pull_request:                # PR 생성·업데이트 시
    types: [opened, synchronize, reopened]
  schedule:                    # 크론 스케줄
    - cron: '0 9 * * 1-5'    # 평일 오전 9시 (UTC)
  workflow_dispatch:           # 수동 실행 (UI 버튼)
    inputs:
      environment:
        description: '배포 환경'
        required: true
        default: 'staging'
  release:                     # GitHub Release 생성 시
    types: [published]
```

## Job 간 의존성 및 병렬 실행

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test

  build:
    needs: [lint, test]        # lint, test 완료 후 실행
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build

  deploy:
    needs: build               # build 완료 후 실행
    if: github.ref == 'refs/heads/main'  # main 브랜치만
    runs-on: ubuntu-latest
    steps:
      - run: echo "배포 중..."
```

`lint`와 `test`는 병렬 실행, `build`는 둘 다 완료 후, `deploy`는 `build` 후 순차 실행된다.

## 매트릭스 전략

여러 환경에서 동시 테스트:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: ['18', '20', '22']
      fail-fast: false         # 하나 실패해도 나머지 계속 실행
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

9개 조합(3 OS × 3 Node 버전)이 병렬 실행된다.

## 시크릿과 환경 변수

```yaml
steps:
  - name: Docker 이미지 빌드 및 푸시
    env:
      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}  # 저장소 시크릿
      IMAGE_TAG: ${{ github.sha }}                      # GitHub 내장 변수
    run: |
      echo $DOCKER_PASSWORD | docker login -u myuser --password-stdin
      docker build -t myapp:$IMAGE_TAG .
      docker push myapp:$IMAGE_TAG
```

시크릿 설정 위치:
- **저장소 시크릿**: Settings → Secrets and variables → Actions
- **환경별 시크릿**: 특정 Environment(staging/production)에만 적용
- **조직 시크릿**: 여러 저장소가 공유

## 자주 쓰는 Actions

```yaml
# 코드 체크아웃
- uses: actions/checkout@v4

# 캐시 (node_modules, pip 등)
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}

# 아티팩트 업로드/다운로드 (Job 간 파일 공유)
- uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: dist/

- uses: actions/download-artifact@v4
  with:
    name: build-output

# GitHub Releases 생성
- uses: actions/create-release@v1

# Docker 빌드 및 푸시
- uses: docker/build-push-action@v5
  with:
    push: true
    tags: user/app:latest
```

## 실전 예시: Next.js 배포 파이프라인

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm test -- --coverage

  deploy-vercel:
    needs: ci
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - name: Vercel 배포
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

[[Next.js Deployment]] 전략과 [[Vercel]] 배포의 CI 연동 패턴이다.

## Docker 이미지 빌드 및 레지스트리 푸시

```yaml
name: Docker Build & Push

on:
  push:
    tags: ['v*']              # v로 시작하는 태그 생성 시

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Docker Buildx 설정
        uses: docker/setup-buildx-action@v3

      - name: GHCR 로그인
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: 메타데이터 추출
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=semver,pattern={{version}}
            type=sha

      - name: 빌드 및 푸시
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

## 재사용 가능한 워크플로우 (Reusable Workflows)

공통 파이프라인을 별도 파일로 추출해 여러 저장소에서 재사용:

```yaml
# .github/workflows/reusable-test.yml
on:
  workflow_call:               # 다른 워크플로우에서 호출 가능
    inputs:
      node-version:
        required: true
        type: string
    secrets:
      npm-token:
        required: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
      - run: npm ci
      - run: npm test
```

```yaml
# 다른 워크플로우에서 호출
jobs:
  call-test:
    uses: ./.github/workflows/reusable-test.yml
    with:
      node-version: '20'
    secrets:
      npm-token: ${{ secrets.NPM_TOKEN }}
```

## 자체 호스팅 Runner (Self-hosted Runner)

GitHub 호스팅 Runner의 한계를 넘어야 할 때:
- 프라이빗 네트워크 자원(사내 DB, 온프레미스 서버) 접근
- 특수 하드웨어(GPU, ARM) 필요
- 비용 절감 (대형 조직)

```bash
# Runner 등록 (저장소 Settings → Actions → Runners)
./config.sh --url https://github.com/myorg/myrepo --token TOKEN
./run.sh
```

## 가격 정책

| 플랜 | 퍼블릭 저장소 | 프라이빗 저장소 |
|------|--------------|----------------|
| Free | 무제한 | 2,000분/월 |
| Pro | 무제한 | 3,000분/월 |
| Team | 무제한 | 3,000분/월 |
| Enterprise | 무제한 | 50,000분/월 |

Linux Runner 기준. macOS는 10배, Windows는 2배 분 소모.

## 관련 노트

- [[CI-CD]] — CI/CD 개념 및 파이프라인 전체 맥락
- [[Docker]] — Actions에서 컨테이너 빌드·레지스트리 연동
- [[Vercel]] — Vercel Action으로 프론트엔드 자동 배포
- [[Next.js Deployment]] — Next.js 앱 배포 파이프라인
- [[Kubernetes]] — Actions에서 kubectl 또는 Helm 배포
- [[Infrastructure as Code]] — Terraform Plan/Apply 자동화
