# 쿠버네티스 Controller

> Reconciliation Loop 원리, ReplicationController·ReplicaSet·Deployment·DaemonSet·StatefulSet·Job·CronJob 개념과 실습

## Controller란

쿠버네티스에서 **현재 상태(Current State)**를 감시하여 **원하는 상태(Desired State)**로 자동 조정하는 관리자 역할이다.

### Reconciliation Loop (상태 동기화 루프)

```
1) 사용자가 YAML로 원하는 상태 선언   (예: Pod 3개 유지)
2) Controller가 현재 상태를 계속 감시
3) 현재 상태 vs 원하는 상태 비교
4) 차이가 있으면 자동 조정
   - 부족하면 생성 / 많으면 삭제 / 죽었으면 재생성
5) 위 과정을 무한 반복
```

### 대표 Controller 종류

| Controller | 역할 |
|-----------|------|
| ReplicationController | Pod 개수 유지 (구형) |
| ReplicaSet | Pod 개수 유지 (현재 표준) |
| Deployment | RS 관리 + Rolling Update + Rollback |
| DaemonSet | 노드마다 Pod 1개씩 유지 |
| StatefulSet | 상태 있는 앱 (고정 이름·PVC·순서) |
| Job | 한 번 실행 후 종료 |
| CronJob | 일정 주기로 Job 실행 |

---

## 파드 3개 요청 시 쿠버네티스 동작 순서

```
1단계. API Server   : 요청 수신 → 검증 → etcd 저장 (Pod 3개 필요 기록)
2단계. Controller   : etcd 감시 → Pod 0개 확인 → API Server에 Pod 3개 생성 요청
3단계. API Server   : Pod 객체 3개 생성 → etcd 저장 (아직 어느 노드에도 배치 X)
4단계. Scheduler    : nodeName 없는 Pod 발견 → 노드 리소스 확인 → 배치 결정
5단계. API Server   : 배치 결과를 etcd에 저장
6단계. kubelet      : 자기 노드에 배정된 Pod 감지 → containerd에 컨테이너 실행 요청
```

> Controller는 Pod 개수 유지가 역할이고, Scheduler는 배치 결정만 한다. **실제로 Pod를 만드는 주체는 kubelet이다.**

---

## ReplicationController (RC)

Label 기반으로 Pod 개수를 일정하게 유지하는 컨트롤러. 현재는 ReplicaSet으로 대체되어 실무에서 거의 사용하지 않는다.

### 핵심 구성 요소

| 필드 | 설명 |
|------|------|
| `replicas` | 유지할 Pod 목표 개수 |
| `selector` | 관리 대상 Pod를 선택하는 라벨 (equality 기반) |
| `template` | Pod 부족 시 생성할 Pod 설계도 |

> `selector`와 `template.metadata.labels`는 반드시 같은 값이어야 한다. 다르면 Pod를 무한 생성한다.

### YAML 예제

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: rc-nginx
spec:
  replicas: 3
  selector:
    app: webui          # selector와 template.labels가 반드시 일치해야 함
  template:
    metadata:
      labels:
        app: webui
    spec:
      containers:
      - name: nginx-container
        image: nginx:1.31
        ports:
        - containerPort: 80
```

### 주요 명령어

```bash
kubectl apply -f rc-nginx.yaml
kubectl get rc
kubectl get pods --show-labels

# Pod 개수 변경
kubectl edit rc rc-nginx          # spec.replicas 수정
kubectl scale rc rc-nginx --replicas=5

# RC 삭제 (Pod도 함께 삭제)
kubectl delete rc rc-nginx
```

### RC의 한계

- Rolling Update 기능 부족 → **ReplicaSet / Deployment** 사용 권장

---

## ReplicaSet (RS)

RC와 동일하게 Pod 개수를 유지하지만, **set-based selector**(matchExpressions)를 지원해 더 유연하다.

### RC와 차이점

| 항목 | ReplicationController | ReplicaSet |
|------|----------------------|------------|
| selector 방식 | equality 기반 (`=`) | matchLabels + matchExpressions |
| 현재 표준 | X | O |

### matchExpressions selector

```yaml
selector:
  matchLabels:
    app: webui
  matchExpressions:
  - key: version
    operator: In
    values:
    - "2.1"
    - "2.2"
```

| operator | 의미 |
|----------|------|
| `In` | 값이 목록 중 하나에 포함 |
| `NotIn` | 값이 목록에 없음 |
| `Exists` | 해당 key가 존재하기만 하면 참 |
| `DoesNotExist` | 해당 key가 없으면 참 |

### YAML 예제

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: rs-nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webui
  template:
    metadata:
      name: nginx-pod
      labels:
        app: webui
    spec:
      containers:
      - name: nginx-container
        image: nginx:1.31
```

### 주요 명령어

