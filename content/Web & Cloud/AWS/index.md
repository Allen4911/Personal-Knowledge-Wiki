---
title: AWS (Amazon Web Services)
tags:
  - Web&Cloud
  - AWS
  - 클라우드
  - 인프라
draft: false
---

# AWS (Amazon Web Services)

> Amazon이 제공하는 세계 최대 규모의 클라우드 컴퓨팅 플랫폼. 200개 이상의 서비스를 통해 컴퓨팅·스토리지·데이터베이스·네트워킹·AI/ML·보안 등 IT 인프라 전 영역을 온디맨드로 제공한다.

관련 개념: [[Kubernetes]] · [[Docker]] · [[Infrastructure as Code]] · [[Azure]] · [[CI-CD]]

---

## 1. 핵심 개념

### 클라우드 컴퓨팅 모델

| 모델 | 책임 범위 | AWS 예시 |
|------|---------|---------|
| IaaS (Infrastructure as a Service) | 사용자가 OS·앱 관리 | EC2, VPC, EBS |
| PaaS (Platform as a Service) | 사용자는 앱 코드만 | Elastic Beanstalk, RDS |
| SaaS (Software as a Service) | 완성된 서비스 사용 | WorkMail, Chime |
| FaaS (Function as a Service) | 함수 단위 실행 | Lambda |

### 글로벌 인프라

- **리전(Region)**: 물리적으로 분리된 지리적 영역. 서울(ap-northeast-2) 등 30개 이상
- **가용 영역(AZ)**: 리전 내 독립된 데이터센터 군. 리전당 보통 3개 이상
- **엣지 로케이션**: CloudFront CDN 캐싱 포인트. 400개 이상

고가용성 설계 원칙: **다중 AZ 배포**로 단일 데이터센터 장애 대비.

---

## 2. 컴퓨팅 서비스

### EC2 (Elastic Compute Cloud)

가상 서버 인스턴스. 용도별로 다양한 인스턴스 패밀리 제공.

| 패밀리 | 특징 | 주요 용도 |
|--------|------|---------|
| t3, t4g | 버스터블 성능. 저비용 | 개발·테스트 서버 |
| m7i, m7g | 범용 균형 | 웹 서버, 소규모 DB |
| c7i, c7g | CPU 최적화 | 고성능 컴퓨팅, 게임 |
| r7i, r7g | 메모리 최적화 | 인메모리 DB, 빅데이터 |
| p4d, p5 | GPU | ML 학습, 렌더링 |

```bash
# AWS CLI로 EC2 인스턴스 시작
aws ec2 run-instances \
  --image-id ami-0c9c942bd7bf113a2 \
  --instance-type t3.micro \
  --key-name my-key-pair \
  --security-group-ids sg-xxxxxxxx \
  --subnet-id subnet-xxxxxxxx
```

### Lambda (서버리스)

코드만 업로드하면 AWS가 인프라를 자동 관리. 요청이 있을 때만 실행되고 요청 수로 과금.

```python
# Lambda 핸들러 예시
import json

def handler(event, context):
    name = event.get('name', 'World')
    return {
        'statusCode': 200,
        'body': json.dumps({'message': f'Hello, {name}!'})
    }
```

- **콜드 스타트**: 첫 실행 시 초기화 지연. Provisioned Concurrency로 완화 가능
- **최대 실행 시간**: 15분. 장시간 처리는 Step Functions 또는 ECS Fargate 사용

### ECS / Fargate

[[Docker]] 컨테이너를 EC2 없이(Fargate) 또는 EC2 클러스터 위에서(EC2 Launch Type) 실행하는 서비스. [[Kubernetes]]가 필요 없을 때 더 단순한 대안.

### EKS (Elastic Kubernetes Service)

AWS 관리형 [[Kubernetes]] 서비스. 컨트롤 플레인 운영을 AWS가 담당하며 EC2 또는 Fargate 워커 노드를 사용.

---

## 3. 스토리지 서비스

### S3 (Simple Storage Service)

객체 스토리지. 무제한 용량, 99.999999999%(11 9s) 내구성.

```bash
# 버킷 생성 및 파일 업로드
aws s3 mb s3://my-bucket-name
aws s3 cp ./myfile.txt s3://my-bucket-name/
aws s3 sync ./local-dir s3://my-bucket-name/prefix/

# 정적 웹사이트 호스팅 활성화
aws s3 website s3://my-bucket --index-document index.html
```

