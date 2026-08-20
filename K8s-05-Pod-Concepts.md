# 쿠버네티스 Pod 개념과 동작 원리

> Pod 구조, Single/Multi Container Pod, 생명주기, livenessProbe (httpGet·tcpSocket·exec)

## Pod란

쿠버네티스에서 컨테이너를 실행하는 **가장 작은 배포 단위**이다.

- Docker에서는 컨테이너를 직접 실행하지만, 쿠버네티스에서는 반드시 **Pod 안에 담아** 실행한다.
- 쿠버네티스는 컨테이너가 아닌 **Pod 단위**로 배포·복구·이동·스케일링을 관리한다.

## Pod를 쓰는 이유

여러 컨테이너를 하나의 묶음으로 관리하기 위해서다.

- 예: 웹 서버 컨테이너 + 로그 수집 컨테이너 → 항상 같이 실행, 같은 네트워크 공유 필요
- 이 두 컨테이너를 하나의 Pod에 넣으면 **하나의 덩어리**로 관리 가능

## Pod의 핵심 특징

| 특징 | 설명 |
|------|------|
| **단일 IP** | Pod 생성 시 고유한 Pod IP 할당, 내부 컨테이너 모두 공유 |
| **네트워크 공유** | 같은 Pod 내 컨테이너는 localhost로 서로 통신 |
| **볼륨 공유** | 필요 시 Volume을 연결하여 데이터 공유 가능 |
| **일회성** | 재시작되면 IP 변경, 고정된 존재가 아님 |
| **Worker Node 위에서 실행** | Scheduler가 적합한 노드에 자동 배치 |

---

## Single Container vs Multi Container Pod

### Single Container Pod (일반적)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx-container
    image: nginx:1.31
    ports:
    - containerPort: 80
      protocol: TCP
```

### Multi Container Pod (사이드카 패턴)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multipod
spec:
  containers:
  - name: nginx-container
    image: nginx:1.29.1
    ports:
    - containerPort: 80
  - name: centos-container
    image: centos:7
    command:
    - sleep
    - "10000"
```

```bash
# Multi Pod에서 특정 컨테이너 접속
kubectl exec multipod -c nginx-container -it -- /bin/bash

# 특정 컨테이너 로그 확인
kubectl logs multipod -c nginx-container
```

---

## Pod 생명주기 (Life Cycle)

```
Pending → ContainerCreating → Running → Succeeded / Failed / CrashLoopBackOff
```

| 상태 | 설명 |
|------|------|
| Pending | 노드 배치 대기 중 (이미지 다운로드 포함) |
| ContainerCreating | 컨테이너 생성 중 |
| Running | 컨테이너가 정상 실행 중 |
| Succeeded | 모든 컨테이너가 정상 종료 (Job 등) |
| Failed | 컨테이너가 비정상 종료 |
| CrashLoopBackOff | 컨테이너가 반복적으로 재시작 중 |

---

## Pod 동작 흐름

```
1) kubectl apply -f pod.yaml
2) API Server: 권한 검사 + 유효성 검사 + etcd 저장 (Pending)
3) Scheduler: CPU/메모리 여유, affinity 조건 등으로 Worker Node 선택
4) 선택된 Node의 kubelet: 내 Node에서 실행할 Pod 감지
5) kubelet → containerd에 컨테이너 실행 요청
6) containerd: 이미지 Pull (없으면 Registry에서) → 컨테이너 생성·실행
7) kubelet → API Server에 Running 상태 보고
```

### Pod 실행 이후 지속 감시 (kubelet)

- **컨테이너 프로세스 종료 감지** → 재시작
- **readinessProbe 실패** → 트래픽 차단
- **livenessProbe 실패** → 컨테이너 재시작 (Self-healing)

---

## livenessProbe

컨테이너가 **정상적으로 살아있는지** 쿠버네티스가 주기적으로 확인하는 기능이다.

- 프로세스가 살아 있어도 응답 불가 상태(데드락, 무한루프)를 감지
- probe 실패 시 kubelet이 컨테이너 종료 후 재생성 (Pod IP 유지, Pod 유지)
- 이것이 **Self-healing Pod**의 핵심 메커니즘

### readinessProbe vs livenessProbe

| | readinessProbe | livenessProbe |
|--|---------------|--------------|
| 질문 | "요청 받을 준비 됐어?" | "살아는 있어?" |
| 실패 시 동작 | Service EndPoint에서 제거 (트래픽 차단) | 컨테이너 재시작 (Self-healing) |
| 컨테이너 재시작 | 없음 | 있음 |
| 주 용도 | 롤링 업데이트 중 준비 완료 신호 / DB 연결 준비 대기 | 데드락, 무한루프 감지 |

---

## readinessProbe 상세

### httpGet readinessProbe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-readiness
spec:
  containers:
  - name: nginx
    image: nginx:1.31
    ports:
    - containerPort: 80
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5    # 컨테이너 시작 후 첫 검사 전 대기
      periodSeconds: 10          # 검사 주기
      successThreshold: 1        # 정상 판정 연속 성공 횟수
      failureThreshold: 3        # 트래픽 차단 트리거 연속 실패 횟수
