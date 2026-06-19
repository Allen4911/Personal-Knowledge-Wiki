---
title: Azure (Microsoft Azure)
tags:
  - Web&Cloud
  - Azure
  - 클라우드
  - Microsoft
  - 인프라
draft: false
---

# Azure (Microsoft Azure)

> Microsoft가 제공하는 글로벌 클라우드 컴퓨팅 플랫폼. 기업용 소프트웨어(Microsoft 365, Active Directory, GitHub)와의 긴밀한 통합과 하이브리드 클라우드 강점으로 엔터프라이즈 시장에서 [[AWS]]에 이어 2위를 차지하고 있다.

관련 개념: [[AWS]] · [[Kubernetes]] · [[Docker]] · [[Infrastructure as Code]] · [[CI-CD]]

---

## 1. 핵심 특징

| 특징 | 설명 |
|------|------|
| Microsoft 생태계 통합 | Microsoft 365, Teams, Active Directory와 네이티브 연동 |
| 하이브리드 클라우드 | Azure Arc로 온프레미스·멀티클라우드 통합 관리 |
| 엔터프라이즈 친화 | 금융·공공·의료 분야 규정 준수 인증 다수 보유 |
| 개발자 도구 통합 | GitHub Actions, Azure DevOps, VS Code와 긴밀한 연동 |

### 글로벌 인프라

- **리전**: 60개 이상. 서울(Korea Central, Korea South) 포함
- **가용 영역**: 리전당 최소 3개 AZ. 물리적 독립 데이터센터
- **Azure 엣지 존**: 저지연 엣지 컴퓨팅을 위한 통신사 협력 인프라

---

## 2. 컴퓨팅 서비스

### Azure Virtual Machines

[[AWS]] EC2에 대응하는 IaaS 가상 서버. Windows·Linux 모두 지원.

| VM 시리즈 | 특징 | 용도 |
|---------|------|------|
| B-series | 버스터블. 저비용 | 개발·테스트 |
| D-series | 범용 균형 | 웹 앱, 중소 DB |
| F-series | CPU 최적화 | 게임, 미디어 처리 |
| E-series | 메모리 최적화 | SAP HANA, 빅데이터 |
| NC, ND-series | GPU | AI/ML, 렌더링 |

### Azure App Service

코드 배포만으로 웹 앱을 실행하는 PaaS. 서버 관리 불필요. Node.js, Python, .NET, Java, PHP 등 지원.

```bash
# Azure CLI로 App Service 배포
az webapp up \
  --name myapp \
  --resource-group my-rg \
  --runtime "PYTHON:3.11" \
  --sku B1
```

### Azure Functions

서버리스 이벤트 기반 실행. [[AWS]] Lambda에 대응.

```python
import azure.functions as func
import json

def main(req: func.HttpRequest) -> func.HttpResponse:
    name = req.params.get('name', 'World')
    return func.HttpResponse(
        json.dumps({'message': f'Hello, {name}!'}),
        mimetype="application/json"
    )
```

트리거 유형: HTTP, Timer, Blob Storage, Service Bus, Event Hub 등.

### AKS (Azure Kubernetes Service)

Microsoft 관리형 [[Kubernetes]] 서비스. 컨트롤 플레인 무료. [[Docker]] 컨테이너 오케스트레이션.

```bash
# AKS 클러스터 생성
az aks create \
  --resource-group my-rg \
  --name my-cluster \
  --node-count 3 \
  --node-vm-size Standard_D2s_v3 \
  --enable-managed-identity \
  --generate-ssh-keys

# kubectl 컨텍스트 설정
az aks get-credentials --resource-group my-rg --name my-cluster
```

---

## 3. 스토리지 서비스

| 서비스 | [[AWS]] 대응 | 특징 |
|--------|----------|------|
| Azure Blob Storage | S3 | 객체 스토리지. 핫/쿨/아카이브 계층 |
| Azure Files | EFS | SMB/NFS 기반 관리형 파일 공유 |
| Azure Disk | EBS | VM 연결 블록 스토리지 |
| Azure Data Lake Storage | S3 + Athena | 빅데이터 분석용 계층형 네임스페이스 |

```bash
# Blob Storage 업로드
az storage blob upload \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --name myfile.txt \
  --file ./myfile.txt
```

---

## 4. 데이터베이스 서비스

