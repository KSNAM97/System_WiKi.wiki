# System Wiki

> Rocky Linux 9 기반 시스템 관리, 쉘 스크립트, 데이터베이스, HTML, Docker, Kubernetes 학습 자료 모음

## 목차

- [Linux](#-linux)
- [Shell Script](#-shell-script)
- [Database (MariaDB)](#️-database-mariadb)
- [HTML](#-html)
- [Docker](#-docker)
- [Kubernetes](#️-kubernetes)

---

## 🐧 Linux

Rocky Linux 9 기반 리눅스 시스템 관리

| 파일 | 내용 |
|------|------|
| [Linux-00-Overview.md](Linux-00-Overview) | 리눅스 개요, GNU, 가상머신, 커널, 쉘, 배포판, 디렉터리 구조 |
| [Linux-01-Getting-Started.md](Linux-01-Getting-Started) | IP 설정, SELinux, SSH 초기 설정, 종료/재부팅, 호스트명 변경 |
| [Linux-02-Basic-Commands.md](Linux-02-Basic-Commands) | cd, ls, cp, mv, grep, rm, mkdir, 와일드카드 |
| [Linux-03-Vi-Editor.md](Linux-03-Vi-Editor) | Vi/Vim 편집기 — 명령/입력/라인 모드, 검색, 치환 |
| [Linux-04-User-Management.md](Linux-04-User-Management) | useradd, usermod, userdel, passwd, groupadd, su |
| [Linux-05-Permissions.md](Linux-05-Permissions) | chmod, chown, umask, Set-UID, Sticky Bit, Set-GID |
| [Linux-06-Compression.md](Linux-06-Compression) | gzip, bzip2, xz, tar (묶기+압축) |
| [Linux-07-Partition-Mount.md](Linux-07-Partition-Mount) | fdisk, mkfs, mount, /etc/fstab, Automount |
| [Linux-08-Storage-RAID-LVM.md](Linux-08-Storage-RAID-LVM) | RAID (Linear/0/1/5), mdadm, LVM (PV/VG/LV), Disk Quota |
| [Linux-09-Network-Filesystems.md](Linux-09-Network-Filesystems) | NFS 서버/클라이언트, Samba (SMB/CIFS) |
| [Linux-10-Remote-Access.md](Linux-10-Remote-Access) | SSH, SCP, SFTP, vsFTP 서버 |
| [Linux-11-Network-Services.md](Linux-11-Network-Services) | DHCP (dhcpd, DORA), DNS (BIND, named.conf, 존 파일) |
| [Linux-Rocky9-vs-Rocky10.md](Linux-Rocky9-vs-Rocky10) | Rocky Linux 9 vs 10 비교 |
| [Linux-Practice.md](Linux-Practice) | 파티션+사용자 통합 문제, LVM 연습, NFS 설정 실습 |

---

## 💻 Shell Script

Bash 쉘 스크립트 핵심 문법

| 파일 | 내용 |
|------|------|
| [Shell-01-Variables.md](Shell-01-Variables) | 변수 선언/참조, 환경변수 (PATH, HOME, USER, SHELL, PS1), date 형식 |
| [Shell-02-Metacharacters.md](Shell-02-Metacharacters) | 글롭 (*, ?, []), 중괄호 확장 {a,b}, 명령치환 $(), 산술 $(()) |
| [Shell-03-Conditions.md](Shell-03-Conditions) | exit 코드, test/[], if-then-fi, if-elif-else, case, read |
| [Shell-04-Loops.md](Shell-04-Loops) | for, while, until, break, continue |
| [Shell-05-Cron.md](Shell-05-Cron) | crontab 형식 (분 시 일 월 요일), crond, @reboot |
| [Shell-06-Arrays-Parameters.md](Shell-06-Arrays-Parameters) | 배열 생성/접근/수정/삭제, 위치 매개변수 ($0, $1, $#, $@) |

---

## 🗄️ Database (MariaDB)

MariaDB/MySQL 데이터베이스

| 파일 | 내용 |
|------|------|
| [DB-01-Setup.md](DB-01-Setup) | MariaDB 설치, 보안 설정, 계정/권한, 방화벽, Workbench |
| [DB-02-SQL-Syntax.md](DB-02-SQL-Syntax) | DDL (CREATE/ALTER/DROP), DML (SELECT/INSERT/UPDATE/DELETE), DCL, 데이터 타입, 제약조건 |
| [DB-03-EMP-DEPT.md](DB-03-EMP-DEPT) | emp/dept 스키마, SELECT/WHERE/ORDER BY/LIKE/GROUP BY/HAVING/JOIN 실습 |
| [DB-Practice.md](DB-Practice) | 종합 실습 문제 |

---

## 🌐 HTML

HTML 기초

| 파일 | 내용 |
|------|------|
| [HTML-Basics.md](HTML-Basics) | HTML 구조, 태그 형식, 텍스트 태그, 블록/인라인, div/span, img, a, input, form |

---

## 🐳 Docker

컨테이너 기반 가상화 플랫폼

| 파일 | 내용 |
|------|------|
| [Docker-01-Overview.md](Docker-01-Overview) | Docker 개요, VM vs Container, Image 레이어, Namespace/cgroups, MSA |
| [Docker-02-Container.md](Docker-02-Container) | Dockerfile 문법, 이미지 빌드/태그/Registry |
| [Docker-03-Using-Containers.md](Docker-03-Using-Containers) | 컨테이너 생명주기, exec/attach, 로그, 파일 복사 |
| [Docker-04-Resource-Limits.md](Docker-04-Resource-Limits) | 메모리(-m), CPU(--cpus), docker stats/events |
| [Docker-05-Storage.md](Docker-05-Storage) | overlay2, 익명 볼륨, Named Volume, Bind Mount |
| [Docker-06-Network.md](Docker-06-Network) | docker0, veth pair, 포트 포워딩(-p/-P), 사용자 정의 네트워크 |
| [Docker-07-YAML-Compose.md](Docker-07-YAML-Compose) | YAML 문법, Docker Compose, depends_on, healthcheck |

---

## ☸️ Kubernetes

컨테이너 오케스트레이션 플랫폼

| 파일 | 내용 |
|------|------|
| [K8s-01-Overview.md](K8s-01-Overview) | VM vs Container, 멀티호스트 도커, 쿠버네티스 소개 및 필요성 |
| [K8s-02-Installation.md](K8s-02-Installation) | Docker 설치, kubeadm 클러스터 구성, CNI(Flannel) |
| [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation) | kubectl 명령어 구조, Pod·Deployment 생성·관리 |
| [K8s-04-Architecture.md](K8s-04-Architecture) | Control Plane·Worker Node 컴포넌트, Namespace, ResourceQuota, LimitRange |
| [K8s-05-Pod-Concepts.md](K8s-05-Pod-Concepts) | Pod 개념, Single/Multi Container, 생명주기, livenessProbe 3종 |
| [K8s-06-Controller.md](K8s-06-Controller) | RC·RS·Deployment·DaemonSet·StatefulSet·Job·CronJob |
| [K8s-08-Ingress.md](K8s-08-Ingress) | Ingress · Ingress Controller · host/path 라우팅 · ingress-nginx |
| [K8s-07-Service.md](K8s-07-Service) | ClusterIP·NodePort·LoadBalancer·ExternalName·Headless Service |
| [K8s-09-Label.md](K8s-09-Label) | Label·Label Selector·Node Label·nodeSelector |
