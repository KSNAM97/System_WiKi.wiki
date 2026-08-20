# 쿠버네티스 Pod 생성 및 관리

> kubectl 명령어 구조, Pod·Deployment 생성·조회·삭제, 커스텀 이미지 빌드 및 배포

## kubectl 명령어 구조

```
kubectl  [Command]  [Type]  [Name]  [Flags]
```

| 요소 | 설명 | 예시 |
|------|------|------|
| **Command** | 수행할 동작 | get, describe, create, delete, apply, logs, exec |
| **Type** | 리소스 종류 | pods, deployment, node, namespace(ns) |
| **Name** | 리소스 이름 | webserver, sol-deploy |
| **Flags** | 추가 옵션 | -o wide, -n kube-system, -f web.yaml |

### 주요 Flags

| 짧은 옵션 | 긴 옵션 | 설명 |
|---------|--------|------|
| `-n` | `--namespace` | 특정 네임스페이스 지정 |
| `-o` | `--output` | 출력 형식 지정 (wide, yaml, json) |
| `-f` | `--filename` | YAML 파일 지정 |

---

## kubeconfig

kubectl이 쿠버네티스 API Server와 통신하기 위한 설정 파일이다.

- 위치: `~/.kube/config`
- 포함 정보: API Server 주소, 인증 정보, 클러스터/사용자/컨텍스트 정의
- 파일이 없으면: `The connection to the server localhost:8080 was refused` 오류 발생

---

## Pod 개념

### Pod란

- Kubernetes에서 컨테이너를 실행하기 위한 가장 작은 단위
- Docker에서는 컨테이너가 직접 실행되지만, Kubernetes에서는 컨테이너가 Pod 안에서 실행된다.
- 쿠버네티스는 Pod 단위로 배포·복구·이동·스케일링을 관리한다.

### 컨테이너 대신 Pod를 사용하는 이유

1. 여러 컨테이너를 하나의 실행 단위로 묶기 위해
   - 예: 웹 서버 컨테이너 + 사이드카 로그 수집기(Fluentd) — 반드시 같은 네트워크/스토리지를 공유해야 한다.
2. 쿠버네티스의 스케줄링·관리 단위가 Pod이기 때문에

### Pod의 특징 3가지

1. **IP를 가진다** — Pod가 생성되면 고유한 Pod IP가 하나 생기며, Pod 안의 모든 컨테이너가 이 IP를 공유한다.
2. **네임스페이스(네트워크+파일시스템) 공유** — Pod 내부 컨테이너들은 같은 네트워크(IP, 포트), 같은 localhost, 같은 Volume을 공유한다.
3. **사라졌다가 다시 생길 수 있다** — Pod는 고정된 존재가 아니며, 재시작되면 IP도 달라진다. Deployment 같은 Controller가 관리할 때 자동 복구된다.

### Pod 생명주기

```
Pending → ContainerCreating → Running → Succeeded / Failed / CrashLoopBackOff
```

### Pod와 Node의 관계

- Pod는 반드시 Worker Node 위에서 실행된다.
- 사용자는 실행 위치를 직접 지정하지 않는다.
- 쿠버네티스의 Scheduler가 현재 여유 있는 노드를 골라 Pod를 배치한다.

### 실습 환경 노드 확인

```bash
kubectl api-resources        # 축약 명령어 확인
kubectl get nodes
kubectl get nodes -o wide    # IP, OS, 컨테이너 런타임 포함 상세 출력
```

---

## Pod 생성

### CLI 방식

```bash
# Pod 생성
kubectl run webserver --image=nginx:latest --port 80

# 상태 확인
kubectl get pods
kubectl get pods -o wide

# 상세 정보
kubectl describe pods webserver

# 로그 확인
kubectl logs webserver

# 삭제
kubectl delete pods webserver
```

### YAML 방식

```yaml
# nginx.yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: mynginx
      image: nginx:1.31
      ports:
        - containerPort: 80
```

```bash
# 적용 (create: 이미 있으면 오류 / apply: 없으면 생성, 있으면 업데이트)
kubectl apply -f nginx.yaml
kubectl create -f nginx.yaml

# dry-run으로 사전 검증
kubectl apply -f nginx.yaml --dry-run=client   # 로컬 검증
kubectl apply -f nginx.yaml --dry-run=server   # 서버 검증
```

---

## Deployment 생성 및 관리