```bash
kubectl apply -f rs-nginx.yaml
kubectl get rs
kubectl get pods --show-labels

# 스케일 조정
kubectl scale rs rs-nginx --replicas=5

# Controller만 삭제 (Pod는 유지)
kubectl delete rs rs-nginx --cascade=orphan

# Controller와 Pod 함께 삭제
kubectl delete rs rs-nginx
```

### selector 주의사항

- selector가 너무 넓으면 다른 용도의 Pod까지 관리 대상으로 흡수될 수 있다.
- 라벨을 변경하면 관리 대상에 즉시 포함/제외된다.
- 수동 Pod의 라벨이 selector에 매치되면 RS가 초과 개수로 판단하여 삭제한다.

### RS 라벨 변경 실습 — 편입과 제외

**라벨 변경으로 편입 (제외된 Pod를 RS 관리 대상에 포함)**

```bash
# env=dev 였던 Pod를 env=stage로 변경 → RS selector(env In [prod,stage])에 매치
kubectl label pod p-dev env=stage --overwrite
# → RS Pod 수 초과 판단 → p-dev 자동 삭제 (RS는 설정된 replicas 개수를 유지)
```

**라벨 변경으로 제외 (RS 관리 Pod를 독립 Pod로 분리)**

```bash
# RS가 관리하던 Pod의 env를 test로 변경 → selector에서 제외
kubectl label pod rs-lab-a-or-56l95 env=test --overwrite
# → RS Pod 수 부족 판단 → 새 Pod 자동 생성
# → 기존 Pod(rs-lab-a-or-56l95)는 RS 제어 밖 독립 Pod로 남음
```

> 핵심: RS는 selector에 매치되는 Pod 수를 항상 replicas와 맞춘다.  
> 편입 → 초과 → RS가 삭제 / 제외 → 부족 → RS가 새 Pod 생성

### selector 설계 주의 — 너무 넓은 selector 사고

```bash
# 위험한 설계: selector가 app=web 하나라서 다른 용도 Pod까지 흡수 가능
# 안전한 설계: selector에 app=web AND team=a 처럼 복수 조건 사용
kubectl get rs rs-b -o wide
# SELECTOR: app=web,team=a
```

---

## Deployment

`Pod 생성 + 개수 유지 + 무중단 업데이트 + 버전 관리 + 롤백`을 하나의 컨트롤러로 제공한다.

### 내부 구조

```
Deployment
└ ReplicaSet (현재 버전)
    └ Pod / Pod / Pod
└ ReplicaSet (이전 버전, 이력용)
```

### 업데이트 전략 (strategy.type)

| 전략 | 설명 | 특징 |
|------|------|------|
| `RollingUpdate` (기본) | 기존 Pod를 순차적으로 교체 | 무중단 배포, 잠시 구버전/신버전 혼재 |
| `Recreate` | 모든 기존 Pod 삭제 후 새 Pod 생성 | 다운타임 발생, 구버전/신버전 혼재 없음 |

#### Recreate 전략 YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-recreate
spec:
  replicas: 3
  strategy:
    type: Recreate     # 모든 Pod 삭제 후 재생성
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx-container
        image: nginx:1.31
```

```
Recreate 진행 과정:
업데이트 전: [ OLD ][ OLD ][ OLD ]
삭제 중:     [     ][     ][     ]  ← 모든 Old Pod 종료 (서비스 중단)
생성 중:     [ NEW ][ NEW ][ NEW ]  ← 새 버전으로 재생성
```

**Recreate 사용 사례**: 구버전과 신버전이 동시에 실행되면 안 되는 경우 (DB 스키마 변경, 단일 인스턴스만 허용하는 프로세스 등)

### YAML 예제 (RollingUpdate)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-update
spec:
  replicas: 3
  revisionHistoryLimit: 5   # 이전 ReplicaSet 이력 보관 수
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1           # 추가 생성 허용 Pod 수 (퍼센트도 가능: "25%")
      maxUnavailable: 1     # 동시에 내려가도 되는 Pod 수 (0으로 설정 시 무중단 보장)
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx-container
        image: nginx:1.31
        ports:
        - containerPort: 80
```

### Rolling Update

```bash
# 이미지 버전 변경 → Rolling Update 자동 실행
kubectl set image deployments deploy-update nginx-container=nginx:1.31.1

# 진행 상태 확인
kubectl rollout status deployment deploy-update

# 변경 이력 기록 (annotation 방식 권장)
kubectl annotate deployment deploy-update \
  kubernetes.io/change-cause="nginx:1.31 → nginx:1.31.1 업데이트" --overwrite
```

**Rolling Update 발생 조건**: `spec.template` 내용 변경 시 (이미지, 환경변수, 포트, 볼륨 등)

