---
title: Infrastructure as Code (IaC)
tags:
  - Web&Cloud
  - IaC
  - DevOps
  - 자동화
  - 인프라
draft: false
---

# Infrastructure as Code (IaC)

> 서버·네트워크·데이터베이스 등 **인프라를 코드 파일로 정의**하고, 버전 관리·자동화 도구를 통해 프로비저닝·변경·제거하는 방식. 수동 콘솔 클릭이나 스크립트 대신 선언적 코드로 인프라 상태를 관리한다.

관련 개념: [[AWS]] · [[Azure]] · [[Kubernetes]] · [[Docker]] · [[CI-CD]] · [[GitHub Actions]]

---

## 1. 왜 IaC인가

| 전통적 방식(수동) | IaC 방식 |
|----------------|---------|
| 콘솔 클릭·SSH 명령어 | 코드 파일로 정의 |
| 재현 어려움 | 동일 환경 반복 생성 |
| 변경 이력 없음 | Git으로 히스토리 추적 |
| 설정 드리프트 발생 | 상태 파일로 실제 vs 선언 비교 |
| 느린 프로비저닝 | 자동화로 분 단위 환경 구성 |

---

## 2. IaC의 두 가지 접근

### 선언적(Declarative)

"최종 상태가 이렇게 되어야 한다"를 기술. 도구가 어떻게 달성할지 알아서 결정.

- **Terraform**, **Pulumi**, **AWS CDK**, **Azure Bicep**, **Kubernetes YAML**
- 재현성·예측 가능성이 높음. 프로덕션 환경에 적합

### 명령적(Imperative)

"이 순서대로 실행하라"를 기술. 개발자가 단계별 절차를 명시.

- **Ansible 플레이북** (혼합형), **셸 스크립트**, **AWS CLI 스크립트**
- 유연하지만 멱등성 보장이 어려움

---

## 3. 주요 IaC 도구

### Terraform (HashiCorp)

가장 널리 사용되는 오픈소스 IaC 도구. 멀티클라우드([[AWS]], [[Azure]], GCP) 지원.

```hcl
# main.tf — AWS EC2 인스턴스 생성 예시
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-northeast-2"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "main-vpc"
    Env  = var.environment
  }
}

resource "aws_instance" "web" {
  ami           = "ami-0c9c942bd7bf113a2"
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.public.id

  tags = {
    Name = "web-server"
  }
}

# 출력값 정의
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

```bash
terraform init      # 프로바이더 플러그인 다운로드
terraform plan      # 변경 사항 미리보기 (dry-run)
terraform apply     # 실제 적용
terraform destroy   # 리소스 제거
```

#### 상태 파일(State)

`terraform.tfstate`에 현재 인프라 상태를 JSON으로 저장. 팀 협업 시 S3 + DynamoDB(락) 또는 Terraform Cloud로 원격 상태 관리 필수.

```hcl
# 원격 상태 백엔드 설정
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "ap-northeast-2"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}
```

---

### AWS CDK (Cloud Development Kit)

TypeScript, Python 등 일반 프로그래밍 언어로 [[AWS]] 인프라를 정의. 내부적으로 CloudFormation으로 변환.

```typescript
// AWS CDK TypeScript 예시
import { Stack, StackProps } from 'aws-cdk-lib';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as ecs from 'aws-cdk-lib/aws-ecs';
import { Construct } from 'constructs';

export class AppStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    // VPC 생성 (퍼블릭/프라이빗 서브넷 자동 구성)
    const vpc = new ec2.Vpc(this, 'AppVpc', { maxAzs: 2 });

    // ECS Fargate 클러스터
    const cluster = new ecs.Cluster(this, 'AppCluster', { vpc });
  }
}
```

```bash
cdk synth    # CloudFormation 템플릿 생성
cdk diff     # 변경 사항 비교
cdk deploy   # 배포
```

---

### Azure Bicep

[[Azure]] 전용 IaC 언어. ARM 템플릿(JSON)보다 간결한 문법 제공.

```bicep
// Azure Bicep — App Service 생성 예시
param location string = resourceGroup().location
param appName string

resource appServicePlan 'Microsoft.Web/serverfarms@2022-03-01' = {
  name: '${appName}-plan'
  location: location
  sku: {
    name: 'B1'
    tier: 'Basic'
  }
}