Deployment는 Pod를 관리하는 상위 컨트롤러로, 자동 복구·스케일링·롤링업데이트를 제공한다.

- `deployment` (Type): Pod 자동 생성, Pod 개수 유지(replica 관리), Pod 자동 복구, 롤링업데이트, 롤백 기능을 가진 가장 중요한 쿠버네티스 컨트롤러
- `--image=<image>`: Pod 내부에서 실행할 컨테이너 이미지를 지정한다. Deployment는 내부적으로 Pod 템플릿을 만들면서 해당 이미지를 설정한다.
- `--replicas=N`: Deployment가 생성해야 할 Pod 개수를 지정한다. Pod 하나가 죽으면 자동으로 새 Pod를 생성하여 항상 N개를 유지한다.

```bash
# Deployment 생성 (replicas=3)
kubectl create deployment sol-deploy --image=nginx:latest --replicas=3

# 조회
kubectl get deployments
kubectl get pods -o wide

# 스케일 조정
kubectl scale deployment sol-deploy --replicas=5

# 수정 (vi 에디터로 직접 편집)
kubectl edit deployments.apps sol-deploy

# 삭제 (Deployment 삭제 시 하위 Pod도 모두 삭제)
kubectl delete deployments.apps sol-deploy
```

### Deployment 조회 컬럼

| 컬럼 | 설명 |
|------|------|
| NAME | Deployment 이름 |
| READY | Running/목표 Pod 수 |
| UP-TO-DATE | 최신 버전으로 업데이트된 Pod 수 |
| AVAILABLE | 요청을 받을 준비가 된 Pod 수 |
| AGE | 생성 후 경과 시간 |

---

## 커스텀 이미지 빌드 및 K8s 배포

### 전체 흐름

```
이미지 빌드 → docker tag → Docker Hub push → kubectl 배포 → Pod 실행
```

### 1) Dockerfile 작성

```dockerfile
FROM nginx:1.31

RUN apt-get update && apt-get install -y curl iputils-ping iproute2 vim

ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

COPY index.html /usr/share/nginx/html/index.html
```

### 2) 빌드 및 Hub push

```bash
# 빌드
docker build -t custom-nginx-web:1.31 .

# Hub용 태그 추가
docker tag custom-nginx-web:1.31 <dockerhub_id>/custom-nginx-web:1.31

# 로그인 후 Push
docker login
docker push <dockerhub_id>/custom-nginx-web:1.31
```

### 3) K8s에 배포

```bash
# Pod 생성
kubectl run custom-nginx-web-pod --image=<dockerhub_id>/custom-nginx-web:1.31 --port 80

# Deployment로 배포 (실무 방식)
kubectl create deployment nginx-custom-deploy \
  --image=<dockerhub_id>/custom-nginx-web:1.31 \
  --replicas=3
```

### 4) YAML로 Deployment 정의

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-custom-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-custom
  template:
    metadata:
      labels:
        app: nginx-custom
    spec:
      containers:
        - name: nginx
          image: <dockerhub_id>/custom-nginx-web:1.31
```

---

## ResourceQuota (네임스페이스 전체 제한)

네임스페이스 전체에 걸리는 자원 총량 제한이다.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: rq-pod-count
  namespace: resource
spec:
  hard:
    pods: "2"              # 최대 Pod 개수
    requests.cpu: "1"      # CPU 요청 총합 제한
    requests.memory: 2Gi   # 메모리 요청 총합 제한
    limits.cpu: "4"        # CPU 사용 최대 총합 제한
    limits.memory: 4Gi     # 메모리 사용 최대 총합 제한
    services: "5"          # 최대 Service 개수
```

```bash
kubectl apply -f rq.yaml
kubectl get resourcequotas -n resource
kubectl describe resourcequotas -n resource
# Hard = 허용된 최대 한도, Used = 현재 사용 중인 수량
```

> pods 제한 초과 시: `Error from server (Forbidden): pods "pod-name" is forbidden: exceeded quota`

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
    default:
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

> 조합 운영: LimitRange로 Pod 모양을 통제 + ResourceQuota로 네임스페이스 전체 규모를 통제

---

## 관련 페이지

- [K8s-02-Installation.md](K8s-02-Installation.md) — 쿠버네티스 설치
- [K8s-04-Architecture.md](K8s-04-Architecture.md) — 쿠버네티스 아키텍처
- [K8s-05-Pod-Concepts.md](K8s-05-Pod-Concepts.md) — Pod 개념과 동작 원리
