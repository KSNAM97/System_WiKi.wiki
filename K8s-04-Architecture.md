# 쿠버네티스 아키텍처

> Control Plane·Worker Node 컴포넌트 역할, 클러스터 동작 흐름, Namespace, ResourceQuota, LimitRange

## 전체 구조 개요

쿠버네티스 클러스터는 **Control Plane**과 **Worker Node**로 구성된다.

```
개발자 PC
  └─ kubectl → API Server

Control Plane (k8s-master)
  ├─ kube-apiserver   : 모든 요청의 중앙 관문
  ├─ etcd             : 클러스터 상태 저장소
  ├─ kube-scheduler   : Pod 배치 노드 결정
  └─ controller-manager : 원하는 상태 유지

Worker Node (k8s-worker1, k8s-worker2)
  ├─ kubelet          : 현장 에이전트
  ├─ kube-proxy       : 서비스 네트워크 관리
  └─ containerd       : 컨테이너 런타임
```

---

## Control Plane 컴포넌트

### 1) kube-apiserver

- 쿠버네티스의 **모든 요청이 반드시 거치는 중앙 관문**
- kubectl 요청 수신 → 인증(Authentication) → 권한 확인(Authorization) → 유효성 검사 → etcd 저장
- 다른 컴포넌트들은 API Server를 통해서만 통신 (단일 진입점)

### 2) etcd

- 클러스터의 모든 상태 정보를 저장하는 **Key-Value 분산 저장소**
- 저장 항목: Pod, Deployment, ReplicaSet, Service, ConfigMap, Secret, Node, Namespace 정보

### 3) kube-scheduler

- 새로 생성될 Pod를 **어떤 Worker Node에 배치할지 결정**
- Pod를 직접 실행하지 않고 배치할 노드만 결정 후 API Server에 반영

배치 판단 기준:
- Node의 CPU/Memory 여유
- Pod의 resource request/limit
- nodeSelector, affinity/Anti-Affinity, taint/toleration
- 기존 실행 중인 Pod 분포

### 4) kube-controller-manager

- 클러스터의 **현재 상태(Current State)**를 감시하여 **원하는 상태(Desired State)**와 비교 후 자동 조정
- 상태가 다르면 Pod 생성/삭제 요청을 API Server에 전달

포함된 주요 컨트롤러:
- Deployment Controller, ReplicaSet Controller
- DaemonSet Controller, Node Controller
- Job Controller, CronJob Controller

---

## Worker Node 컴포넌트

### 1) kubelet

- 각 Worker Node에서 실행되는 **Kubernetes 에이전트** (데몬 형태)
- API Server에서 자신의 Node에 배정된 Pod 정보를 Watch 방식으로 감시
- 컨테이너 런타임(containerd)에 컨테이너 생성/실행/중지 요청
- Pod 및 Node 상태를 API Server에 보고

### 2) kube-proxy

- Service로 들어온 트래픽을 적절한 Pod로 전달
- iptables / ipvs 규칙을 이용한 L4 레벨 트래픽 제어
- 각 Node마다 하나씩 실행 (DaemonSet)

### 3) Container Runtime (containerd)

- **실제 컨테이너를 실행하는 엔진**
- 이미지 Pull, 컨테이너 생성/실행/종료/삭제 담당
- kubelet이 CRI(Container Runtime Interface)를 통해 요청 전달

---

## 클러스터 동작 흐름

```
0) 개발자: Docker로 이미지 빌드 → Registry(Docker Hub)에 Push
1) kubectl apply -f pod.yaml  →  API Server 접수
2) API Server: 권한 확인 + 유효성 검사 + etcd 저장 (Pod: Pending 상태)
3) Controller Manager: 현재 상태 vs 원하는 상태 비교, 차이 발생 시 Pod 생성 요청
4) Scheduler: 적합한 Worker Node 선택 → API Server에 배치 정보 업데이트
5) 해당 Worker Node의 kubelet이 감지 → containerd에 컨테이너 실행 지시
6) containerd: 이미지 Pull → 컨테이너 생성·실행
7) kubelet: Pod 상태 Running을 API Server에 보고
```

---

## Namespace

클러스터 안에서 리소스를 논리적으로 분리하는 가상 공간이다.

### 특징

- **분리(격리)**: dev, test, prod 환경 분리
- **이름 충돌 방지**: 같은 이름의 리소스를 서로 다른 Namespace에 생성 가능
- **권한/자원 제한**: RBAC(접근 권한), ResourceQuota(자원 총량) 적용 단위

### Namespace에 속하는 리소스

| 속하는 리소스 | 클러스터 전체 공용 |
|-------------|----------------|
| Pod, Deployment, ReplicaSet | Node |
| Service, ConfigMap, Secret | PersistentVolume (PV) |
| Ingress, Job, CronJob | StorageClass |
|  | Namespace 자체 |