```

### exec readinessProbe (DB 연결 준비 확인)

```yaml
readinessProbe:
  exec:
    command:
    - /bin/sh
    - -c
    - 'mysql -u root -p$MYSQL_ROOT_PASSWORD -e "SELECT 1" 2>/dev/null'
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

- readinessProbe가 실패하면 Service의 EndPoints 목록에서 해당 Pod IP가 제거되어 트래픽이 들어오지 않는다.
- 성공하면 다시 EndPoints에 추가된다.
- Pod 자체는 Running 상태로 유지되며 컨테이너 재시작은 하지 않는다.

---

## startupProbe

컨테이너가 **시작 단계를 완료했는지** 확인하는 Probe이다. 시작에 오랜 시간이 걸리는 애플리케이션(레거시 앱, 대용량 데이터 로딩)을 위해 사용된다.

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30    # 최대 30회 * periodSeconds(10s) = 300초 대기 허용
  periodSeconds: 10
```

### Probe 실행 순서

```
컨테이너 시작
    ↓
startupProbe 실행 (성공할 때까지)
    ↓ (성공)
livenessProbe + readinessProbe 동시 실행
```

- startupProbe가 성공하기 전까지 livenessProbe와 readinessProbe는 실행되지 않는다.
- startupProbe가 `failureThreshold × periodSeconds` 시간 내에 성공하지 않으면 컨테이너를 재시작한다.
- 정상 시작 후에는 startupProbe를 더 이상 실행하지 않는다.

| Probe | 역할 | 실패 시 동작 |
|-------|------|------------|
| startupProbe | 시작 완료 여부 | 컨테이너 재시작 |
| livenessProbe | 지속 생존 여부 | 컨테이너 재시작 |
| readinessProbe | 트래픽 수용 가능 여부 | Service에서 제거 |

---

## livenessProbe 종류

### 1) httpGet

HTTP 응답 코드 200번대이면 정상 판단. 웹 애플리케이션에 적합.

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 80
  initialDelaySeconds: 10   # 컨테이너 시작 후 대기 시간 (default: 0)
  periodSeconds: 10          # 검사 주기 (default: 10)
  timeoutSeconds: 1          # 응답 타임아웃 (default: 1)
  successThreshold: 1        # 정상 판단 연속 성공 횟수 (default: 1)
  failureThreshold: 3        # 재시작 트리거 연속 실패 횟수 (default: 3)
```

### 2) tcpSocket

지정 포트로 TCP 연결 성공 여부 확인. DB, SSH, Redis 등에 적합.

```yaml
livenessProbe:
  tcpSocket:
    port: 22
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

### 3) exec

컨테이너 내부 명령어 실행 후 exit code 0이면 정상 판단.

```yaml
livenessProbe:
  exec:
    command:
    - /bin/sh
    - -c
    - 'test -f /usr/share/nginx/html/healthy && echo "Liveness OK" >> /tmp/liveness.log'
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 3
```

---

## livenessProbe 실습 예시

### httpGet - health 파일로 상태 확인

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod-liveness
spec:
  containers:
  - name: nginx
    image: konan7979/nginx-liveness:1.0  # /health 파일 포함된 커스텀 이미지
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /health
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 5
      timeoutSeconds: 1
      successThreshold: 1
      failureThreshold: 3
```

```bash
# probe 설정 확인
kubectl describe pods nginx-pod-liveness | grep Liveness

# health 파일 삭제 → probe 실패 → 컨테이너 재시작 확인
kubectl exec nginx-pod-liveness -it -- /bin/bash
rm -rf /usr/share/nginx/html/health

# 재시작 확인
kubectl get pods --watch
```

### tcpSocket - SSH 포트 변경으로 probe 실패 유도

```bash
# SSH 포트를 22 → 2222로 변경
vi /etc/ssh/sshd_config   # Port 2222 설정
pkill sshd
/usr/sbin/sshd

# probe(22포트)가 실패하여 컨테이너 자동 재시작
# 재시작 후 이미지 원본대로 22포트로 복구
```

---

## Dockerfile - health 파일 내장 이미지 예시

```dockerfile
FROM nginx:1.31

ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

COPY health /usr/share/nginx/html/health
```

```bash
docker build -t <id>/nginx-liveness:1.0 .
docker push <id>/nginx-liveness:1.0
```

---

## Pod QoS 클래스 (Quality of Service)

쿠버네티스는 Pod의 리소스 요청(requests)과 제한(limits) 설정에 따라 자동으로 QoS 클래스를 부여한다. 노드 메모리가 부족할 때 어떤 Pod를 먼저 종료할지의 우선순위로 사용된다.

| QoS 클래스 | 조건 | 퇴출 우선순위 |
|------------|------|-------------|
| **Guaranteed** | 모든 컨테이너의 requests == limits (CPU, Memory 모두) | 가장 낮음 (마지막에 종료) |
| **Burstable** | requests < limits, 또는 일부 컨테이너만 설정 | 중간 |
| **BestEffort** | requests/limits 모두 미설정 | 가장 높음 (가장 먼저 종료) |

