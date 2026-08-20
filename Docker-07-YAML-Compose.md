# Docker 07 - YAML 문법 & Docker Compose

> YAML 데이터 표현 형식과 Docker Compose 멀티 컨테이너 관리

---

## YAML 기초

YAML = **YAML Ain't Markup Language**  
사람이 읽기 쉬운 데이터 표현 형식

| 사용처 | 파일명 |
|--------|--------|
| Docker Compose | `docker-compose.yml` |
| Kubernetes | `deployment.yaml`, `service.yaml` |
| Ansible | `site.yml` |
| GitHub Actions | `.github/workflows/*.yml` |

### 3가지 핵심 규칙

1. **들여쓰기**로 부모-자식 구조를 표현 (공백 2칸 또는 4칸, 탭 금지)
2. **탭(Tab) 사용 금지** — 공백(Space)만 사용
3. **`key: value`** 형식으로 작성

---

## YAML 데이터 타입

### 스칼라 (scalar)

```yaml
# 문자열
message: hello world
path: /var/www/html

# 숫자
port: 8080
pi: 3.14

# 불리언
debug: true
enabled: false

# null
description: null
another: ~
```

> 특수문자(`:`, `#`)가 포함된 문자열은 따옴표로 감싸기:  
> `title: "YAML: beginner guide"`

### 맵 (map / 딕셔너리)

```yaml
server:
  host: localhost
  port: 8080
  debug: true

# 한 줄 표기 (실무에서는 비권장)
server: { host: localhost, port: 8080 }
```

### 리스트 (list / 배열)

```yaml
fruits:
  - apple
  - banana
  - orange

# 한 줄 표기
fruits: [apple, banana, orange]
```

---

## 여러 줄 문자열

```yaml
# | : 줄바꿈 그대로 유지 (리터럴)
description: |
  첫 번째 줄
  두 번째 줄
  세 번째 줄

# > : 줄바꿈을 공백으로 변환 (접힌)
message: >
  이 문장은 여러 줄로
  작성되지만 실제로는
  한 줄 문자열이 됩니다.
```

---

## 앵커(`&`)와 별칭(`*`) — 설정 재사용

```yaml
default-env: &common-env
  DB_HOST: db.example.com
  DB_PORT: 3306

dev:
  environment:
    <<: *common-env   # common-env 내용 병합
    MODE: dev

prod:
  environment:
    <<: *common-env
    MODE: prod
```

| 기호 | 의미 |
|------|------|
| `&name` | 앵커 — 특정 블록에 이름 부여 |
| `*name` | 별칭 — 앵커 블록 참조 |
| `<<: *name` | 앵커 블록 내용을 현재 위치에 병합 |

---

## Docker Compose

여러 컨테이너를 하나의 `docker-compose.yaml` 파일로 정의하고 **한 번에 실행/관리**.

### 주요 옵션

| 옵션 | 설명 |
|------|------|
| `version` | Compose 파일 문법 버전 (최신 Compose에서는 생략 가능) |
| `services` | 실행할 컨테이너 목록 |
| `build` | Dockerfile로 이미지 빌드 |
| `image` | 이미 존재하는 이미지 사용 |
| `command` | 컨테이너 시작 시 실행 명령 (Dockerfile CMD 덮어쓰기) |
| `ports` | 포트 포워딩 (`호스트:컨테이너`) |
| `expose` | 컨테이너 간 내부 포트 공개 (외부 미노출) |
| `volumes` | 볼륨/바인드 마운트 |
| `environment` | 환경변수 |
| `restart` | 재시작 정책 |
| `depends_on` | 실행 순서 지정 |
| `networks` | 연결할 네트워크 |

### restart 정책

| 값 | 동작 |
|----|------|
| `no` | 재시작 없음 (기본) |
| `always` | 항상 재시작 |
| `on-failure` | 비정상 종료 시만 재시작 |
| `unless-stopped` | 사용자가 직접 stop 하지 않으면 재시작 |

