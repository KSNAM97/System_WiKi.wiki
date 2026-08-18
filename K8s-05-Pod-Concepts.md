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
| 실패 시 동작 | 트래픽 차단 | 컨테이너 재시작 |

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

## 관련 페이지

- [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation.md) — Pod 생성 및 관리
- [K8s-04-Architecture.md](K8s-04-Architecture.md) — 쿠버네티스 아키텍처
- [K8s-01-Overview.md](K8s-01-Overview.md) — 쿠버네티스 개요
