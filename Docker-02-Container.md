# Docker 02 - 도커 컨테이너 & Dockerfile

> Docker 이미지 구조, Dockerfile 문법, 이미지 빌드 및 컨테이너 실행

## Image vs Container 차이

| 구분 | Image | Container |
|------|-------|-----------|
| 상태 | 정적 (Static) | 동적 (실행 중) |
| 변경 | 불가 (Read-Only) | 가능 (Writable Layer 추가) |
| 저장 | Registry / 로컬 | 실행 시 메모리+스토리지 |
| 관계 | 틀(Template) | 틀로 만든 실체 |

### 레이어 구조

```
[Writable Layer]        ← 컨테이너 실행 시 추가 (휘발성)
────────────────
[Image Layer N]         ← COPY, RUN 등 각 명령이 레이어
[Image Layer ...]
[Image Layer 1]         ← FROM (베이스 이미지)
────────────────
[Host Kernel]           ← 공유 (Namespace로 격리)
```

- **Writable Layer**: 컨테이너 실행 중 파일 변경 사항이 기록되는 레이어. 컨테이너 삭제 시 함께 제거된다.
- **Image Layers**: 읽기 전용, 여러 컨테이너가 공유하므로 디스크를 절약한다.
- **Host Kernel**: 컨테이너는 자체 커널 없이 호스트 커널을 공유하여 가볍고 빠르다.

### 컨테이너 동작 방식 (Linux 커널 기능)

컨테이너는 리눅스 커널의 세 가지 기능을 이용해 격리된 환경을 만든다.

| 기능 | 설명 |
|------|------|
| **Namespaces** | PID, 네트워크, 파일 시스템을 컨테이너별로 분리하여 독립된 공간처럼 보이게 함 |
| **Cgroups** | CPU, 메모리, 네트워크 등 자원 사용량을 제한하여 특정 컨테이너의 자원 독점을 방지 |
| **UnionFS** | 읽기 전용 이미지 레이어 위에 쓰기 가능 레이어를 합쳐 하나의 파일시스템처럼 보이게 함 |

---

## 기본 명령

```bash
# 이미지 검색 (Docker Hub)
docker search nginx

# 이미지 다운로드
docker pull nginx

# 이미지 목록
docker images

# 컨테이너 실행
docker run -d --name web -p 80:80 nginx

# 컨테이너 실행 후 자동 삭제 (테스트용)
docker run --rm --name test nginx

# 컨테이너 상세 정보
docker inspect web

# 컨테이너 중지/삭제
docker stop web
docker rm web

# 이미지 삭제
docker rmi nginx
```

---

## Dockerfile 문법

| 명령 | 설명 | 예시 |
|------|------|------|
| `FROM` | 베이스 이미지 지정 | `FROM ubuntu:22.04` |
| `LABEL` | 메타데이터 추가 | `LABEL maintainer="admin@example.com"` |
| `RUN` | 명령 실행 (레이어 생성) | `RUN apt-get install -y nginx` |
| `COPY` | 호스트 파일 → 컨테이너 | `COPY ./app /app` |
| `ADD` | COPY + URL/압축파일 지원 | `ADD app.tar.gz /app` |
| `WORKDIR` | 작업 디렉터리 설정 | `WORKDIR /app` |
| `ENV` | 환경변수 설정 | `ENV PORT=8080` |
| `VOLUME` | 볼륨 마운트 포인트 선언 | `VOLUME /data` |
| `USER` | 실행 사용자 지정 | `USER nobody` |
| `EXPOSE` | 컨테이너 포트 문서화 | `EXPOSE 80` |
| `CMD` | 기본 실행 명령 (override 가능) | `CMD ["nginx", "-g", "daemon off;"]` |
| `ENTRYPOINT` | 고정 실행 명령 | `ENTRYPOINT ["python", "app.py"]` |
| `HEALTHCHECK` | 상태 확인 | `HEALTHCHECK CMD curl -f http://localhost/` |

### CMD vs ENTRYPOINT

```dockerfile
# CMD: docker run 시 다른 명령으로 덮어쓸 수 있음
CMD ["nginx", "-g", "daemon off;"]

# ENTRYPOINT: 항상 실행됨, CMD는 인자로 전달됨
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
```

### HEALTHCHECK 상세