```bash
# QoS 클래스 확인
kubectl describe pod <pod-name> | grep QoS
kubectl get pod <pod-name> -o jsonpath='{.status.qosClass}'
```

### Guaranteed 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-guaranteed
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        memory: "128Mi"
        cpu: "500m"
      limits:
        memory: "128Mi"    # requests와 동일해야 Guaranteed
        cpu: "500m"
```

### Burstable 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-burstable
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"    # limits > requests → Burstable
        cpu: "500m"
```

### BestEffort 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-besteffort
spec:
  containers:
  - name: nginx
    image: nginx
    # resources 섹션 없음 → BestEffort
```

---

## Init Container (초기화 컨테이너)

Pod가 시작될 때 메인 컨테이너보다 **먼저 실행되는 컨테이너**이다.

### 특징

- 메인 컨테이너보다 먼저 실행되며 순차적으로 실행된다.
- Init Container가 모두 정상 종료되어야만 메인 컨테이너가 실행된다.
- 한 번 실행되고 종료된다.
- Init Container가 실패하면 Pod 전체가 시작되지 않는다.

### 사용 목적 (준비 작업)

- 설정 파일 생성
- DB 연결 가능 여부 확인
- 공용 볼륨에 파일 생성
- 외부 서비스 준비 대기

### 예시 — 메인 컨테이너 실행 지연

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-test-pod
spec:
  initContainers:
  - name: init-sleep
    image: busybox
    command:
    - sh
    - -c
    - |
      echo "init container start"
      sleep 30
      echo "init container end"
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
```

```bash
kubectl create -f init-test-pod.yaml
kubectl get pods -o wide --watch
# Pending → Init:0/1 → PodInitializing → Running 순서로 전환
```

### 예시 — emptyDir 볼륨 공유

Init Container가 파일을 만들고, nginx가 그 파일을 웹 페이지로 사용한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-test-pod
spec:
  volumes:
  - name: shared-data
    emptyDir: {}          # Pod 생성 시 만들어지는 임시 공유 공간
  initContainers:
  - name: init-create-index
    image: busybox:1.36
    command:
    - /bin/sh
    - -c
    - |
      echo "Init Container가 만든 페이지입니다" > /work/index.html
      sleep 30
    volumeMounts:
    - name: shared-data
      mountPath: /work
  containers:
  - name: nginx
    image: nginx:1.29.1
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-data
      mountPath: /usr/share/nginx/html
```

---

## Infra Container (pause)

Pod를 Pod답게 유지하기 위해 **쿠버네티스가 내부적으로 자동 생성**하는 컨테이너이다. 사용자가 YAML로 만들지 않는다.

### 담당 역할

- Pod의 IP 주소 유지
- 네트워크 네임스페이스 유지
- 볼륨 마운트 유지
- 컨테이너 간 통신 공간 유지

> 메인 컨테이너가 재시작되어도 Pod IP가 바뀌지 않는 이유가 바로 Infra Container 덕분이다.

### 동작 흐름

```
Pod 생성 요청 → Infra Container 생성 → 네트워크/IP/볼륨 고정
→ Init Container 실행 → 메인 컨테이너 실행
```

---

## Static Pod

**API Server를 거치지 않고** 각 노드의 kubelet이 직접 관리하는 Pod이다.

### 일반 Pod vs Static Pod

| 구분 | 일반 Pod | Static Pod |
|------|---------|-----------|
| 생성 방법 | kubectl → API Server → Scheduler → kubelet | kubelet이 로컬 YAML 직접 읽어 생성 |
| etcd 저장 | 저장됨 | 직접 저장 안 됨 |
| 노드 배치 | Scheduler가 결정 | 특정 노드에 고정 |
| kubectl 관리 | 가능 | 생성/삭제 불가 |

### 왜 필요한가

- 클러스터가 처음 올라올 때 API Server 자체가 아직 실행되지 않은 상태이다.
- API Server, Scheduler, Controller Manager 같은 핵심 컴포넌트는 API Server 없이도 먼저 실행되어야 한다.
- 이를 위해 kubelet이 `/etc/kubernetes/manifests` 디렉터리를 감시하며 Static Pod로 직접 실행한다.

```bash
ls -l /etc/kubernetes/manifests
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
```

### Static Pod 실습

```bash
# Worker 노드에서 YAML 파일을 manifests 디렉터리에 복사
sudo cp nginx-static-pod.yaml /etc/kubernetes/manifests/

# 마스터에서 확인 (이름에 노드명이 붙음)
kubectl get pods
# nginx-static-pod-k8s-worker1   1/1   Running

# YAML 삭제 시 Pod도 자동 삭제
sudo rm -rf /etc/kubernetes/manifests/nginx-static-pod.yaml
```

---

## 관련 페이지

- [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation.md) — Pod 생성 및 관리
- [K8s-04-Architecture.md](K8s-04-Architecture.md) — 쿠버네티스 아키텍처
- [K8s-01-Overview.md](K8s-01-Overview.md) — 쿠버네티스 개요
