---
title: Kubernetes
tags:
  - Web&Cloud
  - Kubernetes
  - 컨테이너
  - 오케스트레이션
  - DevOps
draft: false
---

# Kubernetes

> **컨테이너화된 워크로드와 서비스**를 자동으로 배포·스케일링·복구·관리하는 오픈소스 컨테이너 오케스트레이션 플랫폼. 구글이 내부 시스템 Borg를 기반으로 개발해 2014년 오픈소스로 공개했다.

관련 개념: [[Docker]] · [[Infrastructure as Code]] · [[CI-CD]] · [[AWS]] · [[Azure]]

---

## 1. 왜 Kubernetes인가

[[Docker]] 단독으로는 다음 문제를 해결하기 어렵다.

| 문제 | Kubernetes 해결책 |
|------|-----------------|
| 컨테이너 장애 복구 | 자동 재시작 / 재배포 |
| 트래픽에 따른 스케일링 | HPA (수평 자동 확장) |
| 무중단 배포 | Rolling Update / Canary |
| 서비스 디스커버리 | 내장 DNS + Service 오브젝트 |
| 시크릿·설정 관리 | Secret / ConfigMap |
| 다중 호스트 관리 | 클러스터 단일 추상화 |

---

## 2. 클러스터 아키텍처

### 컨트롤 플레인 (Control Plane)

클러스터 전체를 관리하는 마스터 노드 구성 요소.

- **API Server**: 모든 요청의 게이트웨이. `kubectl`·내부 컴포넌트가 이 API를 통해 통신
- **etcd**: 클러스터 상태를 저장하는 분산 키-값 저장소. 단일 진실 공급원(Source of Truth)
- **Scheduler**: 새 Pod를 어느 워커 노드에 배치할지 결정
- **Controller Manager**: Deployment, ReplicaSet 등 오브젝트의 현재 상태를 원하는 상태로 조정

### 워커 노드 (Worker Node)

실제 컨테이너가 실행되는 노드.

- **kubelet**: 노드에서 실행. API Server와 통신하며 Pod 생명주기를 관리
- **kube-proxy**: 네트워크 규칙 유지. Service → Pod 트래픽 라우팅
- **Container Runtime**: 컨테이너 실행 엔진. containerd, CRI-O 등 ([[Docker]] 이미지 실행 가능)

---

## 3. 핵심 오브젝트

### Pod

Kubernetes의 최소 배포 단위. 하나 이상의 컨테이너를 묶어 동일한 네트워크·스토리지를 공유한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
spec:
  containers:
    - name: myapp
      image: myapp:1.0
      ports:
        - containerPort: 8000
      resources:
        requests:
          memory: "128Mi"
          cpu: "250m"
        limits:
          memory: "256Mi"
          cpu: "500m"
```

### Deployment

Pod의 원하는 상태(replica 수, 이미지 버전 등)를 선언하고 유지한다. 롤링 업데이트·롤백 지원.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myapp:2.0
          ports:
            - containerPort: 8000
```

### Service

Pod IP는 재시작마다 바뀌므로, Service가 안정적인 엔드포인트를 제공한다.

| 타입 | 설명 | 용도 |
|------|------|------|
| ClusterIP | 클러스터 내부에서만 접근 가능 | 내부 서비스 간 통신 |
| NodePort | 워커 노드 포트로 외부 노출 | 개발/테스트 |
| LoadBalancer | 클라우드 LB와 연동 | 프로덕션 외부 노출 |
| ExternalName | 외부 DNS를 내부 서비스로 매핑 | 외부 DB 연결 |

### ConfigMap / Secret

```yaml
# ConfigMap: 비민감 설정
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"

---
# Secret: 민감 정보 (base64 인코딩)
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_PASSWORD: cGFzc3dvcmQ=   # base64("password")
```

---

## 4. 스케일링

### 수평 자동 확장 (HPA)

CPU·메모리 사용률 또는 커스텀 메트릭에 따라 Pod 수를 자동 조정.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### 수직 자동 확장 (VPA)

Pod의 CPU·메모리 요청량(requests/limits)을 자동으로 조정. HPA와 병용 시 주의 필요.

---

## 5. 스토리지

| 오브젝트 | 설명 |
|---------|------|
| PersistentVolume (PV) | 클러스터 관리자가 프로비저닝한 스토리지 리소스 |
| PersistentVolumeClaim (PVC) | Pod가 스토리지를 요청하는 오브젝트 |
| StorageClass | PVC 생성 시 PV를 동적으로 프로비저닝하는 정책 |

[[AWS]] EBS, Azure Disk, NFS 등 다양한 백엔드를 StorageClass로 추상화해 사용 가능.

---

## 6. 네임스페이스와 RBAC

```bash
# 네임스페이스: 클러스터를 논리적으로 분리 (개발/스테이징/프로덕션)
kubectl create namespace production
kubectl get pods -n production

# RBAC: 역할 기반 접근 제어
kubectl create role dev-role --verb=get,list,watch --resource=pods -n development
kubectl create rolebinding dev-binding --role=dev-role --user=developer -n development
```

---

## 7. 주요 kubectl 명령어

```bash
# 클러스터 정보
kubectl cluster-info
kubectl get nodes

# 오브젝트 조회
kubectl get pods -A                          # 전체 네임스페이스
kubectl get deployments,services -n myns
kubectl describe pod myapp-pod-xxx

# 배포
kubectl apply -f deployment.yaml             # 선언적 적용
kubectl rollout status deployment/myapp      # 배포 상태 확인
kubectl rollout undo deployment/myapp        # 롤백

# 디버깅
kubectl logs -f myapp-pod-xxx
kubectl exec -it myapp-pod-xxx -- bash
kubectl port-forward svc/myapp 8080:8000     # 로컬 포트 포워딩
```

---

## 8. 관리형 Kubernetes 서비스

직접 컨트롤 플레인을 운영할 필요 없이 클라우드 벤더가 관리.

| 서비스 | 벤더 | 특징 |
|--------|------|------|
| EKS (Elastic Kubernetes Service) | [[AWS]] | AWS 생태계(IAM, ALB) 긴밀 통합 |
| AKS (Azure Kubernetes Service) | [[Azure]] | Azure AD, Azure DevOps 연동 |
| GKE (Google Kubernetes Engine) | Google | Kubernetes 원조 개발사. Autopilot 모드 |

---

## 9. CI/CD 연동

[[CI-CD]] 파이프라인에서 Kubernetes 배포 흐름:

```
코드 Push
  → [[GitHub Actions]] 빌드·테스트
  → Docker 이미지 빌드·레지스트리 Push
  → kubectl apply 또는 Helm upgrade
  → Kubernetes Rolling Update
  → 헬스체크 통과 시 완료
```

[[Infrastructure as Code]] 도구(Terraform, Pulumi)로 클러스터 자체도 코드로 관리 가능.

---

## 참고

- [[Docker]] — 컨테이너 이미지 빌드·실행 기반
- [[CI-CD]] — 자동화된 배포 파이프라인
- [[Infrastructure as Code]] — 클러스터 인프라의 코드화
- [[AWS]] — EKS 관리형 Kubernetes 서비스
- [[Azure]] — AKS 관리형 Kubernetes 서비스
