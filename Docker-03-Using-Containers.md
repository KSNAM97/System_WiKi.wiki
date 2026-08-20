# Docker 03 - 컨테이너 사용하기

> 컨테이너 생명주기, exec/attach, 운영 팁

## 컨테이너 생명주기

```
create → start → (pause / unpause) → exec / attach → stop / kill → remove
```

| 상태 | 설명 |
|------|------|
| created | `docker create`로 생성, 아직 실행 안 됨 |
| running | `docker start`로 실행 중 |
| paused | `docker pause`로 일시 정지 (CPU 동결) |
| stopped | `docker stop`으로 정상 종료 (SIGTERM) |
| killed | `docker kill`로 강제 종료 (SIGKILL) |
| removed | `docker rm`으로 완전 삭제 |

---

## 주요 명령

### 생성 → 실행

```bash
# create + start 분리
docker create --name httpd_web -p 80:80 httpd:latest
docker start httpd_web

# run = create + start (한 번에)
docker run -d --name web -p 80:80 nginx:latest
```

### 실행 중인 컨테이너 접속

```bash
# 새 프로세스로 쉘 실행
docker exec -it nginx_web /bin/bash

# 메인 프로세스에 attach (빠져나올 때 Ctrl+P, Ctrl+Q)
docker attach nginx_web
```

| 옵션 | 의미 |
|------|------|
| `-i` (interactive) | 표준 입력(stdin)을 열어서 명령어를 직접 입력할 수 있게 한다 |
| `-t` (tty) | 터미널 환경을 만들어준다 (ls, cd, cat 등 사용 가능) |

### 상태 확인

```bash
# 실행 중인 컨테이너 목록
docker ps

# 전체 컨테이너 목록 (중지 포함)
docker ps -a

# 컨테이너 내부 실행 중인 프로세스
docker top nginx_web

# 상세 정보
docker inspect nginx_web

# IP 주소 추출
docker inspect --format '{{.NetworkSettings.Networks.bridge.IPAddress}}' httpd_web

# 게이트웨이 IP 추출 (= docker0 브리지 IP, 보통 172.17.0.1)
docker inspect --format '{{.NetworkSettings.Networks.bridge.Gateway}}' httpd_web

# 로그 확인
docker logs nginx_web
docker logs -f nginx_web       # 실시간 팔로우
```

### 일시 정지 / 재개

```bash
# 컨테이너 일시 정지 (CPU 동결, 네트워크/메모리는 유지)
docker pause nginx_web

# 재개
docker unpause nginx_web
```

### 정지 / 삭제

```bash
# 정상 종료 (SIGTERM → 10초 후 SIGKILL)
docker stop nginx_web

# 즉시 종료 (SIGKILL)
docker kill nginx_web

# 컨테이너 삭제 (중지 후 삭제)
docker rm nginx_web

# 실행 중인 컨테이너 강제 삭제
docker rm -f nginx_web

# 중지된 컨테이너 전체 삭제
docker container prune
```

---

## docker top — 프로세스 상세 보기

```bash
docker top nginx_web
```

```
UID   PID   PPID  C  STIME  TTY   TIME   CMD
root  6371  6348  0  12:58  ?     ...    nginx: master process nginx -g daemon off;
101   6447  6371  0  12:58  ?     ...    nginx: worker process
101   6448  6371  0  12:58  ?     ...    nginx: worker process
```

| 필드 | 설명 |
|------|------|
| UID | 프로세스 실행 사용자 (`root` = 관리자, `101` = nginx 보안 워커) |
| PID | 컨테이너 내부 프로세스 ID |
| C | CPU 사용률 |
| STIME | 프로세스 시작 시간 |
| CMD | 실행 명령어 |

- **master process**: 설정 파일 읽기, worker 생성/종료 관리, 포트 바인딩 담당
- **worker process**: 실제 HTTP 요청 처리 (병렬, 여러 개 실행)

---

## 컨테이너 내부에서 패키지를 직접 설치하면 안 되는 이유

```
컨테이너 안에서 apt install vim
      ↓
컨테이너 삭제 시 모두 사라짐
      ↓
다음 번에 같은 환경 재현 불가
      ↓
팀원 환경과 불일치
```

**올바른 방법**: Dockerfile에 패키지 설치를 명시한다.

```dockerfile
FROM nginx:latest

ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

RUN apt-get update && apt-get install -y \
    iproute2 \
    net-tools \
    iputils-ping \
    vim
```

### ENV 환경변수 설명

| 환경변수 | 의미 |
|---------|------|
| `LANG=C.UTF-8` | 시스템 기본 언어/인코딩. `C`는 특정 국가 언어를 적용하지 않는 POSIX 기본 환경, `UTF-8`은 한글·영어·일본어 등 다양한 문자 표현 |
| `LC_ALL=C.UTF-8` | 모든 `LC_*` 환경변수를 일괄 설정. `LC_CTYPE`(문자 인식), `LC_TIME`(날짜), `LC_NUMERIC`(숫자), `LC_COLLATE`(정렬), `LC_MESSAGES`(프로그램 메시지)에 모두 적용되며 다른 `LC_*` 변수보다 우선순위가 높다 |

---

## 시그널 종류

| 시그널 | 번호 | 의미 |
|--------|------|------|
| SIGTERM | 15 | 정상 종료 요청 (`docker stop` 기본) |
| SIGQUIT | 3 | 코어 덤프 후 종료 |
| SIGKILL | 9 | 즉시 강제 종료 (`docker kill` 기본) |

---

## 유용한 팁

```bash
# 컨테이너에서 호스트로 파일 복사
docker cp nginx_web:/etc/nginx/nginx.conf ./nginx.conf

# 호스트에서 컨테이너로 파일 복사
docker cp ./index.html nginx_web:/usr/share/nginx/html/

# 컨테이너 변경 사항 확인 (이미지 대비)
docker diff nginx_web

# 실행 중인 컨테이너에서 새 이미지 생성
docker commit nginx_web mynginx:modified
```

---

## 관련 페이지

- [Docker-02-Container.md](Docker-02-Container.md) — Dockerfile, 이미지 빌드
- [Docker-04-Resource-Limits.md](Docker-04-Resource-Limits.md) — 메모리/CPU 자원 제한