컨테이너 프로세스가 살아있어도 Application이 실제로 정상 응답하지 못하는 경우를 감지한다.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD curl -f http://localhost:8080 || exit 1
```

| 옵션 | 설명 | 기본값 |
|------|------|--------|
| `--interval` | 검사 주기 | 30s |
| `--timeout` | 검사 명령 제한 시간 | 30s |
| `--start-period` | 컨테이너 초기화 대기 시간 (이 기간 실패는 카운트 안 함) | 0s |
| `--retries` | 연속 실패 횟수 기준 (unhealthy 판정) | 3 |

**Health Check 상태값**

| 상태 | 설명 |
|------|------|
| `starting` | 초기 검사 진행 중 |
| `healthy` | 정상 |
| `unhealthy` | 연속 실패로 비정상 판정 |

```bash
# 상태 확인
docker ps          # STATUS 열에 (healthy) / (unhealthy) 표시
docker inspect <컨테이너명> | grep Health
```

- `curl`을 사용하려면 Image 내부에 `curl`이 설치되어 있어야 한다.
- `unhealthy` 상태가 되어도 Docker Engine이 자동으로 컨테이너를 재시작하지는 않는다.  
  자동 복구가 필요하면 Kubernetes의 livenessProbe 또는 `--restart` 정책과 함께 사용한다.

### ARG (빌드 인자)

이미지를 빌드할 때만 사용하는 변수이다. `docker build --build-arg`로 값을 전달하며, 컨테이너 실행 후에는 사용할 수 없다.

```dockerfile
ARG VERSION=1.0
ARG BASE_IMAGE=ubuntu:22.04
FROM ${BASE_IMAGE}
LABEL version=${VERSION}
```

```bash
docker build --build-arg VERSION=2.0 -t myapp:2.0 .
```

- ENV와 달리 빌드 시점에만 존재하므로 보안상 민감한 값(패스워드 등)을 ENV 대신 ARG로 전달하는 경우가 있다.  
  단, `docker history`로 값이 보일 수 있으므로 시크릿 관리 도구 사용을 권장한다.

### ONBUILD

현재 이미지를 베이스 이미지로 사용하는 자식 Dockerfile이 빌드될 때 실행되는 명령을 예약한다.

```dockerfile
# 부모 이미지 Dockerfile (base-node)
FROM node:20
WORKDIR /app
ONBUILD COPY package*.json ./
ONBUILD RUN npm install
ONBUILD COPY . .
```

```dockerfile
# 자식 이미지 Dockerfile
FROM base-node      # ONBUILD 명령이 여기서 자동 실행됨
EXPOSE 3000
CMD ["node", "server.js"]
```

- 공통 빌드 절차를 부모 이미지에 캡슐화하여 자식 이미지를 단순화할 때 사용한다.
- 실무에서는 복잡성이 생길 수 있어 제한적으로 사용된다.

---

## 실습 예제

### Node.js 앱

```dockerfile
FROM node:24
COPY hello.js /
CMD ["node", "hello.js"]
```

```bash
docker build -t hellojs:latest .
docker run -d -p 8080:8080 --name hellojs_con hellojs:latest
docker logs -f hellojs_con
```

### Rocky Linux 웹 서버

```dockerfile
FROM rockylinux:9
RUN dnf install -y httpd
EXPOSE 80
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
```

### Ubuntu + Nginx

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y nginx
CMD ["nginx", "-g", "daemon off;"]
```

### MySQL 초기화 Dockerfile

```dockerfile
FROM mysql:8.4
ENV MYSQL_ROOT_PASSWORD=admin1234
ENV MYSQL_DATABASE=soldesk
COPY init.sql /docker-entrypoint-initdb.d/
EXPOSE 3306
```

- `/docker-entrypoint-initdb.d/` : MySQL 공식 이미지가 컨테이너 최초 실행 시 이 디렉터리의 `.sql` 파일을 자동 실행

```sql
-- init.sql 예시
CREATE TABLE student (id INT PRIMARY KEY, name VARCHAR(20), age INT);
INSERT INTO student VALUES (1, 'kim', 20);
INSERT INTO student VALUES (2, 'lee', 25);
```

### Java Spring Boot