| 서비스 | 유형 | 특징 |
|--------|------|------|
| Azure SQL Database | 관계형 (SQL Server) | 서버리스·하이퍼스케일 옵션 |
| Azure Database for PostgreSQL | 관계형 | Flexible Server로 고성능 |
| Azure Cosmos DB | NoSQL (멀티모델) | 전 세계 다중 쓰기, 99.999% SLA |
| Azure Cache for Redis | 인메모리 캐시 | 세션·쿼리 캐싱 |
| Azure Synapse Analytics | 데이터 웨어하우스 | Spark·SQL 통합 분석 |

---

## 5. 네트워킹

### 핵심 구조

```
구독(Subscription)
└── 리소스 그룹(Resource Group)
    └── VNet (Virtual Network, 10.0.0.0/16)
        ├── 서브넷 - 공용 (10.0.1.0/24)  → Application Gateway, Azure Firewall
        └── 서브넷 - 사설 (10.0.2.0/24)  → VM, AKS, 데이터베이스
```

- **Azure Virtual Network (VNet)**: [[AWS]] VPC에 대응. 리소스 격리 단위
- **Application Gateway**: L7 로드밸런서. WAF 통합
- **Azure Front Door**: 글로벌 로드밸런서 + CDN + WAF
- **Azure DNS**: 도메인 이름 관리. 프라이빗 DNS 존 지원
- **ExpressRoute**: 온프레미스 ↔ Azure 전용선 연결

---

## 6. Azure Active Directory (Entra ID)

Microsoft의 클라우드 ID 플랫폼. Azure 리소스 접근 제어의 핵심.

- **테넌트**: 조직 단위 디렉터리. Azure 구독의 루트 인증 기관
- **사용자/그룹**: 직원 계정 및 그룹 관리
- **앱 등록**: OAuth 2.0/OIDC 기반 애플리케이션 인증
- **조건부 접근(Conditional Access)**: 위치·디바이스·위험도 기반 접근 정책
- **관리 ID(Managed Identity)**: VM·Function이 자격증명 없이 Azure 리소스 접근

```bash
# RBAC 역할 할당 예시
az role assignment create \
  --assignee user@example.com \
  --role "Storage Blob Data Contributor" \
  --scope "/subscriptions/.../resourceGroups/my-rg/providers/Microsoft.Storage/storageAccounts/mystorage"
```

---

## 7. 모니터링 및 DevOps

### Azure Monitor

로그·메트릭·알람을 통합하는 중앙 모니터링 플랫폼.

- **Log Analytics Workspace**: KQL(Kusto Query Language)로 로그 쿼리
- **Application Insights**: APM. 웹 앱 성능·오류·사용자 추적
- **Azure Alerts**: 메트릭·로그 기반 알람. PagerDuty, Slack 연동

### Azure DevOps

| 구성 요소 | 역할 |
|---------|------|
| Repos | Git 저장소 (GitHub 대안) |
| Pipelines | CI/CD 파이프라인 ([[CI-CD]]) |
| Boards | 스크럼·칸반 이슈 추적 |
| Artifacts | 패키지 레지스트리 (npm, Maven, NuGet) |
| Test Plans | 테스트 관리 |

---

## 8. 하이브리드 클라우드: Azure Arc

온프레미스 서버, 다른 클라우드([[AWS]] 포함) 리소스를 Azure 포털에서 통합 관리.

- 온프레미스 Kubernetes 클러스터를 AKS처럼 관리
- [[Infrastructure as Code]](Terraform, Bicep)로 멀티클라우드 리소스 코드화
- Azure Policy를 온프레미스 서버에도 적용

---

## 9. 비용 모델

- **종량제(Pay-as-you-go)**: 사용한 만큼 시간/초 단위 과금
- **예약 인스턴스**: 1~3년 약정. 최대 72% 할인
- **Azure Hybrid Benefit**: 보유한 Windows Server/SQL Server 라이선스를 Azure에서 활용
- **Azure Cost Management**: 비용 예측·예산 알람·태그 기반 비용 배분

---

## 참고

- [[AWS]] — Amazon 클라우드 플랫폼 비교
- [[Kubernetes]] — AKS로 관리형 Kubernetes 운영
- [[Docker]] — Azure Container Registry, ACI에서 컨테이너 실행
- [[Infrastructure as Code]] — Terraform/Bicep으로 Azure 리소스 코드화
- [[CI-CD]] — Azure Pipelines·GitHub Actions를 활용한 배포 자동화
