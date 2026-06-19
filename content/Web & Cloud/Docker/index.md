---
title: Docker
tags:
  - Web&Cloud
  - Docker
  - 컨테이너
  - DevOps
draft: false
---

# Docker

> 애플리케이션과 그 의존성을 **컨테이너**라는 격리된 단위로 패키징하여 어디서나 동일하게 실행할 수 있게 하는 오픈소스 컨테이너 플랫폼.

관련 개념: [[Kubernetes]] · [[CI-CD]] · [[Infrastructure as Code]] · [[GitHub Actions]]

---

## 1. 핵심 개념

### 컨테이너 vs 가상머신

| 항목 | 컨테이너 | 가상머신(VM) |
|------|---------|------------|
| 커널 | 호스트 OS 공유 | 독립 OS 커널 |
| 기동 시간 | 밀리초 | 수십 초 |
| 용량 | 수십 MB | 수 GB |
| 격리 수준 | 프로세스 격리 | 하드웨어 수준 격리 |
| 이식성 | 매우 높음 | 보통 |

### 주요 구성 요소

- **Docker Image**: 컨테이너의 읽기 전용 템플릿. 레이어(Layer) 구조로 구성되어 재사용성이 높음
- **Docker Container**: 이미지를 실행한 런타임 인스턴스. 상태를 가지며 격리된 프로세스로 동작
- **Dockerfile**: 이미지 빌드 지시문을 담은 텍스트 파일
- **Docker Hub / Registry**: 이미지를 저장·공유하는 원격 저장소
- **Docker Compose**: 여러 컨테이너를 YAML로 정의하고 함께 실행하는 도구

---

## 2. 이미지 레이어 구조

각 Dockerfile 지시문마다 독립적인 레이어가 생성되며, 변경되지 않은 레이어는 캐시로 재사용된다.

```
FROM ubuntu:22.04      →  Base Layer        (읽기 전용)
RUN apt-get install    →  Layer 1           (읽기 전용)
COPY ./app /app        →  Layer 2           (읽기 전용)
CMD ["python", "app.py"] →  최상위 레이어  (읽기 전용)
                              +
                         Container Layer    (R/W, 런타임 추가)
```

이미지 크기 최소화를 위해 명령어를 체이닝(`&&`)하거나 멀티스테이지 빌드를 활용한다.

---

## 3. Dockerfile 핵심 지시문

```dockerfile
# 베이스 이미지
FROM python:3.11-slim

# 작업 디렉토리 설정
WORKDIR /app

# 의존성 파일 먼저 복사 (캐시 최적화)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 소스 코드 복사
COPY . .

# 포트 노출
EXPOSE 8000

# 환경변수
ENV APP_ENV=production

# 컨테이너 시작 명령
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 멀티스테이지 빌드

빌드 도구와 런타임 의존성을 분리해 최종 이미지 크기를 대폭 줄인다.

```dockerfile
# 빌드 스테이지
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# 프로덕션 스테이지 (빌드 산출물만 포함)
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]
```

---

## 4. 주요 명령어

```bash
# 이미지 관리
docker build -t myapp:1.0 .           # 이미지 빌드
docker pull nginx:latest               # 이미지 pull
docker push myrepo/myapp:1.0          # 이미지 push
docker images                          # 이미지 목록
docker rmi myapp:1.0                   # 이미지 삭제

# 컨테이너 실행
docker run -d \                        # 백그라운드 실행
  -p 8080:8000 \                       # 포트 매핑 (호스트:컨테이너)
  -v /host/data:/app/data \            # 볼륨 마운트
  -e DB_URL=postgres://... \           # 환경변수
  --name mycontainer \
  myapp:1.0

# 컨테이너 관리
docker ps                              # 실행 중 컨테이너
docker ps -a                           # 전체 컨테이너
docker stop mycontainer
docker logs -f mycontainer             # 로그 스트리밍
docker exec -it mycontainer bash       # 컨테이너 내부 접속
```

---

## 5. Docker Compose

여러 서비스(웹 서버, DB, 캐시 등)를 하나의 YAML로 정의해 함께 기동한다.

```yaml
# docker-compose.yml
version: '3.9'
services:
  web:
    build: .
    ports:
      - "8080:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
    depends_on:
      - db
    volumes:
      - ./logs:/app/logs

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

```bash
docker compose up -d       # 전체 서비스 시작
docker compose down        # 전체 서비스 중지·제거
docker compose logs web    # 특정 서비스 로그
```

---

## 6. 네트워킹과 볼륨

### 네트워크 모드

| 모드 | 설명 | 용도 |
|------|------|------|
| bridge | 기본값. 가상 네트워크 생성 | 컨테이너 간 통신 |
| host | 호스트 네트워크 직접 사용 | 고성능 요구 시 |
| none | 네트워크 없음 | 완전 격리 |
| overlay | 여러 호스트 간 네트워크 | [[Kubernetes]] 환경 |

### 볼륨 유형

| 유형 | 관리 주체 | 특징 |
|------|---------|------|
| Named Volume | Docker 엔진 | 영속성 보장. 프로덕션 데이터 저장 |
| Bind Mount | 호스트 OS | 호스트 경로 직접 마운트. 개발 핫리로드에 적합 |
| tmpfs | 메모리 | 재시작 시 소멸. 민감 임시 데이터용 |

---

## 7. 활용 사례

- **개발 환경 통일**: "내 로컬에서는 됐는데" 문제 해소. 팀 전체가 동일 환경 사용
- **CI/CD 파이프라인**: [[GitHub Actions]] 등에서 이미지 빌드 → 테스트 → 배포 자동화
- **마이크로서비스**: 서비스별 독립 컨테이너. [[Kubernetes]]로 오케스트레이션
- **ML 모델 배포**: GPU 드라이버·라이브러리 의존성 충돌 없이 패키징

---

## 8. 보안 고려사항

- **루트 사용자 지양**: `USER` 지시문으로 비루트 사용자 설정
- **이미지 최소화**: Alpine, Distroless 등 경량 베이스 이미지 사용으로 공격 표면 축소
- **시크릿 관리**: 환경변수 하드코딩 대신 Docker Secret 또는 외부 시크릿 관리자 활용
- **이미지 스캔**: Trivy, Snyk 등으로 취약점 정기 검사

---

## 참고

- [[Kubernetes]] — 컨테이너 오케스트레이션 플랫폼
- [[CI-CD]] — 이미지 빌드·배포 자동화 파이프라인
- [[Infrastructure as Code]] — 인프라와 컨테이너 환경의 코드화
- [[GitHub Actions]] — Docker 이미지 빌드·푸시 자동화
