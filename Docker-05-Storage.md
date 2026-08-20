# Docker 05 - 컨테이너 스토리지

> Storage Driver, Volume, Bind Mount 정리

## 스토리지 개요

```
컨테이너 실행 시
┌─────────────────────────┐
│  Writable Layer (상단)   │ ← 컨테이너 종료 시 사라짐 (휘발성)
├─────────────────────────┤
│  Image Layer (읽기 전용) │ ← 이미지 레이어 (불변)
└─────────────────────────┘
```

**문제**: 컨테이너를 삭제하면 Writable Layer의 데이터도 사라진다.  
**해결**: Volume 또는 Bind Mount로 호스트에 데이터 영구 저장.

### Image Layer vs Container Write Layer

| 구분 | Image Layer | Container Write Layer |
|------|------------|----------------------|
| 읽기/쓰기 | 읽기 전용 | 읽기/쓰기 가능 |
| 공유 | 여러 컨테이너가 공유 | 컨테이너마다 독립 |
| 생명주기 | 이미지 삭제 시까지 유지 | 컨테이너 삭제 시 함께 삭제 |

Dockerfile에서 `FROM`, `RUN`, `COPY`, `ADD` 명령은 각각 새로운 이미지 레이어를 생성한다.

---

## Storage Driver

| 드라이버 | 특징 |
|---------|------|
| **overlay2** | 기본값. Linux 4.0 이상. 성능 우수 |
| aufs | 구버전 Ubuntu |
| devicemapper | RHEL/CentOS (레거시) |
| btrfs | Btrfs 파일시스템 |
| zfs | ZFS 파일시스템 |

### overlay2 구조

```
lowerdir  : 이미지 레이어 (읽기 전용)
upperdir  : 컨테이너 쓰기 레이어
merged    : 합쳐진 실제 뷰 (컨테이너가 보는 파일시스템)
```

---

## 볼륨 유형

### 1. 익명 볼륨 (Anonymous Volume)

```bash
# -v /컨테이너경로  → Docker가 자동으로 이름 없는 볼륨 생성
docker run -d --name mysql_db \
    -v /var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=admin1234 \
    mysql:latest
```

- Docker가 `/var/lib/docker/volumes/<해시값>/_data` 에 저장
- 컨테이너 삭제 후에도 볼륨은 남아있음

### 2. Named Volume (이름 있는 볼륨)

```bash
# 볼륨 이름 직접 지정
docker run -d --name mysql_db \
    -v mydata:/var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=admin1234 \
    mysql:latest

# 볼륨 목록
docker volume ls

# 볼륨 삭제
docker volume rm mydata

# 미사용 볼륨 전체 삭제
docker volume prune
```

### 3. Bind Mount (호스트 디렉터리 직접 마운트)

```bash
# -v /호스트경로:/컨테이너경로
docker run -d --name mysql_db \
    -v /dbdata:/var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=admin1234 \
    mysql:latest

# Nginx 로그 바인드 마운트
docker run -d --name web1 \
    -v /web_log:/var/log/nginx \
    -p 8080:80 \
    nginx:latest
```

### 4. 읽기 전용 마운트 (:ro)

```bash
# 컨테이너에서 수정 불가
docker run -d --name web \
    -v /webdata:/usr/share/nginx/html:ro \
    -p 8080:80 \
    nginx:latest
```

---

## sleep infinity — 컨테이너 유지 기법

```bash
# 명령 없이 컨테이너를 Running 상태로 유지
docker run -d --name writer ubuntu:latest sleep infinity
```

- `sleep infinity`: PID 1이 종료되지 않아 컨테이너가 계속 실행됨
- 데이터 작성 전용 컨테이너 등 서비스 없이 유지해야 할 때 사용

---

## 실습: Writer + Reader 컨테이너

```bash
# 공유 디렉터리 생성
mkdir /webdata

# writer: 파일을 계속 생성
docker run -d --name writer \
    -v /webdata:/webdata \
    ubuntu:latest sleep infinity

# reader(nginx): 같은 디렉터리를 읽기 전용으로 서빙
docker run -d --name web \
    -v /webdata:/usr/share/nginx/html:ro \
    -p 8080:80 \
    nginx:latest
```

---

## 다중 볼륨 마운트

```bash
# 웹 파일 볼륨 + nginx 설정 볼륨 동시 마운트
docker run -d --name web \
    -v /webdata:/usr/share/nginx/html:ro \
    -v /nginx_config/default.conf:/etc/nginx/conf.d/default.conf:ro \
    -p 8080:80 \
    nginx:latest
```

### nginx autoindex 설정 예제

디렉터리 파일 목록을 브라우저에 표시하는 설정:

```nginx
# /nginx_config/default.conf
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /text/ {
        autoindex on;               # 파일 목록 출력
        autoindex_exact_size off;   # KB, MB 단위로 표시
        autoindex_localtime on;     # 로컬 시간 기준으로 표시
    }
}
```

---

## PHP + MySQL 웹 서버 2대 실습

웹 컨테이너 2개가 DB 컨테이너 1개를 공유하는 구성.

### 디렉터리 구조

```
/web-multi-db/
└── web/
    ├── dockerfile
    └── index.php
```

### Docker 네트워크 생성

```bash
docker network create webnet
```

### MySQL DB 컨테이너 실행

```bash
docker run -d --name mydb --network webnet \
    -e MYSQL_ROOT_PASSWORD=1234 \
    -e MYSQL_DATABASE=labdb \
    -v /mysqldb:/var/lib/mysql \
    -p 3306:3306 mysql:latest
```

### DB 초기화 (컨테이너 접속 후)

```sql
USE labdb;
CREATE TABLE products (
    id    INT PRIMARY KEY AUTO_INCREMENT,
    name  VARCHAR(50) NOT NULL,
    price INT NOT NULL
);
```

### 웹 서버 Dockerfile

**`/web-multi-db/web/dockerfile`**:

```dockerfile
FROM  php:8.2-apache
RUN  docker-php-ext-install  mysqli
COPY  .  /var/www/html/
```

### 웹 컨테이너 2개 실행 (같은 이미지, 다른 포트)

```bash
docker build -t php_web:1.0 .

docker run -d --name web1 --network webnet -p 8081:80 php_web:1.0
docker run -d --name web2 --network webnet -p 8082:80 php_web:1.0
```

> `--network webnet` 으로 같은 네트워크에 묶어야 web1/web2가 컨테이너 이름 `mydb`로 DB에 접근 가능.

---

## 볼륨 경로 정리

| 유형 | 실제 저장 위치 |
|------|--------------|
| Docker 관리 볼륨 | `/var/lib/docker/volumes/<이름>/_data` |
| Bind Mount | 호스트의 지정 경로 그대로 |

```bash
# 볼륨 위치 확인
sudo ls /var/lib/docker/volumes/

# 볼륨 상세 정보
docker volume inspect mydata
```

---

## 관련 페이지

- [Docker-04-Resource-Limits.md](Docker-04-Resource-Limits.md) — 메모리/CPU 제한
- [Docker-06-Network.md](Docker-06-Network.md) — 컨테이너 네트워크