```
업데이트 전: [ OLD ][ OLD ][ OLD ]
업데이트 중: [ NEW ][ OLD ][ OLD ]  →  [ NEW ][ NEW ][ OLD ]
업데이트 후: [ NEW ][ NEW ][ NEW ]
```

### Rollback

```bash
# 배포 이력 확인
kubectl rollout history deployment deploy-update
kubectl rollout history deployment deploy-update --revision=2

# 이전 버전으로 롤백
kubectl rollout undo deployment deploy-update

# 특정 버전으로 롤백
kubectl rollout undo deployment deploy-update --to-revision=1
```

> 롤백하면 해당 Revision의 설정이 새 Revision 번호로 기록되고, 원래 Revision은 목록에서 사라진다.

### rollout pause / resume

```bash
# Rolling Update 일시 중지
kubectl rollout pause deployment deploy-update

# pause 중에도 설정 변경 가능 (실제 교체는 발생 안 함)
kubectl set image deployments deploy-update nginx-container=nginx:1.31.3

# Rolling Update 재개
kubectl rollout resume deployment deploy-update
```

**사용 목적**: 이미지·환경변수·리소스 등 여러 설정을 한꺼번에 변경 후 한 번의 Rolling Update로 적용할 때

---

## DaemonSet

클러스터의 **각 노드마다 Pod를 1개씩** 자동으로 배치·유지하는 컨트롤러.

### 사용 사례

- 로그 수집 에이전트
- 모니터링 에이전트 (CPU/메모리/디스크)
- CNI 네트워크 플러그인 (예: Flannel)
- 노드 보안/감사 에이전트

### Deployment vs DaemonSet

| 항목 | Deployment | DaemonSet |
|------|-----------|-----------|
| 목적 | 서비스 트래픽 처리 | 노드 공통 기능 |
| replicas | 사용자 지정 | 노드 수에 의해 자동 결정 |
| 스케줄링 | 분산 배치 | 노드당 1개 |

### YAML 예제

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: daemonset-nginx
  annotations:
    kubernetes.io/change-cause: "nginx 1.31 첫 배포"  # 초기 배포 시 미리 설정
spec:
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx-container
        image: nginx:1.31
```

### 주요 명령어

```bash
kubectl create -f daemonset-nginx.yaml
kubectl get daemonset
kubectl get pods -o wide

# Rolling Update (이미지 변경)
kubectl edit ds daemonset-nginx

# 이력 확인 및 기록 (ControllerRevision 기반)
kubectl rollout history daemonset daemonset-nginx
kubectl annotate daemonset daemonset-nginx \
  kubernetes.io/change-cause="nginx 1.31 → 1.31.1 업데이트" --overwrite

# Rollback
kubectl rollout undo daemonset daemonset-nginx

# 삭제
kubectl delete ds daemonset-nginx
```

> DaemonSet은 Deployment처럼 ReplicaSet으로 이력을 관리하지 않고 **ControllerRevision**을 사용한다. 첫 Revision은 YAML에 annotation을 미리 설정해야 change-cause가 기록된다.

---

## StatefulSet

**상태(State)가 있는 애플리케이션**을 안정적으로 운영하기 위한 컨트롤러. 각 Pod의 고유한 이름과 순서를 유지한다.

### Deployment vs StatefulSet

| 항목 | Deployment | StatefulSet |
|------|-----------|-------------|
| Pod 이름 | 랜덤 해시 (`web-abc12-xyz`) | 고정 번호 (`db-0`, `db-1`) |
| 저장소 | 여러 Pod가 PVC 공유 (충돌 주의) | Pod마다 전용 PVC 자동 생성 |
| 생성/삭제 순서 | 무작위 | 생성: 0→1→2 / 삭제: 2→1→0 |
| 업데이트 | 빠른 순차 업데이트 | 순서 보장 업데이트 |

### 사용 사례

- 데이터베이스 (MySQL, MariaDB, PostgreSQL)
- 분산 시스템 (Kafka, ZooKeeper, Elasticsearch)
- Redis Cluster

### YAML 예제

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: sf-nginx
spec:
  replicas: 3
  serviceName: sf-service         # Headless Service 이름 연결
  podManagementPolicy: OrderedReady  # 순서대로 생성/삭제 (기본값)
  # podManagementPolicy: Parallel    # 병렬 생성
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx-container
        image: nginx:1.31
        volumeMounts:
        - name: www-data
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:             # Pod별 PVC 자동 생성
  - metadata:
      name: www-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: "standard"
      resources:
        requests:
          storage: 1Gi
```

#### volumeClaimTemplates 동작 방식

```
sf-nginx-0 → PVC: www-data-sf-nginx-0 (자동 생성)
sf-nginx-1 → PVC: www-data-sf-nginx-1 (자동 생성)
sf-nginx-2 → PVC: www-data-sf-nginx-2 (자동 생성)
```

