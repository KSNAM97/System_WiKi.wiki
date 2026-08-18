# System Wiki - 부트캠프 시스템 학습 정리

> Rocky Linux 9 기반 시스템 관리, 쉘 스크립트, 데이터베이스, HTML, Docker, Kubernetes 학습 자료 모음

## 목차

- [Linux (Rocky Linux 9)](#linux)
- [Shell Script](#shell-script)
- [Database (MariaDB/MySQL)](#database)
- [HTML](#html)
- [Docker](#docker)
- [Kubernetes](#kubernetes)

---

## Linux

Rocky Linux 9 기반 리눅스 시스템 관리 핵심 정리

| 파일 | 내용 |
|------|------|
| [00-overview.md](linux/00-overview.md) | 리눅스 개요, GNU, 가상머신, 커널, 쉘, 배포판, 디렉터리 구조 |
| [01-getting-started.md](linux/01-getting-started.md) | IP 설정, SELinux, SSH 초기 설정, 종료/재부팅, 호스트명 변경 |
| [02-basic-commands.md](linux/02-basic-commands.md) | cd, ls, cp, mv, grep, rm, mkdir, 와일드카드 |
| [03-vi-editor.md](linux/03-vi-editor.md) | Vi/Vim 편집기 - 명령/입력/라인 모드, 검색, 치환 |
| [04-user-management.md](linux/04-user-management.md) | useradd, usermod, userdel, passwd, groupadd, su |
| [05-permissions.md](linux/05-permissions.md) | chmod, chown, umask, Set-UID, Sticky Bit, Set-GID |
| [06-compression.md](linux/06-compression.md) | gzip, bzip2, xz, tar (묶기+압축) |
| [07-partition-mount.md](linux/07-partition-mount.md) | fdisk, mkfs, mount, /etc/fstab (자동 마운트) |
| [08-storage.md](linux/08-storage.md) | RAID (Linear/0/1/5), mdadm, LVM (PV/VG/LV), Disk Quota |
| [09-network-filesystems.md](linux/09-network-filesystems.md) | NFS 서버/클라이언트, Samba (SMB) |
| [10-remote-access.md](linux/10-remote-access.md) | SSH, SCP, SFTP, vsFTP 서버 |
| [11-network-services.md](linux/11-network-services.md) | DHCP (dhcpd, DORA), DNS (BIND, named.conf, 존 파일) |
| [rocky9-vs-rocky10.md](linux/rocky9-vs-rocky10.md) | Rocky Linux 9 vs 10 비교 (아키텍처, 소프트웨어, 지원기간) |
| [practice/exercises.md](linux/practice/exercises.md) | 파티션+사용자 통합 문제, LVM 연습, NFS 설정 실습 |

---

## Shell Script

Bash 쉘 스크립트 핵심 문법 정리

| 파일 | 내용 |
|------|------|
| [01-variables-env.md](shell-script/01-variables-env.md) | 변수 선언/참조, 환경변수 (PATH, HOME, USER, SHELL, PS1), date 형식 |
| [02-metacharacters.md](shell-script/02-metacharacters.md) | 글롭 (*, ?, []), 중괄호 확장 {a,b}, 명령치환 $(), 산술 $(()) |
| [03-conditions.md](shell-script/03-conditions.md) | exit 코드, test/[], if-then-fi, if-elif-else, case, read |
| [04-loops.md](shell-script/04-loops.md) | for, while, until, break, continue, 실용 반복문 스크립트 |
| [05-cron.md](shell-script/05-cron.md) | crontab 형식 (분 시 일 월 요일), crond, @reboot, anacron |
| [06-arrays-parameters.md](shell-script/06-arrays-parameters.md) | 배열 생성/접근/수정/삭제, 위치 매개변수 ($0, $1, $#, $@) |

### 빠른 참조

```bash
# 변수
name=value; echo $name; echo "${name}suffix"

# 조건
if [ "$x" -gt 5 ]; then echo "ok"; fi
case "$cmd" in start) ... ;; stop) ... ;; *) ... ;; esac

# 반복
for i in {1..10}; do echo $i; done
while [ $i -le 5 ]; do echo $i; ((i++)); done

# cron (매일 03시 실행)
0 3 * * * /scripts/backup.sh >> /var/log/backup.log 2>&1
```

---

## Database

MariaDB/MySQL 데이터베이스 학습 자료

| 파일 | 내용 |
|------|------|
| [01-setup.md](database/01-setup.md) | MariaDB 설치, 보안 설정, 계정/권한, 방화벽, Workbench |
| [02-sql-syntax.md](database/02-sql-syntax.md) | DDL (CREATE/ALTER/DROP), DML (SELECT/INSERT/UPDATE/DELETE), DCL, 데이터 타입, 제약조건 |
| [03-emp-dept.md](database/03-emp-dept.md) | emp/dept 스키마, SELECT/WHERE/ORDER BY/LIKE/GROUP BY/HAVING/INNER JOIN 실습 |
| [practice/exercises.md](database/practice/exercises.md) | 종합 실습 문제 (집계, JOIN, 서브쿼리) |

### 빠른 참조

```sql
-- 기본 SELECT
SELECT ename, sal FROM emp WHERE deptno = 10 ORDER BY sal DESC;

-- 집계
SELECT deptno, COUNT(*), AVG(sal) FROM emp GROUP BY deptno HAVING AVG(sal) >= 2000;

-- JOIN
SELECT e.ename, d.dname FROM emp e INNER JOIN dept d ON e.deptno = d.deptno;
```

### emp 테이블 구조

| empno | ename | job | mgr | hiredate | sal | comm | deptno |
|-------|-------|-----|-----|----------|-----|------|--------|
| 7839 | KING | PRESIDENT | - | 1981-11-17 | 5000 | - | 10 |
| 7788 | SCOTT | ANALYST | 7566 | 1987-04-19 | 3000 | - | 20 |
| 7698 | BLAKE | MANAGER | 7839 | 1981-05-01 | 2850 | - | 30 |

---

## HTML

HTML 기초부터 폼까지

| 파일 | 내용 |
|------|------|
| [01-basics.md](html/01-basics.md) | HTML 구조, 태그 형식, 텍스트 태그, 블록/인라인, div/span, img, a, input, form |

### HTML 기본 구조

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>페이지 제목</title>
</head>
<body>
    <h1>제목</h1>
    <p>문단 내용</p>
</body>
</html>
```

---

## Docker

컨테이너 기반 가상화 플랫폼

| 파일 | 내용 |
|------|------|
| [01-overview.md](docker/01-overview.md) | Docker 개요, VM vs Container, Image 레이어, 커널 격리(Namespace/cgroups), MSA |
| [02-container.md](docker/02-container.md) | Dockerfile 문법, 이미지 빌드/태그/Registry, 실습 예제 |
| [03-using-containers.md](docker/03-using-containers.md) | 컨테이너 생명주기, exec/attach, 로그, 파일 복사 |
| [04-resource-limits.md](docker/04-resource-limits.md) | 메모리(-m, --memory-swap), CPU(--cpus, --cpuset-cpus), docker stats/events |
| [05-storage.md](docker/05-storage.md) | overlay2, 익명 볼륨, Named Volume, Bind Mount, :ro |
| [06-network.md](docker/06-network.md) | docker0, veth pair, 포트 포워딩(-p/-P), 사용자 정의 네트워크, DNS |
| [07-yaml-compose.md](docker/07-yaml-compose.md) | YAML 문법, Docker Compose, depends_on, healthcheck, Reverse Proxy |

### 빠른 참조

```bash
# 이미지 빌드 및 실행
docker build -t myapp:v1.0 .
docker run -d --name web -p 8080:80 -v /webdata:/usr/share/nginx/html:ro nginx

# Compose
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

---

## Rocky Linux 9 vs Rocky Linux 10

주요 차이점 요약:

| 항목 | Rocky 9 | Rocky 10 |
|------|---------|---------|
| 커널 | 5.14 | 6.12 |
| 아키텍처 | x86-64-v2 이상 | x86-64-v3 이상 (v2 지원 중단) |
| Python | 3.9 | 3.12 |
| 데스크톱 | X.Org/Wayland | Wayland 전용 |
| DHCP 서버 | ISC DHCP | Kea DHCP |
| EOL | 2032-05-31 | 2035-05-31 |

자세한 비교: [linux/rocky9-vs-rocky10.md](linux/rocky9-vs-rocky10.md)

---

## 디렉터리 구조

```
system_wiki/
├── README.md                          ← 이 파일
├── linux/
│   ├── 00-overview.md
│   ├── 01-getting-started.md
│   ├── 02-basic-commands.md
│   ├── 03-vi-editor.md
│   ├── 04-user-management.md
│   ├── 05-permissions.md
│   ├── 06-compression.md
│   ├── 07-partition-mount.md
│   ├── 08-storage.md
│   ├── 09-network-filesystems.md
│   ├── 10-remote-access.md
│   ├── 11-network-services.md
│   ├── rocky9-vs-rocky10.md
│   └── practice/
│       └── exercises.md
├── shell-script/
│   ├── 01-variables-env.md
│   ├── 02-metacharacters.md
│   ├── 03-conditions.md
│   ├── 04-loops.md
│   ├── 05-cron.md
│   └── 06-arrays-parameters.md
├── database/
│   ├── 01-setup.md
│   ├── 02-sql-syntax.md
│   ├── 03-emp-dept.md
│   └── practice/
│       └── exercises.md
└── html/
    └── 01-basics.md
```

---

---

## Kubernetes

컨테이너 오케스트레이션 플랫폼

| 파일 | 내용 |
|------|------|
| [K8s-01-Overview.md](K8s-01-Overview) | VM vs Container, 멀티호스트 도커, 쿠버네티스 소개 및 필요성 |
| [K8s-02-Installation.md](K8s-02-Installation) | Docker 설치, kubeadm 7단계 클러스터 구성, CNI(Flannel) |
| [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation) | kubectl 명령어 구조, Pod·Deployment 생성·관리, 커스텀 이미지 배포 |
| [K8s-04-Architecture.md](K8s-04-Architecture) | Control Plane·Worker Node 컴포넌트, 동작 흐름, Namespace, ResourceQuota, LimitRange |
| [K8s-05-Pod-Concepts.md](K8s-05-Pod-Concepts) | Pod 개념, Single/Multi Container, 생명주기, livenessProbe 3종 |

### 빠른 참조

```bash
# 클러스터 상태 확인
kubectl get nodes
kubectl get pods --all-namespaces

# Pod 생성
kubectl run webserver --image=nginx:latest --port 80
kubectl apply -f pod.yaml

# Deployment
kubectl create deployment myapp --image=nginx --replicas=3
kubectl scale deployment myapp --replicas=5
kubectl delete deployment myapp
```