resource webApp 'Microsoft.Web/sites@2022-03-01' = {
  name: appName
  location: location
  properties: {
    serverFarmId: appServicePlan.id
    siteConfig: {
      linuxFxVersion: 'PYTHON|3.11'
    }
  }
}
```

---

### Pulumi

Terraform과 달리 DSL 없이 Python, TypeScript, Go, .NET 등 실제 언어로 작성. 조건문·반복문 등 언어 기능을 그대로 사용 가능.

```python
# Pulumi Python 예시
import pulumi
import pulumi_aws as aws

vpc = aws.ec2.Vpc("main-vpc",
    cidr_block="10.0.0.0/16",
    tags={"Name": "main-vpc"})

pulumi.export("vpc_id", vpc.id)
```

---

### Ansible

에이전트 없이 SSH로 원격 서버를 구성·설정 관리. IaC와 함께 OS 레벨 구성 자동화에 활용.

```yaml
# Ansible 플레이북 예시
- name: 웹 서버 설정
  hosts: webservers
  become: yes
  tasks:
    - name: Nginx 설치
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: 설정 파일 배포
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Nginx 재시작

  handlers:
    - name: Nginx 재시작
      service:
        name: nginx
        state: restarted
```

---

## 4. 도구 비교

| 항목 | Terraform | AWS CDK | Azure Bicep | Pulumi |
|------|-----------|---------|-------------|--------|
| 멀티클라우드 | ★★★ | AWS 전용 | Azure 전용 | ★★★ |
| 언어 | HCL (자체 DSL) | TS/Python/Java 등 | Bicep | TS/Python/Go 등 |
| 상태 관리 | 필요 (S3 등) | CloudFormation 내장 | ARM 내장 | Pulumi Cloud |
| 학습 곡선 | 낮음 | 중간 | 낮음 | 낮음 |
| 생태계 | 매우 풍부 | AWS 한정 풍부 | Azure 한정 | 성장 중 |

---

## 5. IaC 모범 사례

### 모듈화

반복되는 인프라 패턴을 모듈로 추출해 재사용성을 높인다.

```hcl
# 모듈 사용 예시 (Terraform)
module "web_server" {
  source        = "./modules/ec2-web"
  instance_type = "t3.small"
  environment   = "production"
  vpc_id        = aws_vpc.main.id
}
```

### 환경 분리

개발·스테이징·프로덕션 환경을 변수 파일로 분리.

```bash
terraform/
├── modules/           # 재사용 모듈
├── environments/
│   ├── dev/
│   │   └── terraform.tfvars
│   ├── staging/
│   │   └── terraform.tfvars
│   └── prod/
│       └── terraform.tfvars
└── main.tf
```

### CI/CD 통합

[[GitHub Actions]] 또는 [[CI-CD]] 파이프라인에서 IaC를 자동으로 검증·적용.

```yaml
# GitHub Actions에서 Terraform 자동화 예시
- name: Terraform Plan
  run: terraform plan -var-file=prod.tfvars

- name: Terraform Apply
  if: github.ref == 'refs/heads/main'
  run: terraform apply -auto-approve -var-file=prod.tfvars
```

### 보안 고려사항

- 시크릿(API 키, 비밀번호)은 코드에 하드코딩 금지 → AWS Secrets Manager, Azure Key Vault 참조
- `terraform.tfstate`에는 민감 정보 포함 가능 → 암호화된 원격 백엔드 사용
- PR 리뷰 시 `terraform plan` 출력을 반드시 확인 후 머지

---

## 6. [[Kubernetes]] 구성 관리

Kubernetes의 YAML 매니페스트도 IaC의 일종. 대규모 환경에서는 Helm이나 Kustomize로 관리.

### Helm

Kubernetes 패키지 매니저. 재사용 가능한 차트(Chart)로 복잡한 애플리케이션 배포 관리.

```bash
# Nginx Ingress Controller 설치
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.replicaCount=2
```

### Kustomize

기본 YAML에 환경별 패치를 오버레이하는 방식. 외부 의존성 없이 kubectl에 내장.

```
k8s/
├── base/
│   ├── deployment.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml   # 레플리카 1개, 리소스 제한 낮음
    └── prod/
        └── kustomization.yaml   # 레플리카 5개, 리소스 제한 높음
```

---

## 참고

- [[AWS]] — Terraform/CDK로 AWS 리소스 코드화
- [[Azure]] — Bicep/Terraform으로 Azure 리소스 코드화
- [[Kubernetes]] — Helm/Kustomize로 K8s 구성 관리
- [[Docker]] — 컨테이너 환경을 IaC로 일관성 있게 관리
- [[CI-CD]] — IaC 변경을 자동화된 파이프라인으로 적용
- [[GitHub Actions]] — Terraform Plan/Apply 자동화