| 스토리지 클래스 | 특징 | 용도 |
|--------------|------|------|
| S3 Standard | 고가용성·저지연 | 자주 접근하는 데이터 |
| S3 IA | 접근 빈도 낮음. 조회 비용 있음 | 백업, 재해복구 |
| S3 Glacier | 초저비용. 수 시간 복구 | 장기 아카이브 |
| S3 Intelligent-Tiering | 접근 패턴에 따라 자동 계층 이동 | 예측 불가 워크로드 |

### EBS / EFS

- **EBS (Elastic Block Store)**: EC2에 연결하는 블록 스토리지. 단일 AZ, EC2에 종속
- **EFS (Elastic File System)**: 여러 EC2가 동시 마운트 가능한 NFS 기반 파일 시스템

---

## 4. 데이터베이스 서비스

| 서비스 | 유형 | 특징 |
|--------|------|------|
| RDS | 관계형 (MySQL, PostgreSQL, Oracle 등) | 멀티 AZ 복제, 자동 백업 |
| Aurora | 관계형 (MySQL/PostgreSQL 호환) | RDS 대비 최대 5배 성능, 서버리스 옵션 |
| DynamoDB | NoSQL (키-값, 문서) | 밀리초 지연, 무제한 스케일링 |
| ElastiCache | 인메모리 캐시 (Redis, Memcached) | 세션·쿼리 결과 캐싱 |
| Redshift | 데이터 웨어하우스 | 페타바이트 규모 분석 쿼리 |

---

## 5. 네트워킹

### VPC (Virtual Private Cloud)

AWS 내 논리적으로 격리된 가상 네트워크. 모든 리소스는 VPC 안에 배치된다.

```
VPC (10.0.0.0/16)
├── Public Subnet (10.0.1.0/24)  ← Internet Gateway 연결, ALB/NAT Gateway 위치
│   └── Internet Gateway
└── Private Subnet (10.0.2.0/24) ← 외부 직접 접근 차단, 앱·DB 서버 위치
    └── NAT Gateway (인터넷 아웃바운드만 허용)
```

### 주요 네트워킹 서비스

- **Route 53**: DNS 서비스. 도메인 등록·라우팅 정책(가중치, 지연 기반, 장애 조치)
- **CloudFront**: CDN. 엣지 로케이션에서 정적 콘텐츠 캐싱. S3·ALB 오리진 연결
- **ALB (Application Load Balancer)**: HTTP/HTTPS L7 로드밸런서. 경로·헤더 기반 라우팅
- **NLB (Network Load Balancer)**: TCP/UDP L4 로드밸런서. 초저지연·고성능

---

## 6. 보안 및 IAM

### IAM (Identity and Access Management)

AWS 리소스 접근을 제어하는 핵심 서비스.

- **User**: 개별 사람 또는 애플리케이션 계정
- **Group**: 사용자 집합. 공통 정책 적용
- **Role**: 임시 권한 위임. EC2·Lambda 등 서비스에 부여
- **Policy**: JSON으로 정의하는 권한 문서

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```

**최소 권한 원칙**: 필요한 권한만 최소한으로 부여. 와일드카드 `*` 남발 지양.

---

## 7. 모니터링 및 운영

| 서비스 | 용도 |
|--------|------|
| CloudWatch | 메트릭·로그·알람. 대시보드 |
| CloudTrail | API 호출 이력 감사 로그 |
| X-Ray | 분산 트레이싱. 마이크로서비스 성능 분석 |
| Systems Manager | EC2 패치·세션 관리. SSM Parameter Store |
| Config | 리소스 설정 변경 이력 추적 |

---

## 8. 비용 관리

- **온디맨드**: 사용한 만큼 초 단위 과금. 유연성 최대
- **예약 인스턴스**: 1~3년 약정. 최대 72% 할인
- **스팟 인스턴스**: 남는 용량 활용. 최대 90% 할인. 인터럽트 가능
- **Savings Plans**: EC2·Lambda·Fargate 통합 약정 할인

[[Infrastructure as Code]] 도구(Terraform, CDK)로 리소스를 코드로 관리하면 비용 추적과 환경 재현이 용이하다.

---

## 참고

- [[Kubernetes]] — AWS EKS로 관리형 Kubernetes 운영
- [[Docker]] — ECS/EKS에서 컨테이너 실행
- [[Infrastructure as Code]] — Terraform/CDK로 AWS 리소스 코드화
- [[Azure]] — Microsoft 클라우드 플랫폼 비교
- [[CI-CD]] — CodePipeline/CodeBuild를 활용한 배포 자동화