---

## docker-compose 명령

```bash
# Compose 파일 문법 확인
docker compose config

# 컨테이너 생성 및 시작
docker compose up -d

# 다른 파일명 사용
docker compose -f docker-compose-httpd.yaml up -d

# 이미지 빌드 후 실행
docker compose up -d --build

# 실행 중인 서비스 목록
docker compose ps

# 프로젝트 목록
docker compose ls

# 로그 확인
docker compose logs
docker compose logs web        # 특정 서비스

# 중지
docker compose stop

# 중지 + 삭제 (컨테이너 + 네트워크)
docker compose down

# 볼륨까지 삭제
docker compose down -v

# 특정 서비스에 명령 실행
docker compose run 서비스이름 명령어

# 서비스 스케일 조정
docker compose scale 서비스이름=개수
```

---

## 실습 예제

### nginx 1개

```yaml
services:
  web:
    image: nginx:latest
    container_name: step1-nginx
    ports:
      - "8080:80"
```

### httpd + 볼륨 바인드 마운트

```yaml
services:
  web-httpd:
    image: httpd:latest
    container_name: myweb_httpd
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/local/apache2/htdocs/index.html:ro
```

### MySQL Named Volume

```yaml
services:
  web:
    image: mysql:8.0
    container_name: mysql_db
    ports:
      - "3307:3306"
    environment:
      MYSQL_ROOT_PASSWORD: "1234"
      MYSQL_DATABASE: "sampledb"
      MYSQL_USER: "testuser"
      MYSQL_PASSWORD: "test1234"
    volumes:
      - dbdata:/var/lib/mysql

volumes:
  dbdata:
```

> Named Volume 기본 이름: `프로젝트이름_볼륨이름`  
> (예: 디렉터리가 `step1-mysql-pull`이면 → `step1-mysql-pull_dbdata`)

### MySQL + phpMyAdmin

```yaml
services:
  db:
    image: mysql:8.0
    container_name: step2-mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: "admin1234"
      MYSQL_DATABASE: "sampledb"
    ports:
      - "3308:3306"
    volumes:
      - mydbdata:/var/lib/mysql

  pma:
    image: phpmyadmin/phpmyadmin:latest
    container_name: step2-mysql-pma
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
      PMA_USER: root
      PMA_PASSWORD: "admin1234"
    ports:
      - "8086:80"
    depends_on:
      - db

volumes:
  mydbdata:
```

### Dockerfile + Compose 빌드

**`dockerfile`** (확장자 없이 소문자, `.` 디렉터리에 위치):

```dockerfile
FROM  nginx:latest
ENV  LANG=C.UTF-8
ENV  LC_ALL=C.UTF-8
COPY  ./html  /usr/share/nginx/html
```

```yaml
services:
  NginxWeb:
    build:
      context: .
      dockerfile: dockerfile
    image: mynginx:v1.0
    container_name: nginx_build
    ports:
      - "8080:80"
```

### 빌드 이미지를 두 서비스가 공유

`web1`이 이미지를 빌드하면 `web2`는 동일 이미지를 `build:` 없이 재사용:

```yaml
services:
  web1:
    build:
      context: .
      dockerfile: dockerfile
    image: mynginx:v12.1
    container_name: my_nginx_web1
    ports:
      - "8088:80"

  web2:
    image: mynginx:v12.1       # build 없이 위에서 빌드된 이미지 재사용
    container_name: my_nginx_web2
    ports:
      - "8808:80"
```

---

## 사용자 정의 네트워크

```yaml
networks:
  webnet:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
          gateway: 172.28.0.1

services:
  web:
    image: nginx
    networks:
      - webnet
  db:
    image: mysql:8.0
    networks:
      - webnet
```

- 같은 네트워크의 컨테이너는 **이름으로 통신 가능** (`ping db`, `$host = "db"`)

---

## depends_on + healthcheck (DB 준비 완료 후 실행)