```dockerfile
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/demo-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Node.js (React 프론트엔드)

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install          # package.json이 바뀌지 않으면 레이어 캐시 재사용
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## PID 1 & FOREGROUND

컨테이너는 **PID 1 프로세스**가 종료되면 컨테이너 자체도 종료된다.

```
Apache 데몬 실행 시:
  httpd 시작 → 백그라운드로 이동 → 시작 명령(PID 1) 종료 → 컨테이너 종료 ← 문제!
```

```dockerfile
# 해결: -D FOREGROUND로 포그라운드에서 실행
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
CMD ["nginx", "-g", "daemon off;"]
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

---

## 베이스 이미지 크기 비교

| 이미지 | 크기 | 특징 |
|--------|------|------|
| `node:24` | ~1.5GB | Debian 기반, 전체 패키지 |
| `node:24-slim` | ~250MB | 최소 패키지만 포함 |
| `node:24-alpine` | ~60MB | Alpine Linux, 경량 |

> 프로덕션에서는 `slim` 또는 `alpine` 이미지 권장

---

## 이미지 태그

```bash
# latest 태그 (기본)
docker pull nginx:latest
docker pull nginx           # 동일

# 특정 버전 태그
docker pull nginx:1.25
docker pull mysql:8.0

# 이미지에 태그 추가
docker tag mynginx:v1.0 myregistry.com/mynginx:v1.0
```

---

## Docker Registry

| 구분 | 특징 |
|------|------|
| **Public Registry** (Docker Hub) | 누구나 pull 가능. 공식 이미지(`library/`) 보유 |
| **Private Registry** | 인증된 사용자만 접근. 온프레미스 또는 AWS ECR 등 |

```bash
# Docker Hub 로그인
docker login

# 현재 로그인된 사용자 확인
docker info | grep Username

# 이미지에 Docker Hub 사용자명 태그
docker tag soldesk_mysql:v1.0 username/soldesk_mysql:v1.0

# Push
docker push username/soldesk_mysql:v1.0
```

### Private Registry (로컬 구축)

```bash
# registry:3 이미지로 사설 레지스트리 실행
docker run -d --name sol_reg -p 5000:5000 --restart always registry:3

# 이미지에 로컬 레지스트리 태그
docker tag nginx:latest localhost:5000/nginx:latest

# 사설 레지스트리로 Push
docker push localhost:5000/nginx:latest

# 사설 레지스트리에서 Pull
docker pull localhost:5000/nginx:latest
```

### 다른 호스트에서 HTTP 레지스트리 Pull

외부 호스트에서 HTTP(비TLS) 사설 레지스트리에 접근할 때 Docker가 HTTPS를 강제하므로 설정 필요:

**`/etc/docker/daemon.json`**:

```json
{
  "insecure-registries": ["192.168.10.100:5000"]
}
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker

# 이후 정상 pull 가능
docker pull 192.168.10.100:5000/nginx:latest
```

### --restart 정책

```bash
# 컨테이너가 종료되어도 항상 재시작
docker run -d --restart always nginx

# 비정상 종료 시에만 재시작
docker run -d --restart on-failure nginx
```

---

---

## MSA (Micro Services Architecture)

하나의 큰 애플리케이션을 여러 개의 독립 서비스로 나누어 개발하는 방식. Docker 컨테이너는 MSA의 핵심 배포 단위가 된다.

| 방식 | 특징 |
|------|------|
| **Monolithic** | 모든 기능이 한 프로그램에 통합. 결제 오류 시 전체 서비스 중단 가능 |
| **MSA** | 서비스별 독립 배포. 특정 서비스만 확장(scale-out) 가능 |

**MSA 쇼핑몰 예시**:

| 서비스 | 언어 | DB |
|--------|------|-----|
| Auth Service | Java/Spring Boot | Redis |
| Cart Service | Node.js | Redis (Key-Value) |
| Order Service | PHP/Laravel | MongoDB (Document) |
| Payment Service | Java | MySQL |
| Shipping Service | Python | MySQL |

각 서비스마다 컨테이너 하나가 할당된다. 이처럼 서비스별로 서로 다른 언어와 DB를 사용하는 방식을 **Polyglot**(폴리글랏)이라 한다.

## 관련 페이지

- [Docker-01-Overview.md](Docker-01-Overview.md) — Docker 개요, VM vs Container
- [Docker-03-Using-Containers.md](Docker-03-Using-Containers.md) — 컨테이너 생명주기, exec