- Pod마다 독립 PVC가 생성되어 데이터가 격리된다 (Deployment와 달리 PVC 충돌 없음).
- Pod를 삭제해도 PVC는 자동 삭제되지 않는다. 재생성된 Pod는 기존 PVC에 다시 연결된다.
- StatefulSet 자체를 삭제해도 PVC는 남는다. 완전 초기화하려면 PVC를 별도로 삭제해야 한다.

```bash
# PVC 확인
kubectl get pvc

# StatefulSet 삭제 후에도 PVC는 남아있음
kubectl delete statefulset sf-nginx
kubectl get pvc  # PVC는 여전히 존재

# 완전 삭제
kubectl delete pvc www-data-sf-nginx-0 www-data-sf-nginx-1 www-data-sf-nginx-2
```

### podManagementPolicy

| 값 | 설명 |
|----|------|
| `OrderedReady` (기본) | 앞 Pod가 Ready 되어야 다음 Pod 생성 |
| `Parallel` | 모든 Pod를 병렬로 생성 |

### Headless Service

StatefulSet Pod끼리 고정된 DNS 이름으로 통신하기 위한 서비스.

```
<pod이름>.<서비스이름>.<네임스페이스>.svc.cluster.local
예) db-0.db-headless.default.svc.cluster.local
```

### 주요 명령어

```bash
kubectl apply -f statefulset-exam.yaml
kubectl get statefulset
kubectl get pods   # sf-nginx-0, sf-nginx-1, sf-nginx-2

# 스케일 조정
kubectl scale statefulset sf-nginx --replicas=5

# Rolling Update (이미지 변경)
kubectl edit statefulsets sf-nginx
```

> Pod를 삭제해도 PVC는 남는다. 완전 초기화하려면 PVC도 별도로 삭제해야 한다.

---

## Job Controller

**한 번 실행하고 끝나는 작업**을 위한 컨트롤러. 성공하면 종료하고, 실패하면 재시도한다.

### Pod vs Job

```bash
# 일반 Pod로 실행하면 종료 후 CrashLoopBackOff 발생 (계속 재시작)
kubectl run jobpod --image=centos:7 --command sleep 5

# Job으로 실행하면 완료 후 Completed 상태 유지
kubectl create -f job.yaml
```

### YAML 예제

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: job-example
spec:
  completions: 1      # 성공해야 하는 횟수 (기본: 1)
  parallelism: 1      # 동시 실행 Pod 수 (기본: 1)
  backoffLimit: 3     # 실패 시 재시도 횟수 (기본: 6)
  template:
    spec:
      containers:
      - name: job-container
        image: centos:7
        command:
        - /bin/sh
        - -c
        - echo "Job Done"; sleep 5
      restartPolicy: Never   # Job에서는 Never 또는 OnFailure
```

### 주요 명령어

```bash
kubectl get jobs
kubectl get pods
kubectl logs <job-pod-name>
kubectl delete job job-example
```

---

## CronJob

**일정 주기로 Job을 자동 실행**하는 컨트롤러. Linux crontab 형식의 스케줄을 사용한다.

### YAML 예제

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: cronjob-exam
spec:
  schedule: "* * * * *"              # cron 형식 스케줄 (매 분 실행)
  startingDeadlineSeconds: 500       # 스케줄 시간 내 시작 못하면 실패 처리
  concurrencyPolicy: Allow           # 동시 실행 정책
  successfulJobsHistoryLimit: 3      # 성공 Job 보관 수
  failedJobsHistoryLimit: 2          # 실패 Job 보관 수
  jobTemplate:
    spec:
      backoffLimit: 0
      template:
        spec:
          containers:
          - name: hello-busybox
            image: busybox
            args:
            - /bin/sh
            - -c
            - date; echo Hello; sleep 10; echo Bye; date
          restartPolicy: Never
```

### concurrencyPolicy

| 값 | 설명 | 적합한 상황 |
|----|------|------------|
| `Allow` (기본) | 이전 Job이 실행 중이어도 새 Job 생성 | 로그 수집, 통계 집계 |
| `Forbid` | 이전 Job이 실행 중이면 새 Job 실행 안 함 | 파일 이동/삭제, 데이터 무결성 필요 작업 |

### 주요 명령어

```bash
kubectl apply -f cronjob-exam.yaml
kubectl get cronjobs
kubectl get jobs
kubectl get pods
kubectl logs <cronjob-pod-name>
kubectl delete cronjob cronjob-exam
```

---

## 관련 페이지

- [K8s-04-Architecture.md](K8s-04-Architecture) — 쿠버네티스 아키텍처
- [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation) — Pod·Deployment 생성 및 관리
- [K8s-05-Pod-Concepts.md](K8s-05-Pod-Concepts) — Pod 개념과 동작 원리