```yaml
services:
  db:
    image: mysql:8.0
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 5s
      retries: 20

  web:
    image: php:8.2-apache
    depends_on:
      db:
        condition: service_healthy
```

---

## Reverse Proxy 구성

**`app1/dockerfile`**, **`app2/dockerfile`** (각 앱 서버):

```dockerfile
FROM nginx:latest
COPY ./html  /usr/share/nginx/html
```

**`proxy/dockerfile`** (프록시 서버):

```dockerfile
FROM  nginx:latest
COPY  ./nginx.conf  /etc/nginx/nginx.conf
```

```yaml
services:
  app1:
    build:
      context: ./app1
      dockerfile: dockerfile
    image: step3-1-app1
    container_name: step3-1-app1

  app2:
    build:
      context: ./app2
      dockerfile: dockerfile
    image: step3-1-app2
    container_name: step3-1-app2

  proxy:
    build:
      context: ./proxy
      dockerfile: dockerfile
    image: step3-1-proxy
    container_name: step3-1-proxy
    ports:
      - "80:80"
    depends_on:
      - app1
      - app2
```

**proxy/nginx.conf — 경로 기반 라우팅** (`/app1/` → app1, `/app2/` → app2):

```nginx
worker_processes 1;

events {
    worker_connections 1024;
}

http {
    include  /etc/nginx/mime.types;
    default_type  application/octet-stream;
    charset utf-8;
    sendfile  on;

    server {
        listen 80;

        location /app1/ {
            proxy_pass http://app1/;
        }
        location /app2/ {
            proxy_pass http://app2/;
        }
        location / {
            return 200 'Use /app1 or /app2';
        }
    }
}
```

**proxy/nginx.conf — 로드밸런싱** (라운드로빈, 같은 URL로 분산):

```nginx
worker_processes 1;

events {
    worker_connections 1024;
}

http {
    include  /etc/nginx/mime.types;
    default_type  application/octet-stream;
    charset utf-8;
    sendfile  on;

    access_log  /var/log/nginx/access.log;
    error_log  /var/log/nginx/error.log;

    upstream backend {
        server app1;
        server app2;
        # server app1 weight=2;         가중치
        # least_conn;                   최소 연결 수
        # ip_hash;                      IP 기반 세션 유지
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

---

## deploy 섹션 (Compose v3 Swarm 배포 설정)

`deploy` 섹션은 Docker Swarm 모드에서 서비스 배포 방식을 제어한다. `docker stack deploy` 명령으로 사용한다.

```yaml
services:
  web:
    image: nginx:latest
    deploy:
      replicas: 3               # 실행할 컨테이너 수
      restart_policy:
        condition: on-failure   # 실패 시만 재시작 (any | none | on-failure)
        delay: 5s               # 재시작 사이 대기 시간
        max_attempts: 3         # 최대 재시작 시도 횟수
      update_config:
        parallelism: 1          # 한 번에 업데이트할 컨테이너 수
        delay: 10s              # 업데이트 사이 대기 시간
        failure_action: rollback  # 실패 시 동작 (continue | rollback | pause)
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 256M
      placement:
        constraints:
          - node.role == worker  # worker 노드에만 배포
```

```bash
# Swarm 초기화
docker swarm init

# Stack 배포
docker stack deploy -c docker-compose.yml myapp

# Stack 서비스 확인
docker stack services myapp
docker stack ps myapp

# Stack 삭제
docker stack rm myapp
```

> `deploy` 섹션은 `docker-compose up`으로 실행할 때는 무시된다. Swarm 모드(`docker stack deploy`)에서만 적용된다.

---

## 이미지 정리

```bash
# 미사용 이미지 전체 삭제
docker image prune -a -f

# 미사용 컨테이너/이미지/볼륨/네트워크 전체 정리
docker system prune -a
```

---

## 관련 페이지

- [Docker-06-Network.md](Docker-06-Network.md) — 컨테이너 네트워크
- [Docker-01-Overview.md](Docker-01-Overview.md) — Docker 개요
