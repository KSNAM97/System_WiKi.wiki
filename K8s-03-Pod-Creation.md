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

## 관련 페이지

- [K8s-02-Installation.md](K8s-02-Installation.md) — 쿠버네티스 설치
- [K8s-04-Architecture.md](K8s-04-Architecture.md) — 쿠버네티스 아키텍처
- [K8s-05-Pod-Concepts.md](K8s-05-Pod-Concepts.md) — Pod 개념과 동작 원리