### 기본 Namespace

```bash
kubectl get namespaces
# default        : 기본 작업 공간
# kube-system    : 쿠버네티스 핵심 컴포넌트 (API Server, etcd 등)
# kube-public    : 모든 사용자 접근 가능한 공개 리소스
# kube-node-lease: 노드 상태 정보 (heartbeat)
# kube-flannel   : CNI 플러그인 Pod
```

### kube-system 주요 Pod 설명

```bash
kubectl get pod -n kube-system
```

| Pod | 역할 |
|-----|------|
| **coredns-*** | 클러스터 내부 DNS 역할. Service 이름을 IP로 해석해 주는 핵심 컴포넌트 (이중화 운영) |
| **etcd-k8s-master** | 클러스터의 모든 상태 정보를 저장하는 Key-Value 저장소 |
| **kube-apiserver-k8s-master** | Kubernetes API의 중심. kubectl, Controller, Scheduler 등의 요청을 처리 |
| **kube-controller-manager-k8s-master** | 원하는 상태(Desired State)를 유지하도록 감시. Pod 개수 유지, Node 상태 감시, 자동 복구 |
| **kube-scheduler-k8s-master** | 새로 생성되는 Pod를 어떤 Node에 배치할지 결정 (실제 실행은 하지 않음) |
| **kube-proxy-*** | 각 Node에서 네트워크 통신을 관리. Service로 들어온 트래픽을 실제 Pod로 전달 |

### Namespace 생성 및 사용

```bash
# CLI 방식으로 생성
kubectl create namespace soldesk

# YAML 생성 후 적용
kubectl create namespace soldesk --dry-run=client -o yaml > sol-ns.yaml
kubectl apply -f sol-ns.yaml

# 특정 Namespace에 Pod 생성
kubectl run webserver --image=nginx:latest -n soldesk

# Namespace의 Pod 조회
kubectl get pods -n soldesk
kubectl get pods --all-namespaces

# Namespace 삭제
kubectl delete namespaces soldesk
```

### Namespace Context 변경

매번 `-n` 옵션을 생략하려면 기본 컨텍스트 Namespace를 변경한다.

```bash
# 새 context 생성 (soldesk를 기본 namespace로)
kubectl config set-context soldesk@kubernetes \
  --cluster=kubernetes \
  --user=kubernetes-admin \
  --namespace=soldesk

# context 전환
kubectl config use-context soldesk@kubernetes

# 원복
kubectl config use-context kubernetes-admin@kubernetes

# 현재 설정 확인
kubectl config view
```

---

## ResourceQuota (네임스페이스 전체 제한)

네임스페이스 전체에 걸리는 자원 총량 제한이다.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: rq-example
  namespace: resource
spec:
  hard:
    pods: "10"              # 최대 Pod 개수
    requests.cpu: "2"       # CPU 요청 총합 제한
    requests.memory: 2Gi    # 메모리 요청 총합 제한
    limits.cpu: "4"         # CPU 사용 최대 총합 제한
    limits.memory: 4Gi      # 메모리 사용 최대 총합 제한
    services: "5"           # 최대 Service 개수
```

```bash
kubectl apply -f resourcequota.yaml
kubectl get resourcequotas -n resource
kubectl describe resourcequotas -n resource
```

---

## LimitRange (Pod/컨테이너 개별 제한)

개별 Pod 또는 컨테이너에 적용되는 자원 규칙이다.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: lr-example
  namespace: resource
spec:
  limits:
  - type: Container
    min:
      cpu: "100m"
      memory: "128Mi"
    max:
      cpu: "500m"
      memory: "512Mi"
    default:           # requests/limits 미지정 시 자동 적용
      cpu: "200m"
      memory: "256Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
```

### ResourceQuota vs LimitRange

| 항목 | ResourceQuota | LimitRange |
|------|--------------|------------|
| 적용 범위 | 네임스페이스 전체 | Pod/컨테이너 하나 |
| 목적 | 전체 자원 총량 통제 | Pod 크기 규격화 |
| 예시 | 총 Pod 10개, CPU 합계 2코어 | 컨테이너 메모리 128Mi~512Mi |

> 조합 운영: LimitRange로 Pod 모양을 통제 + ResourceQuota로 네임스페이스 전체 규모 통제

---

## 관련 페이지

- [K8s-02-Installation.md](K8s-02-Installation.md) — 쿠버네티스 설치
- [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation.md) — Pod 생성 및 관리
- [K8s-05-Pod-Concepts.md](K8s-05-Pod-Concepts.md) — Pod 개념과 동작 원리
